# 시그널과 이벤트 시스템

## 목차
1. [시그널이란?](#시그널이란)
2. [시그널 선언](#시그널-선언)
3. [시그널 연결](#시그널-연결)
4. [시그널 발생](#시그널-발생)
5. [내장 시그널](#내장-시그널)
6. [실전 예제](#실전-예제)

## 시그널이란?

시그널은 Godot의 **이벤트 시스템**입니다. 노드 간 느슨한 결합(loose coupling)으로 통신할 수 있게 합니다.

### 옵저버 패턴
```
발신자 (Emitter)  --signal-->  수신자 (Receiver)
   Player          body_entered   Enemy
```

### 장점
- **분리**: 노드들이 서로를 직접 참조하지 않음
- **재사용**: 같은 시그널을 여러 곳에서 사용
- **유지보수**: 코드 수정이 용이

## 시그널 선언

### 기본 선언
```gdscript
extends Node

signal health_changed
signal died
signal level_up
```

### 매개변수가 있는 시그널
```gdscript
signal health_changed(new_health)
signal damage_taken(amount, attacker)
signal item_collected(item_name, quantity)
```

### 타입 힌트
```gdscript
signal health_changed(new_health: int)
signal damage_taken(amount: float, attacker: Node)
signal position_updated(pos: Vector2)
```

## 시그널 연결

### 에디터에서 연결

#### 1. Node 탭에서
1. 노드 선택
2. "Node" 탭 클릭 (Inspector 옆)
3. "Signals" 섹션
4. 시그널 더블클릭
5. 연결할 노드 선택
6. "Connect" 클릭

#### 2. 자동 생성 함수
```gdscript
func _on_button_pressed():
    print("Button clicked!")
```

### 코드로 연결

#### 기본 연결
```gdscript
func _ready():
    # 시그널.connect(수신_함수)
    player.health_changed.connect(_on_player_health_changed)

func _on_player_health_changed(new_health):
    print("Health: ", new_health)
```

#### callable 사용
```gdscript
func _ready():
    player.health_changed.connect(Callable(self, "_on_health_changed"))
```

#### 람다 함수
```gdscript
func _ready():
    button.pressed.connect(func(): print("Pressed!"))
```

#### 여러 연결
```gdscript
func _ready():
    # 하나의 시그널에 여러 함수 연결
    player.died.connect(_show_game_over)
    player.died.connect(_save_score)
    player.died.connect(_play_death_sound)
```

### 연결 해제
```gdscript
func disconnect_signals():
    if player.health_changed.is_connected(_on_health_changed):
        player.health_changed.disconnect(_on_health_changed)
```

## 시그널 발생

### emit() 사용
```gdscript
signal health_changed(new_health)

func take_damage(amount):
    health -= amount
    health_changed.emit(health)  # 시그널 발생
```

### 조건부 발생
```gdscript
func take_damage(amount):
    health -= amount
    health_changed.emit(health)

    if health <= 0:
        died.emit()  # 사망 시그널
```

### 여러 매개변수
```gdscript
signal damage_taken(amount, attacker, is_critical)

func receive_damage(damage, from_node, critical = false):
    damage_taken.emit(damage, from_node, critical)
```

## 내장 시그널

### Node 시그널
```gdscript
# 씬 트리 관련
tree_entered        # 씬에 들어감
tree_exiting        # 씬에서 나감
tree_exited         # 씬에서 나감 (후)
ready               # _ready() 호출 전

# 이름 변경
renamed             # 노드 이름 변경
```

### Input 시그널
```gdscript
# Button
pressed             # 버튼 눌림
button_down         # 버튼 누르기 시작
button_up           # 버튼 떼기

# TextEdit
text_changed        # 텍스트 변경
```

### Timer 시그널
```gdscript
@onready var timer = $Timer

func _ready():
    timer.timeout.connect(_on_timer_timeout)
    timer.start()

func _on_timer_timeout():
    print("Timer finished!")
```

### Area2D 시그널
```gdscript
@onready var area = $Area2D

func _ready():
    area.body_entered.connect(_on_body_entered)
    area.body_exited.connect(_on_body_exited)
    area.area_entered.connect(_on_area_entered)

func _on_body_entered(body):
    print(body.name, " entered")

func _on_body_exited(body):
    print(body.name, " exited")
```

### AnimationPlayer 시그널
```gdscript
@onready var anim = $AnimationPlayer

func _ready():
    anim.animation_finished.connect(_on_animation_finished)

func _on_animation_finished(anim_name):
    print("Animation ", anim_name, " finished")
```

## 실전 예제

### 1. 체력 시스템

#### Player.gd
```gdscript
extends CharacterBody2D

signal health_changed(new_health, max_health)
signal died

var max_health = 100
var health = max_health

func take_damage(amount):
    health = max(0, health - amount)
    health_changed.emit(health, max_health)

    if health == 0:
        died.emit()

func heal(amount):
    health = min(max_health, health + amount)
    health_changed.emit(health, max_health)
```

#### HealthBar.gd
```gdscript
extends ProgressBar

func _ready():
    var player = get_node("/root/Main/Player")
    player.health_changed.connect(_on_player_health_changed)

func _on_player_health_changed(current, maximum):
    max_value = maximum
    value = current
```

#### UI.gd
```gdscript
extends Control

@onready var health_label = $HealthLabel

func _ready():
    var player = get_node("/root/Main/Player")
    player.health_changed.connect(_on_health_changed)
    player.died.connect(_on_player_died)

func _on_health_changed(current, maximum):
    health_label.text = "HP: %d / %d" % [current, maximum]

func _on_player_died():
    $GameOverPanel.visible = true
```

### 2. 점수 시스템

#### Coin.gd
```gdscript
extends Area2D

signal collected(value)

@export var coin_value = 10

func _ready():
    body_entered.connect(_on_body_entered)

func _on_body_entered(body):
    if body.name == "Player":
        collected.emit(coin_value)
        queue_free()
```

#### ScoreManager.gd
```gdscript
extends Node

signal score_changed(new_score)
signal high_score(score)

var score = 0
var high_score_value = 0

func add_score(amount):
    score += amount
    score_changed.emit(score)

    if score > high_score_value:
        high_score_value = score
        high_score.emit(score)

func reset():
    score = 0
    score_changed.emit(score)
```

#### Main.gd
```gdscript
extends Node2D

@onready var score_manager = $ScoreManager

func _ready():
    # 모든 코인에 연결
    for coin in get_tree().get_nodes_in_group("coins"):
        coin.collected.connect(_on_coin_collected)

    score_manager.score_changed.connect(_on_score_changed)
    score_manager.high_score.connect(_on_high_score)

func _on_coin_collected(value):
    score_manager.add_score(value)

func _on_score_changed(new_score):
    $UI/ScoreLabel.text = "Score: " + str(new_score)

func _on_high_score(score):
    print("New High Score: ", score)
```

### 3. 게임 상태 관리

#### GameManager.gd
```gdscript
extends Node

signal game_started
signal game_paused
signal game_resumed
signal game_over

enum State {MENU, PLAYING, PAUSED, GAME_OVER}
var current_state = State.MENU

func start_game():
    current_state = State.PLAYING
    game_started.emit()

func pause_game():
    if current_state == State.PLAYING:
        current_state = State.PAUSED
        get_tree().paused = true
        game_paused.emit()

func resume_game():
    if current_state == State.PAUSED:
        current_state = State.PLAYING
        get_tree().paused = false
        game_resumed.emit()

func end_game():
    current_state = State.GAME_OVER
    game_over.emit()
```

#### UI.gd
```gdscript
extends Control

@onready var game_manager = $"/root/GameManager"

func _ready():
    game_manager.game_started.connect(_on_game_started)
    game_manager.game_paused.connect(_on_game_paused)
    game_manager.game_resumed.connect(_on_game_resumed)
    game_manager.game_over.connect(_on_game_over)

func _on_game_started():
    $MenuPanel.hide()
    $HUD.show()

func _on_game_paused():
    $PausePanel.show()

func _on_game_resumed():
    $PausePanel.hide()

func _on_game_over():
    $GameOverPanel.show()
```

### 4. 적 AI 통신

#### Enemy.gd
```gdscript
extends CharacterBody2D

signal player_detected(player)
signal player_lost
signal attack_player(player)

var player_in_range = false
var player_ref = null

func _ready():
    $DetectionArea.body_entered.connect(_on_detection_enter)
    $DetectionArea.body_exited.connect(_on_detection_exit)
    $AttackArea.body_entered.connect(_on_attack_range_enter)

func _on_detection_enter(body):
    if body.name == "Player":
        player_in_range = true
        player_ref = body
        player_detected.emit(body)

func _on_detection_exit(body):
    if body.name == "Player":
        player_in_range = false
        player_ref = null
        player_lost.emit()

func _on_attack_range_enter(body):
    if body.name == "Player":
        attack_player.emit(body)
```

#### EnemyAI.gd
```gdscript
extends Node

@onready var enemy = get_parent()

enum State {IDLE, CHASE, ATTACK}
var current_state = State.IDLE

func _ready():
    enemy.player_detected.connect(_on_player_detected)
    enemy.player_lost.connect(_on_player_lost)
    enemy.attack_player.connect(_on_attack)

func _on_player_detected(player):
    current_state = State.CHASE
    print("Chasing player!")

func _on_player_lost():
    current_state = State.IDLE
    print("Lost player")

func _on_attack(player):
    current_state = State.ATTACK
    print("Attacking player!")
    player.take_damage(10)
```

## 고급 패턴

### 시그널 체인
```gdscript
# A -> B -> C 시그널 전달
# NodeA.gd
signal event_a(data)

# NodeB.gd
signal event_b(data)

func _ready():
    $NodeA.event_a.connect(_relay_to_b)

func _relay_to_b(data):
    # 데이터 가공 후 전달
    var processed = data * 2
    event_b.emit(processed)

# NodeC.gd
func _ready():
    $NodeB.event_b.connect(_on_final_event)

func _on_final_event(data):
    print("Final data: ", data)
```

### 글로벌 이벤트 버스
```gdscript
# EventBus.gd (AutoLoad)
extends Node

signal player_died
signal level_completed(level_num)
signal enemy_spawned(enemy)
signal coin_collected(value)

# 다른 스크립트에서
func _ready():
    EventBus.player_died.connect(_on_player_died)
    EventBus.coin_collected.connect(_on_coin_collected)
```

### 조건부 연결
```gdscript
func _ready():
    # 원타임 연결 (한 번만 실행)
    button.pressed.connect(_on_button_pressed, CONNECT_ONE_SHOT)

func _on_button_pressed():
    print("This will only print once")
    # 자동으로 연결 해제됨
```

## 베스트 프랙티스

### 1. 명확한 시그널 이름
```gdscript
# 좋은 예
signal health_changed
signal enemy_died
signal item_collected

# 나쁜 예
signal update
signal changed
signal event
```

### 2. 시그널 문서화
```gdscript
## 플레이어의 체력이 변경될 때 발생
## [param new_health] 새로운 체력 값
## [param max_health] 최대 체력
signal health_changed(new_health: int, max_health: int)
```

### 3. 적절한 타이밍
```gdscript
func take_damage(amount):
    var old_health = health
    health -= amount

    # 값이 실제로 변경되었을 때만 시그널 발생
    if health != old_health:
        health_changed.emit(health)
```

### 4. 메모리 관리
```gdscript
func _exit_tree():
    # 노드 제거 시 시그널 연결 해제
    if player and player.health_changed.is_connected(_on_health_changed):
        player.health_changed.disconnect(_on_health_changed)
```

## 다음 단계

시그널을 마스터했다면:
- 커스텀 리소스와 시그널
- 네트워크 멀티플레이어에서의 시그널
- 플러그인 개발과 시그널

## 요약

- ✅ 시그널 선언 및 연결
- ✅ 시그널 발생 및 수신
- ✅ 내장 시그널 활용
- ✅ 실전 패턴 구현
