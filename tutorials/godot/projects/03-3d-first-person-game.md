# 완전한 3D 1인칭 게임 만들기

## 목차
1. [프로젝트 설정](#프로젝트-설정)
2. [FPS 컨트롤러](#fps-컨트롤러)
3. [무기 시스템](#무기-시스템)
4. [적 AI](#적-ai)
5. [레벨 디자인](#레벨-디자인)
6. [UI 시스템](#ui-시스템)

## 프로젝트 설정

### 1. 새 프로젝트

```
Project Name: FPS Game
Renderer: Forward+ (3D)
```

### 2. 프로젝트 설정

**Project > Project Settings**

#### Display
```
Window
  Width: 1920
  Height: 1080
  Mode: Exclusive Fullscreen

Mouse
  Mouse Mode: Captured
```

#### Input Map
```
move_forward: W
move_backward: S
move_left: A
move_right: D
jump: Space
sprint: Shift
crouch: Ctrl, C
shoot: Left Mouse Button
aim: Right Mouse Button
reload: R
interact: E
pause: Escape
```

### 3. 마우스 캡처

**scripts/autoload/input_manager.gd**

```gdscript
extends Node

func _ready():
    Input.mouse_mode = Input.MOUSE_MODE_CAPTURED

func _input(event):
    if event.is_action_pressed("ui_cancel"):
        if Input.mouse_mode == Input.MOUSE_MODE_CAPTURED:
            Input.mouse_mode = Input.MOUSE_MODE_VISIBLE
        else:
            Input.mouse_mode = Input.MOUSE_MODE_CAPTURED
```

## FPS 컨트롤러

### 1. 플레이어 씬 구조

```
Player (CharacterBody3D)
├── CollisionShape3D
├── Head (Node3D)
│   ├── Camera3D
│   └── WeaponHolder (Node3D)
│       └── Weapon (Node3D)
├── RayCast3D (상호작용)
└── StandCollision / CrouchCollision
```

### 2. FPS 컨트롤러 스크립트

**player.gd:**

```gdscript
extends CharacterBody3D

# 이동 상수
const WALK_SPEED = 5.0
const SPRINT_SPEED = 8.0
const CROUCH_SPEED = 3.0
const JUMP_VELOCITY = 4.5
const SENSITIVITY = 0.003

# Bob 효과
const BOB_FREQ = 2.0
const BOB_AMP = 0.08
var t_bob = 0.0

# FOV
const BASE_FOV = 75.0
const FOV_CHANGE = 1.5

# 물리
var gravity = ProjectSettings.get_setting("physics/3d/default_gravity")
var speed = WALK_SPEED

# 상태
var is_sprinting = false
var is_crouching = false

# 노드 참조
@onready var head = $Head
@onready var camera = $Head/Camera3D
@onready var stand_collision = $StandCollision
@onready var crouch_collision = $CrouchCollision

func _ready():
    Input.mouse_mode = Input.MOUSE_MODE_CAPTURED

func _input(event):
    # 마우스 look
    if event is InputEventMouseMotion and Input.mouse_mode == Input.MOUSE_MODE_CAPTURED:
        rotate_y(-event.relative.x * SENSITIVITY)
        head.rotate_x(-event.relative.y * SENSITIVITY)
        head.rotation.x = clamp(head.rotation.x, -PI/2, PI/2)

func _physics_process(delta):
    handle_movement(delta)
    handle_head_bob(delta)
    move_and_slide()

func handle_movement(delta):
    # 중력
    if not is_on_floor():
        velocity.y -= gravity * delta

    # 점프
    if Input.is_action_just_pressed("jump") and is_on_floor():
        velocity.y = JUMP_VELOCITY

    # 웅크리기
    handle_crouch(delta)

    # 달리기
    is_sprinting = Input.is_action_pressed("sprint") and is_on_floor()

    # 속도 설정
    if is_crouching:
        speed = CROUCH_SPEED
    elif is_sprinting:
        speed = SPRINT_SPEED
    else:
        speed = WALK_SPEED

    # 이동 입력
    var input_dir = Input.get_vector("move_left", "move_right", "move_forward", "move_backward")
    var direction = (transform.basis * Vector3(input_dir.x, 0, input_dir.y)).normalized()

    if is_on_floor():
        if direction:
            velocity.x = direction.x * speed
            velocity.z = direction.z * speed
        else:
            velocity.x = lerp(velocity.x, 0.0, delta * 7.0)
            velocity.z = lerp(velocity.z, 0.0, delta * 7.0)
    else:
        # 공중 제어
        velocity.x = lerp(velocity.x, direction.x * speed, delta * 3.0)
        velocity.z = lerp(velocity.z, direction.z * speed, delta * 3.0)

    # FOV 변화
    var velocity_clamped = clamp(velocity.length(), 0.5, SPRINT_SPEED * 2)
    var target_fov = BASE_FOV + FOV_CHANGE * velocity_clamped
    camera.fov = lerp(camera.fov, target_fov, delta * 8.0)

func handle_crouch(delta):
    if Input.is_action_pressed("crouch"):
        is_crouching = true
        # 카메라 낮추기
        head.position.y = lerp(head.position.y, 0.5, delta * 10.0)
        # 충돌 형태 변경
        stand_collision.disabled = true
        crouch_collision.disabled = false
    else:
        # 천장 체크
        if not check_ceiling():
            is_crouching = false
            head.position.y = lerp(head.position.y, 1.8, delta * 10.0)
            stand_collision.disabled = false
            crouch_collision.disabled = true

func check_ceiling() -> bool:
    var space_state = get_world_3d().direct_space_state
    var query = PhysicsRayQueryParameters3D.create(
        global_position,
        global_position + Vector3.UP * 2.0
    )
    query.exclude = [self]
    var result = space_state.intersect_ray(query)
    return result.size() > 0

func handle_head_bob(delta):
    t_bob += delta * velocity.length() * float(is_on_floor())
    camera.transform.origin = _headbob(t_bob)

func _headbob(time) -> Vector3:
    var pos = Vector3.ZERO
    pos.y = sin(time * BOB_FREQ) * BOB_AMP
    pos.x = cos(time * BOB_FREQ / 2) * BOB_AMP
    return pos
```

## 무기 시스템

### 1. 무기 씬

```
Weapon (Node3D)
├── MeshInstance3D (무기 모델)
├── RayCast3D (발사 레이캐스트)
├── MuzzleFlash (GPUParticles3D)
├── AnimationPlayer
└── AudioStreamPlayer3D
```

### 2. 무기 스크립트

**weapon.gd:**

```gdscript
extends Node3D

# 무기 설정
@export var damage = 20
@export var fire_rate = 0.1  # 초당 발사
@export var max_ammo = 30
@export var reserve_ammo = 90
@export var reload_time = 1.5
@export var recoil_amount = 0.05
@export var spread = 0.01  # 탄 퍼짐

# 상태
var current_ammo = max_ammo
var can_shoot = true
var is_reloading = false

# 노드
@onready var raycast = $RayCast3D
@onready var muzzle_flash = $MuzzleFlash
@onready var anim_player = $AnimationPlayer
@onready var shoot_sound = $ShootSound

# 시그널
signal ammo_changed(current, maximum)
signal weapon_fired

func _ready():
    raycast.add_exception(owner)
    ammo_changed.emit(current_ammo, max_ammo)

func _process(_delta):
    if Input.is_action_pressed("shoot") and can_shoot and not is_reloading:
        shoot()

    if Input.is_action_just_pressed("reload") and not is_reloading:
        reload()

func shoot():
    if current_ammo <= 0:
        # 빈 탄창 소리
        return

    can_shoot = false
    current_ammo -= 1
    ammo_changed.emit(current_ammo, max_ammo)

    # 이펙트
    muzzle_flash.restart()
    shoot_sound.play()
    apply_recoil()

    # 레이캐스트 발사
    var spread_offset = Vector3(
        randf_range(-spread, spread),
        randf_range(-spread, spread),
        0
    )

    raycast.target_position = Vector3(0, 0, -100) + spread_offset
    raycast.force_raycast_update()

    if raycast.is_colliding():
        var collider = raycast.get_collider()
        var hit_point = raycast.get_collision_point()

        # 피격 처리
        if collider.has_method("take_damage"):
            collider.take_damage(damage)

        # 총알 구멍 생성
        create_bullet_hole(hit_point, raycast.get_collision_normal())

    weapon_fired.emit()

    # 발사 속도
    await get_tree().create_timer(fire_rate).timeout
    can_shoot = true

func reload():
    if reserve_ammo <= 0 or current_ammo == max_ammo:
        return

    is_reloading = true
    anim_player.play("reload")

    await get_tree().create_timer(reload_time).timeout

    var ammo_needed = max_ammo - current_ammo
    var ammo_to_reload = min(ammo_needed, reserve_ammo)

    current_ammo += ammo_to_reload
    reserve_ammo -= ammo_to_reload

    ammo_changed.emit(current_ammo, max_ammo)
    is_reloading = false

func apply_recoil():
    # 카메라 반동
    var camera = get_viewport().get_camera_3d()
    if camera:
        var recoil = Vector3(
            randf_range(-recoil_amount, recoil_amount),
            -recoil_amount,
            0
        )
        camera.rotation += recoil

func create_bullet_hole(position: Vector3, normal: Vector3):
    # Decal 노드 생성
    var decal = Decal.new()
    decal.texture_albedo = preload("res://assets/textures/bullet_hole.png")
    decal.size = Vector3(0.2, 0.2, 0.2)

    get_tree().current_scene.add_child(decal)
    decal.global_position = position
    decal.look_at(position + normal, Vector3.UP)

    # 일정 시간 후 제거
    await get_tree().create_timer(30.0).timeout
    decal.queue_free()
```

### 3. 조준 (ADS - Aim Down Sights)

**weapon.gd에 추가:**

```gdscript
const ADS_POSITION = Vector3(-0.2, -0.15, -0.3)
const DEFAULT_POSITION = Vector3(0.5, -0.5, -0.5)

var is_aiming = false

func _process(delta):
    # 조준
    is_aiming = Input.is_action_pressed("aim")

    if is_aiming:
        position = position.lerp(ADS_POSITION, delta * 10.0)
        # FOV 줌
        get_viewport().get_camera_3d().fov = lerp(
            get_viewport().get_camera_3d().fov,
            60.0,
            delta * 8.0
        )
    else:
        position = position.lerp(DEFAULT_POSITION, delta * 10.0)
        get_viewport().get_camera_3d().fov = lerp(
            get_viewport().get_camera_3d().fov,
            75.0,
            delta * 8.0
        )
```

## 적 AI

### 1. 적 씬

```
Enemy (CharacterBody3D)
├── MeshInstance3D (모델)
├── CollisionShape3D
├── NavigationAgent3D
├── DetectionArea (Area3D)
│   └── CollisionShape3D
└── AnimationPlayer
```

### 2. 적 AI 스크립트

**enemy.gd:**

```gdscript
extends CharacterBody3D

enum State { PATROL, CHASE, ATTACK, DEAD }

const SPEED = 3.5
const ATTACK_RANGE = 2.0
const DETECTION_RANGE = 15.0

var current_state = State.PATROL
var health = 100
var damage = 10

var player: CharacterBody3D = null
var patrol_points = []
var current_patrol_index = 0

@onready var nav_agent = $NavigationAgent3D
@onready var detection_area = $DetectionArea
@onready var animation_player = $AnimationPlayer

func _ready():
    add_to_group("enemies")

    # 순찰 지점 설정
    setup_patrol_points()

    # 플레이어 감지
    detection_area.body_entered.connect(_on_detection_area_entered)
    detection_area.body_exited.connect(_on_detection_area_exited)

    # NavigationAgent 설정
    nav_agent.path_desired_distance = 0.5
    nav_agent.target_desired_distance = 0.5

func _physics_process(delta):
    if current_state == State.DEAD:
        return

    match current_state:
        State.PATROL:
            patrol()
        State.CHASE:
            chase_player()
        State.ATTACK:
            attack_player()

    # 이동
    if not nav_agent.is_navigation_finished():
        var next_position = nav_agent.get_next_path_position()
        var direction = global_position.direction_to(next_position)

        velocity = direction * SPEED
        look_at(global_position + direction, Vector3.UP)

        move_and_slide()

func patrol():
    if patrol_points.size() == 0:
        return

    var target = patrol_points[current_patrol_index]

    if global_position.distance_to(target) < 1.0:
        current_patrol_index = (current_patrol_index + 1) % patrol_points.size()
        target = patrol_points[current_patrol_index]

    nav_agent.target_position = target
    animation_player.play("walk")

func chase_player():
    if player == null:
        current_state = State.PATROL
        return

    var distance = global_position.distance_to(player.global_position)

    if distance <= ATTACK_RANGE:
        current_state = State.ATTACK
    elif distance > DETECTION_RANGE:
        current_state = State.PATROL
    else:
        nav_agent.target_position = player.global_position
        animation_player.play("run")

func attack_player():
    if player == null:
        current_state = State.PATROL
        return

    var distance = global_position.distance_to(player.global_position)

    if distance > ATTACK_RANGE:
        current_state = State.CHASE
    else:
        # 플레이어 공격
        look_at(player.global_position, Vector3.UP)
        animation_player.play("attack")

func perform_attack():
    # 애니메이션 이벤트에서 호출
    if player and global_position.distance_to(player.global_position) <= ATTACK_RANGE:
        if player.has_method("take_damage"):
            player.take_damage(damage)

func take_damage(amount: int):
    health -= amount

    # 피격 효과
    flash_red()

    if health <= 0:
        die()

func die():
    current_state = State.DEAD
    set_physics_process(false)

    animation_player.play("death")

    # 충돌 비활성화
    $CollisionShape3D.disabled = true

    # 일정 시간 후 제거
    await get_tree().create_timer(5.0).timeout
    queue_free()

func flash_red():
    # 머티리얼 색상 변경
    var mesh = $MeshInstance3D
    var material = mesh.get_active_material(0).duplicate()
    material.albedo_color = Color.RED

    mesh.set_surface_override_material(0, material)

    await get_tree().create_timer(0.1).timeout

    material.albedo_color = Color.WHITE

func setup_patrol_points():
    # 주변 랜덤 포인트 생성
    for i in range(4):
        var random_point = global_position + Vector3(
            randf_range(-10, 10),
            0,
            randf_range(-10, 10)
        )
        patrol_points.append(random_point)

func _on_detection_area_entered(body):
    if body.is_in_group("player"):
        player = body
        current_state = State.CHASE

func _on_detection_area_exited(body):
    if body == player:
        current_state = State.PATROL
```

## 레벨 디자인

### 1. 네비게이션 메시 설정

**NavigationRegion3D 노드 생성:**

```
World (Node3D)
├── NavigationRegion3D
│   └── Level Geometry
├── Player
└── Enemies
```

**베이킹:**
1. NavigationRegion3D 선택
2. "Bake NavigationMesh" 클릭
3. 에이전트 설정 조정

### 2. 레벨 구조

```
Level (Node3D)
├── Environment
│   ├── WorldEnvironment
│   ├── DirectionalLight3D (태양)
│   └── OmniLight3D (실내 조명들)
├── Geometry
│   ├── Floor
│   ├── Walls
│   └── Props
├── NavigationRegion3D
├── SpawnPoints
│   ├── PlayerSpawn (Marker3D)
│   ├── EnemySpawn1
│   └── EnemySpawn2
└── Triggers
    └── LevelEnd (Area3D)
```

## UI 시스템

### 1. HUD

**hud.tscn:**

```
HUD (CanvasLayer)
├── Crosshair (CenterContainer)
│   └── TextureRect
├── HealthBar (ProgressBar)
├── AmmoDisplay (VBoxContainer)
│   ├── CurrentAmmo (Label)
│   └── ReserveAmmo (Label)
└── HitMarker (TextureRect)
```

**hud.gd:**

```gdscript
extends CanvasLayer

@onready var health_bar = $HealthBar
@onready var current_ammo = $AmmoDisplay/CurrentAmmo
@onready var reserve_ammo = $AmmoDisplay/ReserveAmmo
@onready var hit_marker = $HitMarker

func _ready():
    hit_marker.modulate.a = 0

    # 플레이어/무기 시그널 연결
    var player = get_tree().get_first_node_in_group("player")
    if player:
        player.health_changed.connect(_on_health_changed)
        player.weapon.ammo_changed.connect(_on_ammo_changed)
        player.weapon.weapon_fired.connect(_on_weapon_fired)

func _on_health_changed(current, maximum):
    health_bar.max_value = maximum
    health_bar.value = current

func _on_ammo_changed(current, maximum):
    current_ammo.text = str(current)
    reserve_ammo.text = "/ " + str(maximum)

func _on_weapon_fired():
    show_hit_marker()

func show_hit_marker():
    var tween = create_tween()
    tween.tween_property(hit_marker, "modulate:a", 1.0, 0.05)
    tween.tween_property(hit_marker, "modulate:a", 0.0, 0.2)
```

## 요약

- ✅ FPS 컨트롤러 (걷기, 달리기, 웅크리기, 점프)
- ✅ 마우스 look 시스템
- ✅ 무기 시스템 (발사, 재장전, 조준)
- ✅ 적 AI (순찰, 추격, 공격)
- ✅ 네비게이션 메시
- ✅ UI (HUD, 크로스헤어, 체력, 탄약)

완전한 3D FPS 게임 완성!
