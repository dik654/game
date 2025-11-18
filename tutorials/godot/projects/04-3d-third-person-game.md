# 완전한 3D 3인칭 게임 만들기

## 목차
1. [프로젝트 설정](#프로젝트-설정)
2. [3인칭 카메라](#3인칭-카메라)
3. [캐릭터 컨트롤러](#캐릭터-컨트롤러)
4. [애니메이션 시스템](#애니메이션-시스템)
5. [타겟 락온 시스템](#타겟-락온-시스템)
6. [전투 시스템](#전투-시스템)

## 프로젝트 설정

### 입력 맵

```
move_forward: W
move_backward: S
move_left: A
move_right: D
jump: Space
sprint: Shift
dodge: Left Shift + Space
attack_light: Left Mouse
attack_heavy: Right Mouse
lock_on: Middle Mouse
camera_up: Up
camera_down: Down
camera_left: Left
camera_right: Right
```

## 3인칭 카메라

### 카메라 씬 구조

```
Player (CharacterBody3D)
├── Model (MeshInstance3D)
├── CollisionShape3D
├── CameraPivot (Node3D)
│   └── SpringArm3D
│       └── Camera3D
└── AnimationTree
```

### 카메라 스크립트

**camera_controller.gd:**

```gdscript
extends Node3D

@export var mouse_sensitivity = 0.3
@export var controller_sensitivity = 3.0
@export var min_pitch = -60.0
@export var max_pitch = 60.0
@export var camera_distance = 5.0
@export var camera_offset = Vector3(0, 1.5, 0)

var rotation_x = 0.0
var rotation_y = 0.0

@onready var spring_arm = $SpringArm3D
@onready var camera = $SpringArm3D/Camera3D

func _ready():
    spring_arm.spring_length = camera_distance
    position = camera_offset

func _input(event):
    # 마우스 카메라 회전
    if event is InputEventMouseMotion:
        rotation_y -= event.relative.x * mouse_sensitivity * 0.01
        rotation_x -= event.relative.y * mouse_sensitivity * 0.01
        rotation_x = clamp(rotation_x, deg_to_rad(min_pitch), deg_to_rad(max_pitch))

func _process(delta):
    # 컨트롤러 카메라 회전
    var camera_input = Input.get_vector("camera_left", "camera_right", "camera_up", "camera_down")
    rotation_y -= camera_input.x * controller_sensitivity * delta
    rotation_x -= camera_input.y * controller_sensitivity * delta
    rotation_x = clamp(rotation_x, deg_to_rad(min_pitch), deg_to_rad(max_pitch))

    # 회전 적용
    rotation.x = rotation_x
    rotation.y = rotation_y

func get_camera_forward() -> Vector3:
    return -camera.global_transform.basis.z

func get_camera_right() -> Vector3:
    return camera.global_transform.basis.x
```

## 캐릭터 컨트롤러

### 플레이어 스크립트

**player.gd:**

```gdscript
extends CharacterBody3D

# 이동 상수
const WALK_SPEED = 5.0
const SPRINT_SPEED = 8.0
const JUMP_VELOCITY = 4.5
const ROTATION_SPEED = 10.0

# 회피
const DODGE_SPEED = 12.0
const DODGE_DURATION = 0.5
var is_dodging = false

# 물리
var gravity = ProjectSettings.get_setting("physics/3d/default_gravity")

# 상태
enum State { IDLE, WALKING, RUNNING, JUMPING, FALLING, ATTACKING, DODGING }
var current_state = State.IDLE

# 노드
@onready var camera_pivot = $CameraPivot
@onready var model = $Model
@onready var anim_tree = $AnimationTree
@onready var anim_state = anim_tree.get("parameters/playback")

func _physics_process(delta):
    apply_gravity(delta)
    handle_movement(delta)
    handle_actions()
    update_state()
    move_and_slide()

func apply_gravity(delta):
    if not is_on_floor():
        velocity.y -= gravity * delta

func handle_movement(delta):
    if is_dodging or current_state == State.ATTACKING:
        return

    # 입력
    var input_dir = Input.get_vector("move_left", "move_right", "move_forward", "move_backward")

    if input_dir.length() > 0:
        # 카메라 기준 방향
        var camera_forward = camera_pivot.get_camera_forward()
        var camera_right = camera_pivot.get_camera_right()

        # 평면 투영
        camera_forward.y = 0
        camera_right.y = 0
        camera_forward = camera_forward.normalized()
        camera_right = camera_right.normalized()

        # 이동 방향 계산
        var move_direction = camera_right * input_dir.x + camera_forward * -input_dir.y
        move_direction = move_direction.normalized()

        # 달리기
        var is_sprinting = Input.is_action_pressed("sprint")
        var target_speed = SPRINT_SPEED if is_sprinting else WALK_SPEED

        # 속도 적용
        velocity.x = move_direction.x * target_speed
        velocity.z = move_direction.z * target_speed

        # 캐릭터 회전 (이동 방향)
        var target_rotation = atan2(move_direction.x, move_direction.z)
        model.rotation.y = lerp_angle(model.rotation.y, target_rotation, ROTATION_SPEED * delta)

    else:
        # 감속
        velocity.x = lerp(velocity.x, 0.0, delta * 10.0)
        velocity.z = lerp(velocity.z, 0.0, delta * 10.0)

func handle_actions():
    # 점프
    if Input.is_action_just_pressed("jump") and is_on_floor():
        velocity.y = JUMP_VELOCITY

    # 회피
    if Input.is_action_just_pressed("dodge") and is_on_floor() and not is_dodging:
        dodge()

    # 공격
    if Input.is_action_just_pressed("attack_light") and is_on_floor():
        light_attack()

func dodge():
    is_dodging = true

    # 이동 방향으로 회피
    var dodge_direction = Vector3(velocity.x, 0, velocity.z).normalized()

    if dodge_direction.length() == 0:
        # 입력 없으면 뒤로 회피
        dodge_direction = -model.transform.basis.z

    velocity.x = dodge_direction.x * DODGE_SPEED
    velocity.z = dodge_direction.z * DODGE_SPEED

    anim_state.travel("dodge")

    await get_tree().create_timer(DODGE_DURATION).timeout
    is_dodging = false

func light_attack():
    current_state = State.ATTACKING
    anim_state.travel("attack_light")

    # 공격 종료 대기
    await get_tree().create_timer(0.5).timeout
    current_state = State.IDLE

func update_state():
    # 애니메이션 블렌드 트리 파라미터
    var blend_position = Vector2.ZERO

    if not is_on_floor():
        if velocity.y > 0:
            current_state = State.JUMPING
        else:
            current_state = State.FALLING
    elif velocity.length() > 0.1:
        if Input.is_action_pressed("sprint"):
            current_state = State.RUNNING
            blend_position = Vector2(0, 1)  # 달리기
        else:
            current_state = State.WALKING
            blend_position = Vector2(0, 0.5)  # 걷기
    else:
        current_state = State.IDLE
        blend_position = Vector2.ZERO

    # 애니메이션 블렌드 스페이스에 적용
    anim_tree.set("parameters/movement/blend_position", blend_position)

    # 점프/낙하 애니메이션
    if current_state == State.JUMPING:
        anim_state.travel("jump")
    elif current_state == State.FALLING:
        anim_state.travel("fall")
```

## 애니메이션 시스템

### AnimationTree 설정

**구조:**
```
AnimationTree
├── Root (StateMachine)
│   ├── Idle/Walk/Run (BlendSpace2D)
│   ├── Jump
│   ├── Fall
│   ├── Attack_Light
│   ├── Attack_Heavy
│   └── Dodge
```

### BlendSpace2D 설정

**Movement (Idle/Walk/Run):**
```
Y축 (속도):
  0.0: Idle
  0.5: Walk
  1.0: Run

X축 (방향):
  -1.0: 왼쪽
  0.0: 전방
  1.0: 오른쪽
```

### 애니메이션 전환

```
Idle → Walk: 0.2초
Walk → Run: 0.3초
Any → Jump: 즉시
Jump → Fall: 자동 (애니메이션 종료 시)
Fall → Idle: 0.2초 (착지 시)
Any → Attack: 즉시
Attack → Idle: 자동
```

## 타겟 락온 시스템

### 락온 스크립트

**target_lock.gd:**

```gdscript
extends Node3D

@export var lock_range = 20.0
@export var lock_indicator: PackedScene

var locked_target: Node3D = null
var available_targets = []

@onready var camera = $CameraPivot/SpringArm3D/Camera3D

signal target_locked(target)
signal target_unlocked

func _ready():
    # 락온 가능한 적 감지
    var enemies = get_tree().get_nodes_in_group("enemies")
    for enemy in enemies:
        if enemy.has_signal("died"):
            enemy.died.connect(_on_enemy_died.bind(enemy))

func _process(_delta):
    if Input.is_action_just_pressed("lock_on"):
        toggle_lock()

    if locked_target:
        update_lock()

func toggle_lock():
    if locked_target:
        unlock_target()
    else:
        lock_nearest_target()

func lock_nearest_target():
    update_available_targets()

    if available_targets.is_empty():
        return

    # 가장 가까운 타겟 찾기
    var nearest = null
    var nearest_distance = INF

    for target in available_targets:
        var distance = global_position.distance_to(target.global_position)
        if distance < nearest_distance:
            nearest_distance = distance
            nearest = target

    lock_target(nearest)

func lock_target(target: Node3D):
    locked_target = target

    # 락온 인디케이터 생성
    if lock_indicator:
        var indicator = lock_indicator.instantiate()
        target.add_child(indicator)

    target_locked.emit(target)

func unlock_target():
    if locked_target:
        # 인디케이터 제거
        for child in locked_target.get_children():
            if child.name == "LockIndicator":
                child.queue_free()

        target_unlocked.emit()
        locked_target = null

func update_lock():
    if not is_instance_valid(locked_target):
        unlock_target()
        return

    var distance = global_position.distance_to(locked_target.global_position)

    if distance > lock_range:
        unlock_target()
        return

    # 카메라를 타겟 방향으로 회전
    var camera_pivot = $CameraPivot
    var target_position = locked_target.global_position
    var direction = (target_position - global_position).normalized()

    var target_rotation_y = atan2(direction.x, direction.z)
    camera_pivot.rotation_y = lerp_angle(
        camera_pivot.rotation_y,
        target_rotation_y,
        0.1
    )

func update_available_targets():
    available_targets.clear()

    var enemies = get_tree().get_nodes_in_group("enemies")
    for enemy in enemies:
        var distance = global_position.distance_to(enemy.global_position)
        if distance <= lock_range:
            available_targets.append(enemy)

func _on_enemy_died(enemy):
    if locked_target == enemy:
        unlock_target()

    available_targets.erase(enemy)
```

## 전투 시스템

### 콤보 시스템

**combo_system.gd:**

```gdscript
extends Node

const MAX_COMBO_TIME = 1.5

var combo_count = 0
var last_attack_time = 0.0

var combos = {
    1: {"damage": 10, "animation": "attack_1"},
    2: {"damage": 15, "animation": "attack_2"},
    3: {"damage": 25, "animation": "attack_3_finisher"}
}

@onready var player = get_parent()

func perform_attack():
    var current_time = Time.get_ticks_msec() / 1000.0

    # 콤보 타임아웃 체크
    if current_time - last_attack_time > MAX_COMBO_TIME:
        combo_count = 0

    combo_count += 1

    if combo_count > combos.size():
        combo_count = 1

    var combo_data = combos[combo_count]

    # 애니메이션 재생
    player.anim_state.travel(combo_data.animation)

    # 공격 판정
    await get_tree().create_timer(0.3).timeout
    check_hit(combo_data.damage)

    last_attack_time = current_time

func check_hit(damage: int):
    # 전방 타겟 감지
    var space_state = get_world_3d().direct_space_state

    var query = PhysicsShapeQueryParameters3D.new()
    var shape = SphereShape3D.new()
    shape.radius = 2.0
    query.shape = shape

    # 캐릭터 전방
    var forward_position = player.global_position + player.model.transform.basis.z * -2.0
    query.transform.origin = forward_position

    var results = space_state.intersect_shape(query)

    for result in results:
        var collider = result.collider
        if collider.is_in_group("enemies"):
            if collider.has_method("take_damage"):
                collider.take_damage(damage)

                # 히트 스탑
                Engine.time_scale = 0.1
                await get_tree().create_timer(0.05).timeout
                Engine.time_scale = 1.0
```

### 스태미나 시스템

**stamina.gd:**

```gdscript
extends Node

@export var max_stamina = 100.0
@export var stamina_regen_rate = 10.0
@export var dodge_cost = 25.0
@export var sprint_cost_per_second = 10.0

var current_stamina = max_stamina
var is_exhausted = false

signal stamina_changed(current, maximum)

func _process(delta):
    # 자연 회복
    if current_stamina < max_stamina:
        regenerate(delta)

    # 달리기 소모
    if Input.is_action_pressed("sprint"):
        consume(sprint_cost_per_second * delta)

func consume(amount: float) -> bool:
    if current_stamina >= amount:
        current_stamina -= amount
        stamina_changed.emit(current_stamina, max_stamina)

        if current_stamina == 0:
            is_exhausted = true

        return true
    return false

func regenerate(delta: float):
    if not is_exhausted and not Input.is_action_pressed("sprint"):
        current_stamina = min(max_stamina, current_stamina + stamina_regen_rate * delta)
        stamina_changed.emit(current_stamina, max_stamina)

    # 탈진 회복
    if is_exhausted and current_stamina >= max_stamina * 0.3:
        is_exhausted = false

func can_dodge() -> bool:
    return consume(dodge_cost)
```

### 보스 전투

**boss.gd:**

```gdscript
extends CharacterBody3D

enum Phase { PHASE_1, PHASE_2, PHASE_3 }
enum AttackPattern { MELEE, RANGED, AOE, CHARGE }

@export var max_health = 1000
@export var phase_2_threshold = 0.66
@export var phase_3_threshold = 0.33

var current_health = max_health
var current_phase = Phase.PHASE_1
var player: CharacterBody3D

@onready var anim_tree = $AnimationTree
@onready var anim_state = anim_tree.get("parameters/playback")

func _ready():
    player = get_tree().get_first_node_in_group("player")

func _physics_process(_delta):
    match current_phase:
        Phase.PHASE_1:
            phase_1_behavior()
        Phase.PHASE_2:
            phase_2_behavior()
        Phase.PHASE_3:
            phase_3_behavior()

func phase_1_behavior():
    # 기본 패턴
    var pattern = choose_attack_pattern([
        {AttackPattern.MELEE: 60},
        {AttackPattern.RANGED: 30},
        {AttackPattern.AOE: 10}
    ])

    execute_attack(pattern)

func phase_2_behavior():
    # 더 공격적
    var pattern = choose_attack_pattern([
        {AttackPattern.MELEE: 40},
        {AttackPattern.RANGED: 30},
        {AttackPattern.CHARGE: 20},
        {AttackPattern.AOE: 10}
    ])

    execute_attack(pattern)

func phase_3_behavior():
    # 최종 페이즈 - 모든 공격 활용
    var pattern = choose_attack_pattern([
        {AttackPattern.MELEE: 30},
        {AttackPattern.RANGED: 25},
        {AttackPattern.CHARGE: 25},
        {AttackPattern.AOE: 20}
    ])

    execute_attack(pattern)

func choose_attack_pattern(weights: Array) -> AttackPattern:
    var total = 0
    for weight_dict in weights:
        total += weight_dict.values()[0]

    var rand_value = randi() % total
    var cumulative = 0

    for weight_dict in weights:
        var pattern = weight_dict.keys()[0]
        var weight = weight_dict[pattern]
        cumulative += weight

        if rand_value < cumulative:
            return pattern

    return AttackPattern.MELEE

func execute_attack(pattern: AttackPattern):
    match pattern:
        AttackPattern.MELEE:
            melee_attack()
        AttackPattern.RANGED:
            ranged_attack()
        AttackPattern.AOE:
            aoe_attack()
        AttackPattern.CHARGE:
            charge_attack()

func melee_attack():
    anim_state.travel("melee_combo")
    await get_tree().create_timer(2.0).timeout

func ranged_attack():
    anim_state.travel("cast_spell")
    spawn_projectile()
    await get_tree().create_timer(1.5).timeout

func aoe_attack():
    anim_state.travel("ground_slam")
    await get_tree().create_timer(1.0).timeout
    create_shockwave()
    await get_tree().create_timer(1.0).timeout

func charge_attack():
    anim_state.travel("charge")
    # 플레이어 방향으로 돌진
    var direction = (player.global_position - global_position).normalized()
    velocity = direction * 15.0

    await get_tree().create_timer(1.0).timeout
    velocity = Vector3.ZERO

func take_damage(amount: int):
    current_health -= amount

    var health_percent = float(current_health) / float(max_health)

    # 페이즈 전환
    if current_phase == Phase.PHASE_1 and health_percent <= phase_2_threshold:
        transition_to_phase_2()
    elif current_phase == Phase.PHASE_2 and health_percent <= phase_3_threshold:
        transition_to_phase_3()

    if current_health <= 0:
        die()

func transition_to_phase_2():
    current_phase = Phase.PHASE_2
    anim_state.travel("power_up")
    # 특수 효과

func transition_to_phase_3():
    current_phase = Phase.PHASE_3
    anim_state.travel("enrage")
    # 최종 형태

func die():
    anim_state.travel("death")
    set_physics_process(false)
    # 승리 처리
```

## 요약

- ✅ 3인칭 카메라 시스템
- ✅ 캐릭터 컨트롤러 (이동, 회피)
- ✅ AnimationTree 블렌드 시스템
- ✅ 타겟 락온 시스템
- ✅ 콤보 전투 시스템
- ✅ 스태미나 시스템
- ✅ 보스 전투 (페이즈)

완전한 3D 3인칭 액션 게임 완성!
