# Godot 입력 시스템 완벽 가이드

## 목차
1. [입력 시스템 개요](#입력-시스템-개요)
2. [Input Map 설정](#input-map-설정)
3. [키보드 입력](#키보드-입력)
4. [마우스 입력](#마우스-입력)
5. [게임패드/컨트롤러](#게임패드컨트롤러)
6. [터치 입력](#터치-입력)
7. [입력 처리 최적화](#입력-처리-최적화)
8. [멀티플레이어 입력](#멀티플레이어-입력)

## 입력 시스템 개요

### 입력 처리 방식

**1. _input(event)** - 모든 입력 이벤트
```gdscript
func _input(event):
    # 모든 입력 이벤트가 여기로 옴
    # UI에서 처리되지 않은 것도 포함
    if event is InputEventKey:
        print("키 입력!")
```

**2. _unhandled_input(event)** - UI가 처리 안 한 입력
```gdscript
func _unhandled_input(event):
    # UI가 사용하지 않은 입력만
    # 게임 플레이 입력 처리에 적합
    if event is InputEventMouseButton:
        print("게임 클릭!")
```

**3. _gui_input(event)** - Control 노드 전용
```gdscript
extends Control

func _gui_input(event):
    # Control 노드 영역 내 입력만
    if event is InputEventMouseButton:
        print("UI 클릭!")
```

**차이점:**
```
사용자 클릭
    ↓
_gui_input (Control)    ← UI 버튼 등
    ↓ (처리 안 됨)
_input (모든 노드)      ← 로그, 디버그 등
    ↓ (처리 안 됨)
_unhandled_input        ← 게임 플레이
```

## Input Map 설정

### Input Map이란?

물리적 입력을 논리적 액션으로 매핑

```
물리적:  W 키, 위 화살표, 게임패드 왼쪽 스틱 위
   ↓
논리적:  "move_forward" 액션
   ↓
게임:    캐릭터 앞으로 이동
```

### Input Map 설정 방법

**Project > Project Settings > Input Map**

#### 1. 새 액션 추가

```
단계별:
1. Project 메뉴 클릭
2. Project Settings 선택
3. 상단 탭에서 "Input Map" 클릭
4. "Add New Action" 입력창에 액션 이름 입력
   예: "jump"
5. "Add" 버튼 클릭

결과: 새 액션 "jump" 생성됨
```

#### 2. 키 바인딩 추가

```
단계별:
1. 생성된 액션 "jump" 옆 + 버튼 클릭
2. 메뉴가 나타남:
   - All
   - Key
   - Mouse Button
   - Joypad Button
   - Joypad Axis
3. "Key" 선택
4. "Listening for input..." 상태
5. Space 키 누르기
6. 자동으로 "Space" 추가됨

같은 방식으로 여러 키 추가 가능:
  + 버튼 → Key → W
  + 버튼 → Key → Up Arrow
```

#### 3. 데드존 설정 (아날로그 입력용)

```
게임패드 스틱 액션:
1. + 버튼 > Joypad Axis
2. Axis: Left Stick X
3. 생성된 입력 클릭
4. Deadzone: 0.2 (20%)
   - 스틱을 살짝 건드려도 반응 안 함
   - 0.0 = 매우 민감
   - 0.5 = 절반 이상 움직여야 반응
```

### 기본 Input Map 예제

```
# 이동
move_forward: W, Up Arrow, D-pad Up, Left Stick Up
move_backward: S, Down Arrow, D-pad Down, Left Stick Down
move_left: A, Left Arrow, D-pad Left, Left Stick Left
move_right: D, Right Arrow, D-pad Right, Left Stick Right

# 행동
jump: Space, Button A (Xbox), Cross (PlayStation)
attack: Left Mouse Button, Button X (Xbox), Square (PS)
interact: E, Button A
run: Shift, Left Trigger

# UI
ui_accept: Space, Enter, Button A
ui_cancel: Escape, Button B
ui_up: Up, D-pad Up
ui_down: Down, D-pad Down
ui_left: Left, D-pad Left
ui_right: Right, D-pad Right

# 카메라
camera_left: Q, Right Stick Left
camera_right: E, Right Stick Right
zoom_in: Mouse Wheel Up, Right Trigger
zoom_out: Mouse Wheel Down, Left Trigger

# 기타
pause: Escape, Start Button
inventory: I, Tab, Select Button
map: M, Back Button
```

## 키보드 입력

### 액션 기반 입력 (권장)

**Input.is_action_pressed()** - 현재 눌려있는지
```gdscript
func _process(delta):
    if Input.is_action_pressed("move_forward"):
        position.y -= 100 * delta  # 계속 앞으로
```

**Input.is_action_just_pressed()** - 방금 눌렀는지 (1프레임)
```gdscript
func _process(delta):
    if Input.is_action_just_pressed("jump"):
        velocity.y = -500  # 점프 (한 번만)
```

**Input.is_action_just_released()** - 방금 뗐는지
```gdscript
func _process(delta):
    if Input.is_action_just_released("charge"):
        fire_charged_shot()  # 차지샷 발사
```

### 이벤트 기반 입력

**_input(event)에서 처리:**
```gdscript
func _input(event):
    # 키보드 이벤트
    if event is InputEventKey:
        if event.pressed:
            print("키 눌림: ", event.keycode)

            # 특정 키 확인
            if event.keycode == KEY_ESCAPE:
                get_tree().quit()

            # Ctrl, Shift, Alt 조합
            if event.keycode == KEY_S and event.ctrl_pressed:
                save_game()  # Ctrl + S

            if event.keycode == KEY_Q and event.shift_pressed:
                print("Shift + Q")
```

### 전체 키 코드 예제

```gdscript
# 문자 키
KEY_A, KEY_B, ... KEY_Z

# 숫자 키
KEY_0, KEY_1, ... KEY_9

# 화살표
KEY_LEFT, KEY_RIGHT, KEY_UP, KEY_DOWN

# 기능 키
KEY_ESCAPE, KEY_ENTER, KEY_SPACE, KEY_TAB
KEY_BACKSPACE, KEY_DELETE, KEY_INSERT
KEY_HOME, KEY_END, KEY_PAGEUP, KEY_PAGEDOWN

# 수식 키
KEY_SHIFT, KEY_CTRL, KEY_ALT, KEY_META (Win/Cmd)

# F 키
KEY_F1, KEY_F2, ... KEY_F12

# 숫자 패드
KEY_KP_0, KEY_KP_1, ... KEY_KP_9
KEY_KP_MULTIPLY, KEY_KP_DIVIDE, KEY_KP_ADD, KEY_KP_SUBTRACT
KEY_KP_ENTER

# 특수
KEY_PRINT, KEY_SCROLLLOCK, KEY_PAUSE
KEY_CAPSLOCK, KEY_NUMLOCK
```

### 텍스트 입력

**LineEdit / TextEdit에서 자동 처리됨**

**직접 처리:**
```gdscript
func _input(event):
    if event is InputEventKey:
        if event.pressed and not event.echo:
            var unicode = event.unicode
            if unicode != 0:
                var character = char(unicode)
                text_input += character
                print("입력: ", character)
```

### 키 조합

```gdscript
func _input(event):
    if event is InputEventKey and event.pressed:
        # Ctrl + Shift + A
        if event.keycode == KEY_A and event.ctrl_pressed and event.shift_pressed:
            print("Ctrl + Shift + A")

        # Alt + F4
        if event.keycode == KEY_F4 and event.alt_pressed:
            get_tree().quit()

        # Ctrl + C (복사)
        if event.keycode == KEY_C and event.ctrl_pressed:
            copy_to_clipboard()

        # Ctrl + V (붙여넣기)
        if event.keycode == KEY_V and event.ctrl_pressed:
            paste_from_clipboard()
```

## 마우스 입력

### 마우스 버튼

```gdscript
func _input(event):
    if event is InputEventMouseButton:
        if event.pressed:
            match event.button_index:
                MOUSE_BUTTON_LEFT:
                    print("왼쪽 클릭: ", event.position)

                MOUSE_BUTTON_RIGHT:
                    print("오른쪽 클릭")

                MOUSE_BUTTON_MIDDLE:
                    print("휠 클릭")

                MOUSE_BUTTON_WHEEL_UP:
                    zoom_in()

                MOUSE_BUTTON_WHEEL_DOWN:
                    zoom_out()

                MOUSE_BUTTON_XBUTTON1:
                    print("마우스 버튼 4 (뒤로)")

                MOUSE_BUTTON_XBUTTON2:
                    print("마우스 버튼 5 (앞으로)")
```

### 마우스 이동

```gdscript
func _input(event):
    if event is InputEventMouseMotion:
        # 현재 위치
        print("마우스 위치: ", event.position)

        # 이동량
        print("이동: ", event.relative)

        # 속도
        print("속도: ", event.velocity)
```

### 마우스 모드

**Visible (기본)** - 보이는 일반 커서
```gdscript
Input.mouse_mode = Input.MOUSE_MODE_VISIBLE
```

**Hidden** - 숨김
```gdscript
Input.mouse_mode = Input.MOUSE_MODE_HIDDEN
```

**Captured** - 캡처됨 (FPS 게임)
```gdscript
Input.mouse_mode = Input.MOUSE_MODE_CAPTURED
# 마우스가 화면 중앙에 고정
# 이동 이벤트만 받음
```

**Confined** - 창 안에 가둠
```gdscript
Input.mouse_mode = Input.MOUSE_MODE_CONFINED
# 마우스가 창 밖으로 못 나감
```

### 마우스 위치

```gdscript
# 스크린 좌표 (픽셀)
var mouse_pos = get_viewport().get_mouse_position()

# 전역 좌표 (게임 월드)
var global_mouse_pos = get_global_mouse_position()

# 2D
var world_pos = get_global_mouse_position()

# 3D (레이캐스트)
func get_mouse_3d_position():
    var camera = get_viewport().get_camera_3d()
    var mouse_pos = get_viewport().get_mouse_position()

    var from = camera.project_ray_origin(mouse_pos)
    var to = from + camera.project_ray_normal(mouse_pos) * 1000

    var space_state = get_world_3d().direct_space_state
    var query = PhysicsRayQueryParameters3D.create(from, to)
    var result = space_state.intersect_ray(query)

    if result:
        return result.position
    return null
```

### 드래그 앤 드롭

```gdscript
var dragging = false
var drag_start_pos = Vector2.ZERO
var drag_offset = Vector2.ZERO

func _input(event):
    if event is InputEventMouseButton:
        if event.button_index == MOUSE_BUTTON_LEFT:
            if event.pressed:
                # 드래그 시작
                dragging = true
                drag_start_pos = event.position
                drag_offset = position - event.position
            else:
                # 드래그 종료
                dragging = false

    if event is InputEventMouseMotion:
        if dragging:
            # 드래그 중
            position = event.position + drag_offset
```

### FPS 카메라 (마우스 look)

```gdscript
extends CharacterBody3D

@export var sensitivity = 0.003

@onready var head = $Head
@onready var camera = $Head/Camera3D

func _ready():
    Input.mouse_mode = Input.MOUSE_MODE_CAPTURED

func _input(event):
    if event is InputEventMouseMotion:
        # 좌우 회전 (몸)
        rotate_y(-event.relative.x * sensitivity)

        # 상하 회전 (머리)
        head.rotate_x(-event.relative.y * sensitivity)
        head.rotation.x = clamp(head.rotation.x, -PI/2, PI/2)

func _unhandled_input(event):
    # ESC로 마우스 해제
    if event.is_action_pressed("ui_cancel"):
        Input.mouse_mode = Input.MOUSE_MODE_VISIBLE
```

## 게임패드/컨트롤러

### 연결 확인

```gdscript
func _ready():
    # 연결된 조이패드 확인
    var joypads = Input.get_connected_joypads()
    print("연결된 컨트롤러: ", joypads.size())

    for joy_id in joypads:
        var name = Input.get_joy_name(joy_id)
        print("컨트롤러 %d: %s" % [joy_id, name])

# 시그널로 감지
func _ready():
    Input.joy_connection_changed.connect(_on_joy_connection_changed)

func _on_joy_connection_changed(device, connected):
    if connected:
        print("컨트롤러 %d 연결됨: %s" % [device, Input.get_joy_name(device)])
    else:
        print("컨트롤러 %d 연결 해제됨" % device)
```

### 버튼 입력

```gdscript
func _input(event):
    if event is InputEventJoypadButton:
        if event.pressed:
            match event.button_index:
                JOY_BUTTON_A:  # Xbox A, PS Cross
                    print("A 버튼")

                JOY_BUTTON_B:  # Xbox B, PS Circle
                    print("B 버튼")

                JOY_BUTTON_X:  # Xbox X, PS Square
                    print("X 버튼")

                JOY_BUTTON_Y:  # Xbox Y, PS Triangle
                    print("Y 버튼")

                JOY_BUTTON_LEFT_SHOULDER:  # LB/L1
                    print("왼쪽 범퍼")

                JOY_BUTTON_RIGHT_SHOULDER:  # RB/R1
                    print("오른쪽 범퍼")

                JOY_BUTTON_START:
                    print("시작 버튼")

                JOY_BUTTON_BACK:  # Select/Share
                    print("뒤로 버튼")

                JOY_BUTTON_LEFT_STICK:  # L3
                    print("왼쪽 스틱 클릭")

                JOY_BUTTON_RIGHT_STICK:  # R3
                    print("오른쪽 스틱 클릭")

                JOY_BUTTON_DPAD_UP:
                    print("D-pad 위")

                JOY_BUTTON_DPAD_DOWN:
                    print("D-pad 아래")

                JOY_BUTTON_DPAD_LEFT:
                    print("D-pad 왼쪽")

                JOY_BUTTON_DPAD_RIGHT:
                    print("D-pad 오른쪽")
```

### 아날로그 스틱/트리거

```gdscript
func _process(delta):
    # 왼쪽 스틱
    var left_stick_x = Input.get_joy_axis(0, JOY_AXIS_LEFT_X)
    var left_stick_y = Input.get_joy_axis(0, JOY_AXIS_LEFT_Y)

    # 오른쪽 스틱
    var right_stick_x = Input.get_joy_axis(0, JOY_AXIS_RIGHT_X)
    var right_stick_y = Input.get_joy_axis(0, JOY_AXIS_RIGHT_Y)

    # 트리거
    var left_trigger = Input.get_joy_axis(0, JOY_AXIS_TRIGGER_LEFT)
    var right_trigger = Input.get_joy_axis(0, JOY_AXIS_TRIGGER_RIGHT)

    # 값 범위: -1.0 ~ 1.0 (트리거는 0.0 ~ 1.0)

    # 데드존 적용
    if abs(left_stick_x) < 0.2:
        left_stick_x = 0

    # 캐릭터 이동
    velocity.x = left_stick_x * SPEED
    velocity.z = left_stick_y * SPEED
```

### 진동 (Rumble)

```gdscript
func vibrate(device_id, weak_magnitude, strong_magnitude, duration):
    # weak_magnitude: 약한 진동 (0.0 ~ 1.0)
    # strong_magnitude: 강한 진동 (0.0 ~ 1.0)
    # duration: 지속 시간 (초)

    Input.start_joy_vibration(device_id, weak_magnitude, strong_magnitude, duration)

# 예시
func on_hit():
    vibrate(0, 0.5, 0.8, 0.3)  # 피격 시

func on_explosion():
    vibrate(0, 1.0, 1.0, 0.5)  # 폭발 시

# 진동 중지
func stop_vibration(device_id):
    Input.stop_joy_vibration(device_id)
```

### 멀티플레이어 컨트롤러

```gdscript
# 2명 로컬 멀티플레이어
extends Node

var player_1_device = 0
var player_2_device = 1

func _process(delta):
    # 플레이어 1
    var p1_move = Input.get_vector(
        "p1_left", "p1_right",
        "p1_up", "p1_down",
        player_1_device
    )

    # 플레이어 2
    var p2_move = Input.get_vector(
        "p2_left", "p2_right",
        "p2_up", "p2_down",
        player_2_device
    )
```

## 터치 입력

### 터치 이벤트

```gdscript
func _input(event):
    if event is InputEventScreenTouch:
        if event.pressed:
            print("터치 시작: ", event.position)
            print("터치 인덱스: ", event.index)  # 멀티터치용
        else:
            print("터치 종료")

    if event is InputEventScreenDrag:
        print("드래그: ", event.relative)
```

### 멀티터치

```gdscript
var touches = {}

func _input(event):
    if event is InputEventScreenTouch:
        if event.pressed:
            touches[event.index] = event.position
        else:
            touches.erase(event.index)

    if event is InputEventScreenDrag:
        if event.index in touches:
            touches[event.index] = event.position

    # 핀치 줌
    if touches.size() == 2:
        var touch_points = touches.values()
        var distance = touch_points[0].distance_to(touch_points[1])
        print("핀치 거리: ", distance)
```

### 가상 조이스틱 (모바일)

```gdscript
extends Control

var is_pressed = false
var center_position = Vector2.ZERO
var current_position = Vector2.ZERO

func _gui_input(event):
    if event is InputEventScreenTouch:
        if event.pressed:
            is_pressed = true
            center_position = event.position
            current_position = event.position
        else:
            is_pressed = false
            current_position = center_position

    if event is InputEventScreenDrag:
        if is_pressed:
            current_position = event.position

func get_direction() -> Vector2:
    if not is_pressed:
        return Vector2.ZERO

    var direction = (current_position - center_position).normalized()
    var strength = center_position.distance_to(current_position) / 100.0
    strength = clamp(strength, 0.0, 1.0)

    return direction * strength
```

## 입력 처리 최적화

### 입력 버퍼링

```gdscript
# 점프 버퍼: 점프 입력을 짧은 시간 기억
var jump_buffer_time = 0.1
var jump_buffer_timer = 0.0

func _process(delta):
    if Input.is_action_just_pressed("jump"):
        jump_buffer_timer = jump_buffer_time

    jump_buffer_timer -= delta

    if jump_buffer_timer > 0 and is_on_floor():
        jump()
        jump_buffer_timer = 0
```

### 코요테 타임

```gdscript
# 플랫폼에서 떨어진 후 짧은 시간 동안 점프 가능
var coyote_time = 0.1
var coyote_timer = 0.0

func _physics_process(delta):
    if is_on_floor():
        coyote_timer = coyote_time
    else:
        coyote_timer -= delta

    if Input.is_action_just_pressed("jump") and coyote_timer > 0:
        jump()
        coyote_timer = 0
```

### 입력 디바운스

```gdscript
# 버튼 연타 방지
var last_attack_time = 0.0
var attack_cooldown = 0.5

func _process(delta):
    if Input.is_action_just_pressed("attack"):
        var current_time = Time.get_ticks_msec() / 1000.0

        if current_time - last_attack_time >= attack_cooldown:
            attack()
            last_attack_time = current_time
```

### 입력 우선순위

```gdscript
# UI가 활성화되면 게임 입력 무시
func _unhandled_input(event):
    if is_ui_active():
        return  # UI 사용 중이면 게임 입력 무시

    # 게임 플레이 입력 처리
    if event.is_action_pressed("attack"):
        attack()
```

## 실전 예제

### 완전한 플레이어 입력 컨트롤러

```gdscript
extends CharacterBody2D

const SPEED = 200.0
const JUMP_VELOCITY = -400.0

var gravity = ProjectSettings.get_setting("physics/2d/default_gravity")

# 입력 버퍼
var jump_buffer = 0.0
const JUMP_BUFFER_TIME = 0.1

# 코요테 타임
var coyote_timer = 0.0
const COYOTE_TIME = 0.1

func _physics_process(delta):
    # 중력
    if not is_on_floor():
        velocity.y += gravity * delta
        coyote_timer -= delta
    else:
        coyote_timer = COYOTE_TIME

    # 점프 버퍼
    if Input.is_action_just_pressed("jump"):
        jump_buffer = JUMP_BUFFER_TIME

    jump_buffer -= delta

    # 점프 실행
    if jump_buffer > 0 and coyote_timer > 0:
        velocity.y = JUMP_VELOCITY
        jump_buffer = 0
        coyote_timer = 0

    # 이동 (키보드 + 게임패드)
    var direction = Input.get_axis("move_left", "move_right")
    velocity.x = direction * SPEED

    move_and_slide()
```

### 통합 입력 핸들러 (AutoLoad)

```gdscript
# input_handler.gd (AutoLoad)
extends Node

signal action_pressed(action)
signal action_released(action)

var input_enabled = true

func _input(event):
    if not input_enabled:
        return

    # 액션 모니터링
    for action in InputMap.get_actions():
        if event.is_action_pressed(action):
            action_pressed.emit(action)
        elif event.is_action_released(action):
            action_released.emit(action)

func enable_input():
    input_enabled = true

func disable_input():
    input_enabled = false

# 사용 예
func _ready():
    InputHandler.action_pressed.connect(_on_action_pressed)

func _on_action_pressed(action):
    print("액션 발생: ", action)
```

## 요약

- ✅ Input Map 완벽 설정
- ✅ 키보드/마우스/게임패드 모두 지원
- ✅ 터치 및 멀티터치
- ✅ 입력 버퍼링/코요테 타임
- ✅ 최적화 기법

완전한 입력 시스템 마스터!
