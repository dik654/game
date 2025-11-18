# GDScript 기초

## 목차
1. [GDScript란?](#gdscript란)
2. [변수와 데이터 타입](#변수와-데이터-타입)
3. [함수](#함수)
4. [제어문](#제어문)
5. [연산자](#연산자)
6. [내장 함수들](#내장-함수들)
7. [주석과 문서화](#주석과-문서화)

## GDScript란?

### 개요
- Godot 전용 스크립팅 언어
- Python과 유사한 문법
- 동적 타이핑과 정적 타이핑 모두 지원
- Godot 엔진에 최적화됨

### 특징
- **간결함**: Python처럼 읽기 쉬움
- **빠름**: C++로 구현된 엔진과 밀접하게 통합
- **안전함**: 타입 힌트로 오류 사전 감지
- **통합**: Godot 에디터와 완벽히 통합

### 첫 스크립트 구조
```gdscript
extends Node

# 노드가 씬 트리에 처음 들어갈 때 호출
func _ready():
    print("Hello, Godot!")

# 매 프레임 호출
func _process(delta):
    pass
```

## 변수와 데이터 타입

### 변수 선언

#### 동적 타이핑
```gdscript
var health = 100              # 정수
var speed = 5.5               # 실수
var player_name = "Hero"      # 문자열
var is_alive = true           # 불린
```

#### 정적 타이핑 (타입 힌트)
```gdscript
var health: int = 100
var speed: float = 5.5
var player_name: String = "Hero"
var is_alive: bool = true
```

#### 타입 추론
```gdscript
var health := 100             # int로 추론
var speed := 5.5              # float로 추론
var name := "Hero"            # String으로 추론
```

### 기본 데이터 타입

#### 숫자
```gdscript
# 정수 (int)
var integer = 42
var hex_value = 0xFF          # 255
var binary = 0b1010           # 10

# 실수 (float)
var decimal = 3.14
var scientific = 1.5e3        # 1500.0
```

#### 문자열 (String)
```gdscript
var single_quote = 'Hello'
var double_quote = "World"
var multiline = """
    여러 줄
    문자열
"""

# 문자열 포맷팅
var name = "Alice"
var greeting = "Hello, %s!" % name
var formatted = "Player: {name}, Score: {score}".format({"name": name, "score": 100})
```

#### 불린 (bool)
```gdscript
var is_running = true
var is_paused = false

# 불린 연산
var result = is_running and not is_paused
```

### 컬렉션 타입

#### 배열 (Array)
```gdscript
# 일반 배열
var items = []
var numbers = [1, 2, 3, 4, 5]
var mixed = [1, "two", 3.0, true]

# 타입 지정 배열
var scores: Array[int] = [100, 95, 87]

# 배열 연산
items.append(10)              # 추가
items.insert(0, 5)            # 삽입
items.remove_at(1)            # 제거
var size = items.size()       # 크기
var first = items[0]          # 접근
```

#### 딕셔너리 (Dictionary)
```gdscript
# 기본 딕셔너리
var player = {
    "name": "Hero",
    "health": 100,
    "level": 5
}

# 접근 및 수정
var player_name = player["name"]
player["health"] = 90
player.level = 6              # 점 표기법도 가능

# 메서드
player.has("name")            # 키 존재 확인
player.keys()                 # 모든 키
player.values()               # 모든 값
player.erase("level")         # 제거
```

### Godot 특수 타입

#### Vector2 (2D 벡터)
```gdscript
var position = Vector2(100, 200)
var velocity = Vector2(5, 0)

# 컴포넌트 접근
var x = position.x
var y = position.y

# 벡터 연산
var new_pos = position + velocity
var distance = position.distance_to(Vector2.ZERO)
var normalized = velocity.normalized()
```

#### Vector3 (3D 벡터)
```gdscript
var position_3d = Vector3(10, 5, 20)
var direction = Vector3.FORWARD

# 벡터 연산
var cross = Vector3.UP.cross(Vector3.RIGHT)
var dot = direction.dot(Vector3.FORWARD)
```

#### Color
```gdscript
var red = Color(1, 0, 0)              # RGB
var transparent = Color(1, 1, 1, 0.5) # RGBA
var from_hex = Color("#FF0000")       # Hex

# 미리 정의된 색상
var white = Color.WHITE
var black = Color.BLACK
```

#### NodePath
```gdscript
var path = NodePath("Player/Sprite2D")
var node = get_node(path)
var shortcut = $"Player/Sprite2D"     # $ 단축 문법
```

### 상수
```gdscript
const MAX_HEALTH = 100
const SPEED = 300.0
const GAME_TITLE = "My Game"

# enum (열거형)
enum Direction {UP, DOWN, LEFT, RIGHT}
var current_dir = Direction.UP

# enum with values
enum {IDLE = 0, WALK = 1, RUN = 2, JUMP = 3}
```

## 함수

### 함수 정의

#### 기본 함수
```gdscript
func greet():
    print("Hello!")

func add(a, b):
    return a + b

func multiply(a: int, b: int) -> int:
    return a * b
```

#### 매개변수

```gdscript
# 기본값
func heal(amount = 10):
    health += amount

# 타입 힌트
func damage(amount: int, critical: bool = false) -> void:
    if critical:
        health -= amount * 2
    else:
        health -= amount

# 가변 인자
func sum_all(args = []):
    var total = 0
    for num in args:
        total += num
    return total
```

### 내장 함수들

#### _ready()
```gdscript
func _ready():
    # 노드가 씬에 추가될 때 한 번 호출
    print("Node ready!")
```

#### _process(delta)
```gdscript
func _process(delta):
    # 매 프레임 호출
    # delta: 이전 프레임과의 시간 차이
    rotation += 1.0 * delta
```

#### _physics_process(delta)
```gdscript
func _physics_process(delta):
    # 물리 프레임마다 호출 (60 FPS 고정)
    velocity.y += gravity * delta
    move_and_slide()
```

#### _input(event)
```gdscript
func _input(event):
    # 입력 이벤트 처리
    if event is InputEventKey:
        if event.pressed and event.keycode == KEY_SPACE:
            jump()
```

#### _unhandled_input(event)
```gdscript
func _unhandled_input(event):
    # UI가 처리하지 않은 입력만 받음
    if event is InputEventMouseButton:
        if event.pressed:
            shoot()
```

### 람다 함수 (Lambda)
```gdscript
# 간단한 람다
var multiply = func(x, y): return x * y
var result = multiply.call(5, 3)  # 15

# 콜백으로 사용
var numbers = [1, 2, 3, 4, 5]
var doubled = numbers.map(func(n): return n * 2)
```

## 제어문

### 조건문

#### if-elif-else
```gdscript
var health = 50

if health > 75:
    print("Healthy")
elif health > 25:
    print("Injured")
else:
    print("Critical")

# 한 줄 if
if is_alive: health += 10
```

#### 삼항 연산자
```gdscript
var status = "Alive" if health > 0 else "Dead"
var color = Color.GREEN if score > 100 else Color.RED
```

#### match (switch)
```gdscript
var state = "running"

match state:
    "idle":
        print("Standing still")
    "walking", "running":  # 여러 값
        print("Moving")
    "jumping":
        print("In air")
    _:  # default
        print("Unknown state")

# 패턴 매칭
match value:
    0:
        print("Zero")
    1, 2, 3:
        print("Small number")
    [1, 2]:  # 배열 패턴
        print("Array [1, 2]")
    {"name": "Hero"}:  # 딕셔너리 패턴
        print("Hero dict")
    _:
        print("Other")
```

### 반복문

#### for 루프
```gdscript
# 범위
for i in range(5):          # 0, 1, 2, 3, 4
    print(i)

for i in range(2, 10):      # 2부터 9까지
    print(i)

for i in range(0, 10, 2):   # 0, 2, 4, 6, 8
    print(i)

# 배열
var items = ["apple", "banana", "cherry"]
for item in items:
    print(item)

# 딕셔너리
var player = {"name": "Hero", "level": 5}
for key in player:
    print(key, ": ", player[key])
```

#### while 루프
```gdscript
var count = 0
while count < 5:
    print(count)
    count += 1

# 무한 루프 (조심!)
while true:
    if some_condition:
        break
```

#### break와 continue
```gdscript
for i in range(10):
    if i == 3:
        continue  # 3 건너뛰기
    if i == 7:
        break     # 7에서 종료
    print(i)      # 0, 1, 2, 4, 5, 6
```

## 연산자

### 산술 연산자
```gdscript
var a = 10
var b = 3

var add = a + b       # 13
var sub = a - b       # 7
var mul = a * b       # 30
var div = a / b       # 3.333...
var int_div = a / b as int  # 3 (정수 나눗셈)
var mod = a % b       # 1 (나머지)
var pow = a ** 2      # 100 (거듭제곱)
```

### 비교 연산자
```gdscript
var x = 5
var y = 10

x == y    # false (같음)
x != y    # true  (다름)
x < y     # true  (작음)
x > y     # false (큼)
x <= y    # true  (작거나 같음)
x >= y    # false (크거나 같음)
```

### 논리 연산자
```gdscript
var a = true
var b = false

a and b   # false
a or b    # true
not a     # false

# 단락 평가 (short-circuit)
if player != null and player.health > 0:
    # player가 null이 아닐 때만 health 확인
    pass
```

### 비트 연산자
```gdscript
var x = 5   # 0b0101
var y = 3   # 0b0011

x & y       # 1 (AND)
x | y       # 7 (OR)
x ^ y       # 6 (XOR)
~x          # -6 (NOT)
x << 1      # 10 (왼쪽 시프트)
x >> 1      # 2 (오른쪽 시프트)
```

### 할당 연산자
```gdscript
var x = 10

x += 5      # x = x + 5  → 15
x -= 3      # x = x - 3  → 12
x *= 2      # x = x * 2  → 24
x /= 4      # x = x / 4  → 6
x %= 4      # x = x % 4  → 2
```

### 기타 연산자
```gdscript
# in (포함 확인)
"a" in "apple"              # true
5 in [1, 2, 3, 4, 5]        # true
"name" in {"name": "Hero"}  # true

# is (타입 체크)
var node = Node2D.new()
node is Node                # true
node is Node2D              # true
node is Node3D              # false

# as (타입 캐스팅)
var value = 3.14
var integer = value as int  # 3
```

## 내장 함수들

### 출력 함수
```gdscript
print("Hello")                    # 일반 출력
print("A", "B", "C")              # 여러 값 출력: ABC
printerr("Error!")                # 오류 출력 (빨간색)
printt("A", "B", "C")             # 탭으로 구분: A    B    C
prints("A", "B", "C")             # 공백으로 구분: A B C
push_warning("Warning message")   # 경고
push_error("Error message")       # 오류
```

### 수학 함수
```gdscript
abs(-5)              # 5 (절대값)
sign(-10)            # -1 (부호)
floor(3.7)           # 3 (내림)
ceil(3.2)            # 4 (올림)
round(3.5)           # 4 (반올림)
clamp(15, 0, 10)     # 10 (범위 제한)
lerp(0, 100, 0.5)    # 50 (선형 보간)
min(5, 10)           # 5
max(5, 10)           # 10
sqrt(16)             # 4.0 (제곱근)
pow(2, 3)            # 8.0 (거듭제곱)
```

### 삼각 함수
```gdscript
sin(PI / 2)          # 1.0
cos(0)               # 1.0
tan(PI / 4)          # 1.0
deg_to_rad(180)      # PI
rad_to_deg(PI)       # 180
```

### 랜덤 함수
```gdscript
# 시드 설정 (재현 가능한 랜덤)
seed(12345)

# 랜덤 정수
randi()                      # 0 ~ 2^32-1
randi() % 100                # 0 ~ 99
randi_range(1, 6)            # 1 ~ 6 (주사위)

# 랜덤 실수
randf()                      # 0.0 ~ 1.0
randf_range(0.0, 10.0)       # 0.0 ~ 10.0

# 배열에서 랜덤 선택
var items = ["apple", "banana", "cherry"]
var random_item = items[randi() % items.size()]
```

### 타입 변환
```gdscript
str(123)             # "123"
int("456")           # 456
float("3.14")        # 3.14
bool(1)              # true
bool(0)              # false

# 안전한 변환
var value = "abc"
var num = int(value) if value.is_valid_int() else 0
```

### 문자열 함수
```gdscript
var text = "Hello, World!"

text.length()                    # 13
text.to_upper()                  # "HELLO, WORLD!"
text.to_lower()                  # "hello, world!"
text.begins_with("Hello")        # true
text.ends_with("!")              # true
text.contains("World")           # true
text.replace("World", "Godot")   # "Hello, Godot!"
text.split(", ")                 # ["Hello", "World!"]
text.strip_edges()               # 앞뒤 공백 제거
text.substr(0, 5)                # "Hello"
```

## 주석과 문서화

### 주석
```gdscript
# 한 줄 주석

"""
여러 줄 주석
또는 문서화 문자열
"""

var health = 100  # 인라인 주석
```

### 문서화 주석
```gdscript
## 이 함수는 플레이어에게 데미지를 입힙니다.
## [param amount] 데미지 양
## [param critical] 크리티컬 히트 여부
func take_damage(amount: int, critical: bool = false) -> void:
    if critical:
        health -= amount * 2
    else:
        health -= amount
```

### 타입 힌트 베스트 프랙티스
```gdscript
# 좋은 예
func heal_player(amount: int) -> void:
    health += amount

# 더 나은 예 (추론 사용)
func get_health() -> int:
    return health

# 노드 참조 타입 힌트
@onready var sprite: Sprite2D = $Sprite2D
@onready var animation: AnimationPlayer = $AnimationPlayer
```

## 실전 예제

### 체력 시스템
```gdscript
extends Node

var max_health: int = 100
var current_health: int = max_health

signal health_changed(new_health: int)
signal died

func take_damage(amount: int) -> void:
    current_health = max(0, current_health - amount)
    health_changed.emit(current_health)

    if current_health == 0:
        died.emit()

func heal(amount: int) -> void:
    current_health = min(max_health, current_health + amount)
    health_changed.emit(current_health)

func get_health_percentage() -> float:
    return float(current_health) / float(max_health)
```

### 인벤토리 시스템
```gdscript
extends Node

var inventory: Dictionary = {}
const MAX_STACK = 99

func add_item(item_name: String, quantity: int = 1) -> bool:
    if inventory.has(item_name):
        var current = inventory[item_name]
        if current + quantity <= MAX_STACK:
            inventory[item_name] += quantity
            return true
        else:
            return false
    else:
        inventory[item_name] = quantity
        return true

func remove_item(item_name: String, quantity: int = 1) -> bool:
    if not inventory.has(item_name):
        return false

    if inventory[item_name] >= quantity:
        inventory[item_name] -= quantity
        if inventory[item_name] == 0:
            inventory.erase(item_name)
        return true
    return false

func get_item_count(item_name: String) -> int:
    return inventory.get(item_name, 0)
```

## 다음 단계

GDScript 기초를 배웠다면:
- 시그널과 이벤트 시스템
- 노드 간 통신
- 리소스와 익스포트 변수
- 고급 GDScript 기능

## 요약

- ✅ 변수와 데이터 타입
- ✅ 함수 정의 및 사용
- ✅ 제어문 (if, match, for, while)
- ✅ 연산자
- ✅ 내장 함수
- ✅ 주석과 문서화

GDScript의 기본을 마스터했습니다!
