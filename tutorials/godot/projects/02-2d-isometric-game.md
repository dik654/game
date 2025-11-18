# 완전한 2D 아이소메트릭 게임 만들기

## 목차
1. [아이소메트릭이란?](#아이소메트릭이란)
2. [프로젝트 설정](#프로젝트-설정)
3. [아이소메트릭 카메라](#아이소메트릭-카메라)
4. [타일맵 시스템](#타일맵-시스템)
5. [플레이어 컨트롤](#플레이어-컨트롤)
6. [깊이 정렬](#깊이-정렬)
7. [인벤토리 시스템](#인벤토리-시스템)
8. [건물 시스템](#건물-시스템)

## 아이소메트릭이란?

### 시점
2.5D 게임 (2D 그래픽, 3D 느낌)

```
정면 (2D)        아이소메트릭 (2.5D)
  ┌─┐                ╱ ╲
  │ │               ╱   ╲
  └─┘              ╱     ╲
                   ─────────
```

### 각도
- **클래식**: 2:1 비율 (26.565°)
- **Dimetric**: 30°
- **커스텀**: 자유

### 예시 게임
- 심시티
- 디아블로 2
- 스타듀밸리
- 돈스타브

## 프로젝트 설정

### 1. 새 프로젝트

```
Project Name: Isometric Farm
Renderer: Forward+
```

### 2. 프로젝트 설정

```
Display > Window
  Width: 1920
  Height: 1080

2D > Y Sort Origin: Bottom
```

### 3. 입력 맵

```
move_up: W
move_down: S
move_left: A
move_right: D
action: E, Left Mouse
interact: F
inventory: I, Tab
```

### 4. 폴더 구조

```
res://
├── scenes/
│   ├── player/
│   ├── tiles/
│   ├── buildings/
│   ├── items/
│   └── ui/
├── assets/
│   └── isometric/
│       ├── tiles/
│       ├── characters/
│       ├── buildings/
│       └── items/
```

## 아이소메트릭 카메라

### 1. 카메라 씬

**scenes/camera/iso_camera.tscn**

```
IsoCamera (Camera2D)
└── (스크립트 연결)
```

### 2. 카메라 스크립트

**iso_camera.gd:**

```gdscript
extends Camera2D

@export var target: Node2D
@export var smoothing_enabled = true
@export var smoothing_speed = 5.0
@export var zoom_speed = 0.1
@export var min_zoom = 0.5
@export var max_zoom = 2.0

func _ready():
    # 아이소메트릭은 보통 고정 줌
    zoom = Vector2(1.5, 1.5)

func _process(delta):
    if target:
        if smoothing_enabled:
            global_position = global_position.lerp(target.global_position, smoothing_speed * delta)
        else:
            global_position = target.global_position

    # 줌 조절 (선택)
    handle_zoom()

func handle_zoom():
    var zoom_change = 0.0

    if Input.is_action_just_pressed("zoom_in"):
        zoom_change = zoom_speed
    elif Input.is_action_just_pressed("zoom_out"):
        zoom_change = -zoom_speed

    if zoom_change != 0:
        var new_zoom = clamp(zoom.x + zoom_change, min_zoom, max_zoom)
        zoom = Vector2(new_zoom, new_zoom)
```

## 타일맵 시스템

### 1. 아이소메트릭 타일 준비

**타일 크기:**
- Width: 64px
- Height: 32px (2:1 비율)

**타일 종류:**
- 땅 (grass, dirt, stone)
- 물 (water)
- 장식 (trees, rocks, flowers)

### 2. TileMap 설정

```
TileMap
  Tile Set: Isometric
  Tile Size: 64x32
  Tile Shape: Isometric
  Tile Layout: Diamond Down
```

### 3. Y-Sort 설정

**각 타일/오브젝트:**
```
Y Sort Enabled: On
Y Sort Origin: Bottom
```

**메인 씬:**
```
World (Node2D)
  Y Sort Enabled: On
  ├── TileMap (Ground)
  ├── TileMap (Water)
  ├── YSort (Node2D) - 캐릭터 및 오브젝트
  │   ├── Player
  │   ├── Trees
  │   └── Buildings
  └── TileMap (Overlay)
```

## 플레이어 컨트롤

### 1. 플레이어 씬

```
Player (CharacterBody2D)
├── AnimatedSprite2D
├── CollisionShape2D
├── Shadow (Sprite2D)
└── InteractionArea (Area2D)
    └── CollisionShape2D
```

### 2. 아이소메트릭 이동

**player.gd:**

```gdscript
extends CharacterBody2D

const SPEED = 150.0

# 아이소메트릭 방향 벡터
const ISO_DIRECTIONS = {
    "up_right": Vector2(1, -0.5).normalized(),
    "up_left": Vector2(-1, -0.5).normalized(),
    "down_right": Vector2(1, 0.5).normalized(),
    "down_left": Vector2(-1, 0.5).normalized(),
}

var current_direction = Vector2.ZERO

@onready var animated_sprite = $AnimatedSprite2D
@onready var shadow = $Shadow

func _physics_process(_delta):
    handle_input()
    update_animation()
    move_and_slide()

func handle_input():
    var input_vector = Vector2.ZERO

    # 입력 받기
    if Input.is_action_pressed("move_up"):
        input_vector.y -= 1
    if Input.is_action_pressed("move_down"):
        input_vector.y += 1
    if Input.is_action_pressed("move_left"):
        input_vector.x -= 1
    if Input.is_action_pressed("move_right"):
        input_vector.x += 1

    # 아이소메트릭 변환
    if input_vector != Vector2.ZERO:
        # 8방향 이동
        velocity = convert_to_iso(input_vector.normalized()) * SPEED
        current_direction = input_vector
    else:
        velocity = Vector2.ZERO

func convert_to_iso(input: Vector2) -> Vector2:
    # 입력을 아이소메트릭 좌표로 변환
    var iso_x = input.x - input.y
    var iso_y = (input.x + input.y) * 0.5

    return Vector2(iso_x, iso_y).normalized()

func update_animation():
    if velocity.length() > 0:
        # 8방향 애니메이션
        var angle = velocity.angle()
        var direction = get_8_direction(angle)

        animated_sprite.play("walk_" + direction)
    else:
        animated_sprite.play("idle")

func get_8_direction(angle: float) -> String:
    # 각도를 8방향 문자열로 변환
    var degrees = rad_to_deg(angle)

    if degrees >= -22.5 and degrees < 22.5:
        return "east"
    elif degrees >= 22.5 and degrees < 67.5:
        return "southeast"
    elif degrees >= 67.5 and degrees < 112.5:
        return "south"
    elif degrees >= 112.5 and degrees < 157.5:
        return "southwest"
    elif degrees >= 157.5 or degrees < -157.5:
        return "west"
    elif degrees >= -157.5 and degrees < -112.5:
        return "northwest"
    elif degrees >= -112.5 and degrees < -67.5:
        return "north"
    else:  # -67.5 to -22.5
        return "northeast"
```

### 3. 애니메이션 설정

**8방향 애니메이션:**
- walk_north
- walk_northeast
- walk_east
- walk_southeast
- walk_south
- walk_southwest
- walk_west
- walk_northwest
- idle

## 깊이 정렬

### 자동 Y-Sort

Godot 4의 Y-Sort 사용

```gdscript
# Node2D
y_sort_enabled = true
```

### 커스텀 정렬

**z_index 조정:**

```gdscript
func _process(_delta):
    # Y 위치 기반 z_index
    z_index = int(global_position.y)
```

### 다층 레이어

```
레이어 구조:
Z -100: 그림자
Z 0: 땅
Z 100: 캐릭터/아이템 (Y-Sort)
Z 200: 건물 (Y-Sort)
Z 300: 지붕
Z 400: UI
```

## 인벤토리 시스템

### 1. 아이템 데이터

**item_data.gd (Resource):**

```gdscript
extends Resource
class_name ItemData

@export var id: String
@export var name: String
@export var icon: Texture2D
@export var description: String
@export var stack_size: int = 99
@export var type: ItemType

enum ItemType {
    TOOL,
    SEED,
    CROP,
    RESOURCE,
    FOOD
}
```

### 2. 인벤토리 매니저

**inventory.gd:**

```gdscript
extends Node

const MAX_SLOTS = 20

var items = []  # Array of {data: ItemData, quantity: int}

signal inventory_changed
signal item_added(item_data, quantity)
signal item_removed(item_data, quantity)

func _ready():
    # 빈 슬롯 초기화
    items.resize(MAX_SLOTS)

func add_item(item_data: ItemData, quantity: int = 1) -> bool:
    # 스택 가능한 아이템 찾기
    for i in range(MAX_SLOTS):
        if items[i] and items[i].data == item_data:
            var space = item_data.stack_size - items[i].quantity
            if space > 0:
                var add_amount = min(quantity, space)
                items[i].quantity += add_amount
                quantity -= add_amount

                item_added.emit(item_data, add_amount)
                inventory_changed.emit()

                if quantity == 0:
                    return true

    # 빈 슬롯에 추가
    for i in range(MAX_SLOTS):
        if items[i] == null:
            items[i] = {
                "data": item_data,
                "quantity": quantity
            }
            item_added.emit(item_data, quantity)
            inventory_changed.emit()
            return true

    return false  # 인벤토리 가득 참

func remove_item(item_data: ItemData, quantity: int = 1) -> bool:
    for i in range(MAX_SLOTS):
        if items[i] and items[i].data == item_data:
            if items[i].quantity >= quantity:
                items[i].quantity -= quantity

                if items[i].quantity == 0:
                    items[i] = null

                item_removed.emit(item_data, quantity)
                inventory_changed.emit()
                return true

    return false

func has_item(item_data: ItemData, quantity: int = 1) -> bool:
    var total = 0
    for item in items:
        if item and item.data == item_data:
            total += item.quantity
            if total >= quantity:
                return true
    return false

func get_item_count(item_data: ItemData) -> int:
    var total = 0
    for item in items:
        if item and item.data == item_data:
            total += item.quantity
    return total
```

### 3. 인벤토리 UI

**inventory_ui.tscn:**

```
InventoryUI (Control)
├── Panel
│   └── GridContainer (4x5)
│       └── InventorySlot x20
```

**inventory_slot.gd:**

```gdscript
extends Panel

var item_data: ItemData = null
var quantity: int = 0

@onready var icon = $Icon
@onready var quantity_label = $Quantity

func set_item(data: ItemData, qty: int):
    item_data = data
    quantity = qty

    if data:
        icon.texture = data.icon
        icon.show()
        quantity_label.text = str(qty) if qty > 1 else ""
        quantity_label.show()
    else:
        icon.hide()
        quantity_label.hide()

func _get_drag_data(_position):
    if item_data == null:
        return null

    # 드래그 프리뷰
    var preview = TextureRect.new()
    preview.texture = item_data.icon
    preview.size = Vector2(32, 32)
    set_drag_preview(preview)

    return {
        "item_data": item_data,
        "quantity": quantity,
        "source_slot": self
    }

func _can_drop_data(_position, data):
    return data is Dictionary and data.has("item_data")

func _drop_data(_position, data):
    # 아이템 교환 로직
    var temp_data = item_data
    var temp_qty = quantity

    set_item(data.item_data, data.quantity)
    data.source_slot.set_item(temp_data, temp_qty)
```

## 건물 시스템

### 1. 건물 배치

**building.gd:**

```gdscript
extends StaticBody2D
class_name Building

@export var building_name: String
@export var tile_size = Vector2(2, 2)  # 차지하는 타일 수
@export var preview_color = Color(0, 1, 0, 0.5)

var is_preview = false
var can_place = true

@onready var sprite = $Sprite2D
@onready var collision = $CollisionShape2D

func _ready():
    if is_preview:
        set_preview_mode()

func set_preview_mode():
    is_preview = true
    modulate.a = 0.5
    collision.disabled = true

    # 마우스 따라다니기
    set_physics_process(true)

func _physics_process(_delta):
    if is_preview:
        # 마우스를 타일 그리드에 스냅
        var mouse_pos = get_global_mouse_position()
        global_position = snap_to_grid(mouse_pos)

        # 배치 가능 여부 체크
        check_placement()

func snap_to_grid(pos: Vector2) -> Vector2:
    var tile_size_px = Vector2(64, 32)  # 아이소메트릭 타일 크기

    # 아이소메트릭 그리드 스냅
    var grid_x = round(pos.x / tile_size_px.x)
    var grid_y = round(pos.y / tile_size_px.y)

    return Vector2(grid_x * tile_size_px.x, grid_y * tile_size_px.y)

func check_placement():
    # 충돌 체크 (다른 건물, 물 등)
    var space_state = get_world_2d().direct_space_state

    var query = PhysicsShapeQueryParameters2D.new()
    query.shape = collision.shape
    query.transform = global_transform
    query.collision_mask = collision_mask

    var results = space_state.intersect_shape(query)

    can_place = results.size() == 0

    # 색상 변경
    if can_place:
        modulate = Color(0, 1, 0, 0.5)
    else:
        modulate = Color(1, 0, 0, 0.5)

func place():
    if not is_preview or not can_place:
        return false

    is_preview = false
    modulate = Color.WHITE
    collision.disabled = false
    set_physics_process(false)

    return true
```

### 2. 건물 배치 매니저

**building_manager.gd:**

```gdscript
extends Node

var current_preview: Building = null
var buildings = []

func start_placement(building_scene: PackedScene):
    # 기존 프리뷰 제거
    cancel_placement()

    # 새 프리뷰 생성
    current_preview = building_scene.instantiate()
    current_preview.is_preview = true
    get_tree().current_scene.add_child(current_preview)

func _input(event):
    if current_preview:
        if event.is_action_pressed("action"):
            try_place_building()
        elif event.is_action_pressed("ui_cancel"):
            cancel_placement()

func try_place_building():
    if current_preview and current_preview.can_place:
        if current_preview.place():
            buildings.append(current_preview)
            current_preview = null

func cancel_placement():
    if current_preview:
        current_preview.queue_free()
        current_preview = null
```

### 3. 농장 시스템 예제

**crop.gd:**

```gdscript
extends Node2D

@export var crop_data: CropData
@export var growth_stages: Array[Texture2D]

var current_stage = 0
var growth_timer = 0.0
var is_watered = false

@onready var sprite = $Sprite2D

func _ready():
    update_sprite()

func _process(delta):
    if current_stage < crop_data.max_stage:
        growth_timer += delta

        if is_watered and growth_timer >= crop_data.stage_time:
            grow()

func water():
    is_watered = true
    # 물 효과 표시

func grow():
    current_stage += 1
    growth_timer = 0.0
    is_watered = false
    update_sprite()

    if current_stage >= crop_data.max_stage:
        # 수확 가능
        enable_harvest()

func update_sprite():
    if current_stage < growth_stages.size():
        sprite.texture = growth_stages[current_stage]

func harvest() -> ItemData:
    if current_stage >= crop_data.max_stage:
        queue_free()
        return crop_data.harvest_item
    return null

func enable_harvest():
    # 수확 가능 표시
    $HarvestIndicator.show()
```

## 실전 팁

### 1. 타일 좌표 변환

```gdscript
func world_to_iso(world_pos: Vector2) -> Vector2:
    var iso_x = (world_pos.x - world_pos.y)
    var iso_y = (world_pos.x + world_pos.y) * 0.5
    return Vector2(iso_x, iso_y)

func iso_to_world(iso_pos: Vector2) -> Vector2:
    var world_x = (iso_pos.x + iso_pos.y * 2) * 0.5
    var world_y = (iso_pos.y * 2 - iso_pos.x) * 0.5
    return Vector2(world_x, world_y)
```

### 2. 높이 레이어

```gdscript
# 다층 높이 구현
const LAYER_HEIGHT = 16  # 픽셀

func get_height_offset(height_level: int) -> Vector2:
    return Vector2(0, -height_level * LAYER_HEIGHT)
```

### 3. 최적화

- **VisibleOnScreenNotifier2D** 사용
- **타일맵 레이어 분리**
- **LOD (Level of Detail)**

## 요약

- ✅ 아이소메트릭 타일맵
- ✅ 8방향 캐릭터 이동
- ✅ Y-Sort 깊이 정렬
- ✅ 인벤토리 시스템
- ✅ 건물 배치 시스템
- ✅ 농작물 시스템

완전한 아이소메트릭 게임 완성!
