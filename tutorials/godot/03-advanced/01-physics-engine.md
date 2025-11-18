# Godot 물리 엔진 마스터하기

## 목차
1. [2D 물리 바디](#2d-물리-바디)
2. [충돌 레이어와 마스크](#충돌-레이어와-마스크)
3. [물리 속성 조정](#물리-속성-조정)
4. [레이캐스팅](#레이캐스팅)
5. [조인트와 제약](#조인트와-제약)

## 2D 물리 바디

### RigidBody2D (동적 물리 바디)
물리 시뮬레이션의 영향을 받는 객체

```gdscript
extends RigidBody2D

func _ready():
    # 물리 속성
    mass = 10.0
    gravity_scale = 1.0
    linear_damp = 0.1
    angular_damp = 0.1

func apply_force_example():
    # 힘 적용
    apply_central_force(Vector2(100, 0))
    apply_impulse(Vector2(0, -200))  # 즉각적인 힘
    apply_torque(1000)  # 회전력
```

### CharacterBody2D (캐릭터 컨트롤러)
직접 제어하는 캐릭터

```gdscript
extends CharacterBody2D

const SPEED = 300.0
const JUMP_VELOCITY = -400.0

var gravity = ProjectSettings.get_setting("physics/2d/default_gravity")

func _physics_process(delta):
    # 중력 적용
    if not is_on_floor():
        velocity.y += gravity * delta

    # 플랫폼 충돌 처리
    if is_on_floor() and Input.is_action_just_pressed("jump"):
        velocity.y = JUMP_VELOCITY

    # 이동
    var direction = Input.get_axis("left", "right")
    velocity.x = direction * SPEED

    move_and_slide()

    # 충돌 정보 확인
    for i in get_slide_collision_count():
        var collision = get_slide_collision(i)
        print("Collided with: ", collision.get_collider().name)
```

### StaticBody2D (정적 바디)
움직이지 않는 벽, 바닥 등

```gdscript
extends StaticBody2D

# 일반적으로 스크립트 필요 없음
# CollisionShape2D만 설정
```

### Area2D (영역 감지)
트리거 및 감지 영역

```gdscript
extends Area2D

func _ready():
    body_entered.connect(_on_body_entered)
    body_exited.connect(_on_body_exited)
    area_entered.connect(_on_area_entered)

func _on_body_entered(body):
    if body.is_in_group("player"):
        print("Player entered trigger")

func _on_body_exited(body):
    print("Body exited")

func _on_area_entered(area):
    print("Overlapping with another area")
```

## 충돌 레이어와 마스크

### 레이어 시스템
32개의 레이어 사용 가능 (비트 플래그)

```
Layer 1: Player
Layer 2: Enemies
Layer 3: Walls
Layer 4: Items
Layer 5: Triggers
```

### 설정 방법

#### 프로젝트 설정
```
Project Settings → Layer Names → 2D Physics
Layer 1: player
Layer 2: enemy
Layer 3: world
Layer 4: item
```

#### 코드로 설정
```gdscript
# Collision Layer (이 객체가 속한 레이어)
collision_layer = 1  # Layer 1만
collision_layer = 3  # Layer 1 + 2 (1 + 2 = 3)

# Collision Mask (이 객체가 감지하는 레이어)
collision_mask = 7  # Layer 1 + 2 + 3

# 비트 연산
func set_layer_bit(layer_num: int, enabled: bool):
    if enabled:
        collision_layer |= (1 << (layer_num - 1))
    else:
        collision_layer &= ~(1 << (layer_num - 1))

# 예: 플레이어 설정
collision_layer = 1      # Layer 1 (player)
collision_mask = 0b1110  # Layer 2, 3, 4 (enemies, world, items)
```

### 실전 예제

#### Player
```gdscript
extends CharacterBody2D

func _ready():
    # 플레이어는 레이어 1에 속함
    collision_layer = 1  # 0b0001

    # 적, 벽, 아이템과 충돌
    collision_mask = 0b1110  # Layer 2, 3, 4
```

#### Enemy
```gdscript
extends CharacterBody2D

func _ready():
    # 적은 레이어 2에 속함
    collision_layer = 2  # 0b0010

    # 플레이어, 벽과 충돌
    collision_mask = 0b0101  # Layer 1, 3
```

#### Item (Area2D)
```gdscript
extends Area2D

func _ready():
    # 아이템은 레이어 4에 속함
    collision_layer = 8  # 0b1000

    # 플레이어만 감지
    collision_mask = 1  # 0b0001
```

## 물리 속성 조정

### RigidBody2D 속성
```gdscript
extends RigidBody2D

func _ready():
    # 질량
    mass = 5.0

    # 중력 배율
    gravity_scale = 1.0  # 기본 중력
    # gravity_scale = 0.0  # 무중력
    # gravity_scale = 2.0  # 2배 중력

    # 감쇠 (저항)
    linear_damp = 0.1   # 선형 감쇠
    angular_damp = 0.5  # 각 감쇠

    # 마찰
    physics_material_override = PhysicsMaterial.new()
    physics_material_override.friction = 0.8

    # 탄성 (튕김)
    physics_material_override.bounce = 0.5

    # 연속 충돌 감지 (빠른 물체용)
    continuous_cd = RigidBody2D.CCD_MODE_CAST_SHAPE

    # 잠금
    lock_rotation = true  # 회전 금지
```

### CharacterBody2D 설정
```gdscript
extends CharacterBody2D

func _ready():
    # 바닥 설정
    floor_stop_on_slope = true
    floor_constant_speed = true
    floor_snap_length = 8.0
    floor_max_angle = deg_to_rad(45)  # 최대 경사각

    # 플랫폼
    platform_on_leave = PLATFORM_ON_LEAVE_ADD_UPWARD_VELOCITY

func _physics_process(delta):
    # 이동 시 최대 슬라이드 반복
    move_and_slide()

    # 바닥 감지
    if is_on_floor():
        print("On ground")

    # 벽 감지
    if is_on_wall():
        print("Touching wall")

    # 천장 감지
    if is_on_ceiling():
        velocity.y = 0
```

### PhysicsMaterial
```gdscript
# 물리 재질 생성
var material = PhysicsMaterial.new()
material.friction = 0.5     # 마찰력 (0 = 미끄러움, 1 = 마찰 큼)
material.bounce = 0.8       # 탄성 (0 = 안 튕김, 1 = 완전 탄성)
material.absorbent = false  # 에너지 흡수 여부

# RigidBody2D에 적용
$RigidBody2D.physics_material_override = material
```

## 레이캐스팅

### RayCast2D 노드
```gdscript
extends CharacterBody2D

@onready var raycast = $RayCast2D

func _ready():
    raycast.target_position = Vector2(0, 100)  # 아래쪽 100픽셀
    raycast.enabled = true
    raycast.collide_with_areas = true
    raycast.collide_with_bodies = true

    # 특정 레이어만 감지
    raycast.collision_mask = 0b0100  # Layer 3만

func _physics_process(delta):
    if raycast.is_colliding():
        var collider = raycast.get_collider()
        var collision_point = raycast.get_collision_point()
        var collision_normal = raycast.get_collision_normal()

        print("Hit: ", collider.name)
        print("Point: ", collision_point)
        print("Normal: ", collision_normal)
```

### 물리 레이캐스트 (PhysicsRayQueryParameters2D)
```gdscript
func shoot_raycast_from_code():
    var space_state = get_world_2d().direct_space_state

    # 레이캐스트 설정
    var query = PhysicsRayQueryParameters2D.create(
        global_position,
        global_position + Vector2(1000, 0)
    )
    query.collision_mask = 0b0110  # Layer 2, 3

    # 레이캐스트 실행
    var result = space_state.intersect_ray(query)

    if result:
        print("Hit: ", result.collider.name)
        print("Position: ", result.position)
        print("Normal: ", result.normal)
        return result.collider
    return null
```

### 복수 레이캐스트
```gdscript
func check_ground():
    var space_state = get_world_2d().direct_space_state
    var results = []

    # 3개의 레이캐스트 (왼쪽, 중앙, 오른쪽)
    var offsets = [-10, 0, 10]

    for offset in offsets:
        var query = PhysicsRayQueryParameters2D.create(
            global_position + Vector2(offset, 0),
            global_position + Vector2(offset, 50)
        )

        var result = space_state.intersect_ray(query)
        if result:
            results.append(result)

    return results.size() >= 2  # 최소 2개가 바닥을 감지하면 안정적
```

### ShapeCast2D (영역 캐스트)
```gdscript
extends CharacterBody2D

@onready var shape_cast = $ShapeCast2D

func _ready():
    # CapsuleShape2D, CircleShape2D 등 사용 가능
    var shape = CircleShape2D.new()
    shape.radius = 20
    shape_cast.shape = shape

    shape_cast.target_position = Vector2(100, 0)

func _physics_process(delta):
    shape_cast.force_shapecast_update()

    if shape_cast.is_colliding():
        var collision_count = shape_cast.get_collision_count()
        for i in collision_count:
            var collider = shape_cast.get_collider(i)
            print("Shape hit: ", collider.name)
```

## 조인트와 제약

### PinJoint2D (핀 조인트)
두 바디를 한 점에 연결

```gdscript
extends PinJoint2D

func _ready():
    node_a = get_node("../BodyA").get_path()
    node_b = get_node("../BodyB").get_path()
    softness = 0.0  # 강성 (0 = 단단함)
    bias = 0.3
```

### DampedSpringJoint2D (스프링)
```gdscript
extends DampedSpringJoint2D

func _ready():
    node_a = $BodyA.get_path()
    node_b = $BodyB.get_path()

    length = 100  # 휴식 길이
    rest_length = 100
    stiffness = 20.0  # 강성
    damping = 1.0  # 감쇠
```

### 로프 만들기
```gdscript
extends Node2D

const SEGMENT_COUNT = 10
const SEGMENT_LENGTH = 20

func _ready():
    create_rope()

func create_rope():
    var previous_body = null

    for i in SEGMENT_COUNT:
        # RigidBody2D 세그먼트
        var segment = RigidBody2D.new()
        segment.position = Vector2(0, i * SEGMENT_LENGTH)

        # 충돌 형태
        var collision = CollisionShape2D.new()
        var shape = CapsuleShape2D.new()
        shape.radius = 2
        shape.height = SEGMENT_LENGTH
        collision.shape = shape
        segment.add_child(collision)

        # 비주얼
        var sprite = Sprite2D.new()
        sprite.texture = preload("res://rope_segment.png")
        segment.add_child(sprite)

        add_child(segment)

        # 조인트로 연결
        if previous_body:
            var joint = PinJoint2D.new()
            joint.node_a = previous_body.get_path()
            joint.node_b = segment.get_path()
            joint.position = segment.position - Vector2(0, SEGMENT_LENGTH / 2)
            add_child(joint)

        previous_body = segment
```

### 물리 직접 조작
```gdscript
# PhysicsServer2D 사용 (고급)
func create_custom_physics_body():
    var space = get_world_2d().space

    # 바디 생성
    var body_rid = PhysicsServer2D.body_create()
    PhysicsServer2D.body_set_space(body_rid, space)
    PhysicsServer2D.body_set_mode(body_rid, PhysicsServer2D.BODY_MODE_RIGID)

    # 형태 생성
    var shape_rid = PhysicsServer2D.circle_shape_create()
    PhysicsServer2D.shape_set_data(shape_rid, 20)  # 반지름

    # 형태를 바디에 추가
    PhysicsServer2D.body_add_shape(body_rid, shape_rid)

    # 위치 설정
    var transform = Transform2D(0, Vector2(100, 100))
    PhysicsServer2D.body_set_state(body_rid, PhysicsServer2D.BODY_STATE_TRANSFORM, transform)

    return body_rid
```

## 실전 예제

### 플랫폼 캐릭터 컨트롤러
```gdscript
extends CharacterBody2D

const SPEED = 200.0
const JUMP_VELOCITY = -350.0
const COYOTE_TIME = 0.1
const JUMP_BUFFER = 0.1

var gravity = ProjectSettings.get_setting("physics/2d/default_gravity")
var coyote_timer = 0.0
var jump_buffer_timer = 0.0

func _physics_process(delta):
    # 중력
    if not is_on_floor():
        velocity.y += gravity * delta
        coyote_timer -= delta
    else:
        coyote_timer = COYOTE_TIME

    # 점프 버퍼
    if Input.is_action_just_pressed("jump"):
        jump_buffer_timer = JUMP_BUFFER

    jump_buffer_timer -= delta

    # 점프 (코요테 타임 + 버퍼)
    if jump_buffer_timer > 0 and coyote_timer > 0:
        velocity.y = JUMP_VELOCITY
        jump_buffer_timer = 0
        coyote_timer = 0

    # 가변 점프 높이
    if Input.is_action_just_released("jump") and velocity.y < 0:
        velocity.y *= 0.5

    # 이동
    var direction = Input.get_axis("left", "right")
    velocity.x = direction * SPEED

    move_and_slide()
```

## 다음 단계

- 고급 애니메이션 시스템
- 상태 머신 구현
- 절차적 애니메이션

## 요약

- ✅ 물리 바디 타입 이해
- ✅ 충돌 레이어 시스템
- ✅ 물리 속성 조정
- ✅ 레이캐스팅 활용
- ✅ 조인트와 제약
