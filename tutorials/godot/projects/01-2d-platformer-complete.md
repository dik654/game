# 완전한 2D 플랫포머 게임 만들기

## 목차
1. [프로젝트 개요](#프로젝트-개요)
2. [프로젝트 설정](#프로젝트-설정)
3. [플레이어 제작](#플레이어-제작)
4. [레벨 디자인](#레벨-디자인)
5. [적 AI](#적-ai)
6. [아이템 및 수집품](#아이템-및-수집품)
7. [UI 시스템](#ui-시스템)
8. [사운드 및 음악](#사운드-및-음악)
9. [게임 매니저](#게임-매니저)
10. [최종 완성](#최종-완성)

## 프로젝트 개요

### 만들 게임
클래식 2D 플랫포머 (슈퍼 마리오 스타일)

### 핵심 기능
- ✅ 플레이어 움직임 (걷기, 달리기, 점프)
- ✅ 적 AI (순찰, 추격)
- ✅ 수집 아이템 (코인, 파워업)
- ✅ 체력 시스템
- ✅ 점수 및 레벨 시스템
- ✅ 세이브/로드
- ✅ 메뉴 시스템

### 필요한 에셋
- 플레이어 스프라이트 (8 프레임 애니메이션)
- 타일셋 (땅, 벽, 플랫폼)
- 적 스프라이트
- 아이템 스프라이트
- UI 요소

**무료 에셋 출처:**
- [Kenney.nl](https://kenney.nl/assets/platformer-art-deluxe)
- [OpenGameArt.org](https://opengameart.org/)
- [Itch.io](https://itch.io/game-assets/free/tag-platformer)

## 프로젝트 설정

### 1. 새 프로젝트 생성

```
Project Name: 2D Platformer
Renderer: Forward+
Path: 원하는 경로
```

### 2. 프로젝트 설정

**Project > Project Settings**

#### Display
```
Window
  Width: 1280
  Height: 720
  Mode: Windowed

Stretch
  Mode: viewport
  Aspect: keep
```

#### Physics
```
2D
  Default Gravity: 980
```

#### Input Map
```
move_left: A, Left Arrow
move_right: D, Right Arrow
jump: Space, W, Up Arrow
run: Shift
attack: Left Mouse Button
pause: Escape
```

### 3. 폴더 구조

```
res://
├── scenes/
│   ├── player/
│   ├── enemies/
│   ├── items/
│   ├── levels/
│   └── ui/
├── scripts/
│   ├── player/
│   ├── enemies/
│   ├── managers/
│   └── autoload/
├── assets/
│   ├── sprites/
│   │   ├── player/
│   │   ├── enemies/
│   │   ├── items/
│   │   └── tiles/
│   ├── sounds/
│   └── music/
└── project.godot
```

## 플레이어 제작

### 1. 플레이어 씬 구조

**scenes/player/player.tscn**

```
Player (CharacterBody2D)
├── AnimatedSprite2D
├── CollisionShape2D
├── Camera2D
├── GroundCheck (RayCast2D)
├── WallCheck (RayCast2D)
└── HurtBox (Area2D)
    └── CollisionShape2D
```

### 2. 플레이어 스크립트

**scripts/player/player.gd**

```gdscript
extends CharacterBody2D

# 이동 상수
const SPEED = 200.0
const RUN_SPEED = 300.0
const JUMP_VELOCITY = -400.0
const WALL_JUMP_VELOCITY = Vector2(300, -400)

# 코요테 타임 & 점프 버퍼
const COYOTE_TIME = 0.1
const JUMP_BUFFER_TIME = 0.1

# 물리
var gravity = ProjectSettings.get_setting("physics/2d/default_gravity")

# 타이머
var coyote_timer = 0.0
var jump_buffer_timer = 0.0

# 상태
var is_running = false
var can_double_jump = true
var facing_direction = 1

# 체력
var max_health = 3
var current_health = 3

# 시그널
signal health_changed(current, maximum)
signal died
signal coin_collected(amount)

# 노드 참조
@onready var animated_sprite = $AnimatedSprite2D
@onready var ground_check = $GroundCheck
@onready var wall_check = $WallCheck

func _ready():
    health_changed.emit(current_health, max_health)

func _physics_process(delta):
    apply_gravity(delta)
    handle_jump(delta)
    handle_movement()
    update_animation()
    move_and_slide()

func apply_gravity(delta):
    if not is_on_floor():
        velocity.y += gravity * delta
        coyote_timer -= delta
    else:
        coyote_timer = COYOTE_TIME
        can_double_jump = true

func handle_jump(delta):
    # 점프 버퍼
    if Input.is_action_just_pressed("jump"):
        jump_buffer_timer = JUMP_BUFFER_TIME
    else:
        jump_buffer_timer -= delta

    # 점프 실행
    if jump_buffer_timer > 0:
        # 일반 점프
        if coyote_timer > 0:
            jump()
            jump_buffer_timer = 0
            coyote_timer = 0
        # 더블 점프
        elif can_double_jump:
            jump()
            can_double_jump = false
            jump_buffer_timer = 0
        # 벽 점프
        elif is_on_wall():
            wall_jump()
            jump_buffer_timer = 0

    # 가변 점프 높이
    if Input.is_action_just_released("jump") and velocity.y < 0:
        velocity.y *= 0.5

func jump():
    velocity.y = JUMP_VELOCITY
    AudioManager.play_sfx("jump")

func wall_jump():
    var wall_normal = get_wall_normal()
    velocity.x = wall_normal.x * WALL_JUMP_VELOCITY.x
    velocity.y = WALL_JUMP_VELOCITY.y
    facing_direction = -facing_direction
    AudioManager.play_sfx("jump")

func handle_movement():
    var direction = Input.get_axis("move_left", "move_right")
    is_running = Input.is_action_pressed("run")

    var current_speed = RUN_SPEED if is_running else SPEED

    if direction != 0:
        velocity.x = direction * current_speed
        facing_direction = sign(direction)
    else:
        velocity.x = move_toward(velocity.x, 0, SPEED)

func update_animation():
    # 방향 전환
    animated_sprite.flip_h = facing_direction < 0

    # 애니메이션 선택
    if not is_on_floor():
        if velocity.y < 0:
            animated_sprite.play("jump")
        else:
            animated_sprite.play("fall")
    elif velocity.x != 0:
        if is_running:
            animated_sprite.play("run")
        else:
            animated_sprite.play("walk")
    else:
        animated_sprite.play("idle")

func take_damage(amount: int):
    current_health -= amount
    health_changed.emit(current_health, max_health)

    # 피격 효과
    animated_sprite.modulate = Color.RED
    await get_tree().create_timer(0.1).timeout
    animated_sprite.modulate = Color.WHITE

    if current_health <= 0:
        die()
    else:
        AudioManager.play_sfx("hurt")

func die():
    died.emit()
    # 사망 애니메이션
    animated_sprite.play("death")
    set_physics_process(false)

    await animated_sprite.animation_finished
    # 리스폰 또는 게임 오버
    GameManager.player_died()

func heal(amount: int):
    current_health = min(max_health, current_health + amount)
    health_changed.emit(current_health, max_health)
    AudioManager.play_sfx("heal")

func collect_coin(value: int):
    coin_collected.emit(value)
    AudioManager.play_sfx("coin")
```

### 3. 애니메이션 설정

**AnimatedSprite2D 설정:**

1. SpriteFrames 생성
2. 애니메이션 추가:
   - **idle** (1-2 프레임, 루프)
   - **walk** (6-8 프레임, 루프)
   - **run** (6-8 프레임, 루프, 빠름)
   - **jump** (1-2 프레임)
   - **fall** (1-2 프레임)
   - **death** (4-6 프레임, 1회)

## 레벨 디자인

### 1. 타일맵 설정

**TileMap 노드 생성**

```
Level (Node2D)
├── TileMap
├── Player
├── Enemies
├── Items
└── Camera2D
```

#### TileSet 생성

1. **TileMap > TileSet > New TileSet**
2. **TileSet 편집:**
   - 타일 이미지 임포트
   - Physics Layer 추가
   - 충돌 형태 그리기
   - Terrain 설정 (선택)

#### 타일 레이어

```
Layers:
1. Background (Z-index: -2)
2. Ground (Z-index: 0, Collision On)
3. Walls (Z-index: 0, Collision On)
4. Platforms (Z-index: 1, One-Way Collision)
5. Decorations (Z-index: 2, No Collision)
```

### 2. 일방통행 플랫폼

**TileMap 설정:**
```
Physics Layer > One Way Collision: On
One Way Collision Margin: 8
```

**플레이어 스크립트 추가:**
```gdscript
func _physics_process(delta):
    # ...

    # 아래로 내려가기
    if Input.is_action_pressed("ui_down") and is_on_floor():
        position.y += 1  # 플랫폼 통과

    move_and_slide()
```

### 3. 이동 플랫폼

**scenes/levels/moving_platform.tscn**

```
MovingPlatform (AnimatableBody2D)
├── Sprite2D
├── CollisionShape2D
└── Path2D
    └── PathFollow2D
```

**moving_platform.gd:**
```gdscript
extends AnimatableBody2D

@export var speed = 100.0
@export var loop = true

@onready var path_follow = $Path2D/PathFollow2D

func _physics_process(delta):
    path_follow.progress += speed * delta

    if loop and path_follow.progress_ratio >= 1.0:
        path_follow.progress_ratio = 0.0

    # 플랫폼 위치 업데이트
    global_position = path_follow.global_position
```

### 4. 위험 요소 (가시, 용암 등)

**scenes/levels/hazard.tscn**

```
Hazard (Area2D)
├── Sprite2D
└── CollisionShape2D
```

**hazard.gd:**
```gdscript
extends Area2D

@export var damage = 1

func _ready():
    body_entered.connect(_on_body_entered)

func _on_body_entered(body):
    if body.is_in_group("player"):
        body.take_damage(damage)
```

## 적 AI

### 1. 기본 적 (순찰형)

**scenes/enemies/slime.tscn**

```
Slime (CharacterBody2D)
├── AnimatedSprite2D
├── CollisionShape2D
├── FloorCheck (RayCast2D)
├── WallCheck (RayCast2D)
└── HitBox (Area2D)
    └── CollisionShape2D
```

**slime.gd:**
```gdscript
extends CharacterBody2D

const SPEED = 50.0
const GRAVITY = 980.0

var direction = 1
var health = 2

@onready var animated_sprite = $AnimatedSprite2D
@onready var floor_check = $FloorCheck
@onready var wall_check = $WallCheck

func _ready():
    add_to_group("enemies")

func _physics_process(delta):
    # 중력
    if not is_on_floor():
        velocity.y += GRAVITY * delta

    # 벽 또는 절벽 감지
    if is_on_wall() or not floor_check.is_colliding():
        direction *= -1
        animated_sprite.flip_h = direction < 0

    # 이동
    velocity.x = direction * SPEED

    move_and_slide()

func take_damage(amount: int):
    health -= amount

    # 피격 효과
    animated_sprite.modulate = Color.RED
    await get_tree().create_timer(0.1).timeout
    animated_sprite.modulate = Color.WHITE

    if health <= 0:
        die()

func die():
    # 사망 애니메이션
    set_physics_process(false)
    animated_sprite.play("death")

    # 아이템 드롭 (선택)
    spawn_coin()

    await animated_sprite.animation_finished
    queue_free()

func spawn_coin():
    var coin_scene = preload("res://scenes/items/coin.tscn")
    var coin = coin_scene.instantiate()
    coin.global_position = global_position
    get_parent().add_child(coin)

func _on_hit_box_body_entered(body):
    if body.is_in_group("player"):
        body.take_damage(1)
```

### 2. 추격형 적

**flying_enemy.gd:**
```gdscript
extends CharacterBody2D

const SPEED = 80.0
const CHASE_RANGE = 300.0
const ATTACK_RANGE = 50.0

enum State { IDLE, PATROL, CHASE, ATTACK }
var current_state = State.PATROL

var player: CharacterBody2D = null
var patrol_points = []
var current_patrol_index = 0

func _ready():
    add_to_group("enemies")
    # 순찰 지점 설정
    setup_patrol_points()

func _physics_process(delta):
    match current_state:
        State.PATROL:
            patrol()
        State.CHASE:
            chase_player()
        State.ATTACK:
            attack_player()

    check_player_distance()
    move_and_slide()

func check_player_distance():
    if player == null:
        player = get_tree().get_first_node_in_group("player")
        return

    var distance = global_position.distance_to(player.global_position)

    if distance <= ATTACK_RANGE:
        current_state = State.ATTACK
    elif distance <= CHASE_RANGE:
        current_state = State.CHASE
    else:
        current_state = State.PATROL

func patrol():
    if patrol_points.size() == 0:
        return

    var target = patrol_points[current_patrol_index]
    var direction = global_position.direction_to(target)

    velocity = direction * SPEED * 0.5

    if global_position.distance_to(target) < 10:
        current_patrol_index = (current_patrol_index + 1) % patrol_points.size()

func chase_player():
    var direction = global_position.direction_to(player.global_position)
    velocity = direction * SPEED

func attack_player():
    # 공격 로직
    velocity = Vector2.ZERO
    # 주기적으로 공격
```

## 아이템 및 수집품

### 1. 코인

**scenes/items/coin.tscn**

```
Coin (Area2D)
├── AnimatedSprite2D
└── CollisionShape2D
```

**coin.gd:**
```gdscript
extends Area2D

@export var value = 1

signal collected(coin_value)

func _ready():
    body_entered.connect(_on_body_entered)

    # 애니메이션
    $AnimatedSprite2D.play("spin")

    # 약간의 떠오르는 애니메이션
    var tween = create_tween()
    tween.set_loops()
    tween.tween_property(self, "position:y", position.y - 5, 0.5)
    tween.tween_property(self, "position:y", position.y + 5, 0.5)

func _on_body_entered(body):
    if body.is_in_group("player"):
        collect(body)

func collect(player):
    collected.emit(value)
    player.collect_coin(value)

    # 수집 효과
    var tween = create_tween()
    tween.set_parallel(true)
    tween.tween_property(self, "scale", Vector2.ZERO, 0.3)
    tween.tween_property(self, "modulate:a", 0.0, 0.3)

    await tween.finished
    queue_free()
```

### 2. 파워업

**power_up.gd:**
```gdscript
extends Area2D

enum PowerUpType { HEALTH, SPEED, JUMP, INVINCIBILITY }

@export var power_type: PowerUpType = PowerUpType.HEALTH
@export var duration = 5.0

func _ready():
    body_entered.connect(_on_body_entered)

func _on_body_entered(body):
    if body.is_in_group("player"):
        apply_power_up(body)
        queue_free()

func apply_power_up(player):
    match power_type:
        PowerUpType.HEALTH:
            player.heal(1)

        PowerUpType.SPEED:
            player.SPEED *= 1.5
            await get_tree().create_timer(duration).timeout
            player.SPEED /= 1.5

        PowerUpType.JUMP:
            player.JUMP_VELOCITY *= 1.5
            await get_tree().create_timer(duration).timeout
            player.JUMP_VELOCITY /= 1.5

        PowerUpType.INVINCIBILITY:
            player.set_collision_mask_value(2, false)  # 적 충돌 무시
            await get_tree().create_timer(duration).timeout
            player.set_collision_mask_value(2, true)
```

## UI 시스템

### 1. HUD (게임 중 UI)

**scenes/ui/hud.tscn**

```
HUD (CanvasLayer)
├── MarginContainer
│   └── VBoxContainer
│       ├── HBoxContainer (체력)
│       │   ├── Label (HP:)
│       │   └── HBoxContainer (하트들)
│       ├── HBoxContainer (점수)
│       │   ├── Label (Score:)
│       │   └── Label (점수 값)
│       └── HBoxContainer (코인)
│           ├── TextureRect (코인 아이콘)
│           └── Label (코인 수)
```

**hud.gd:**
```gdscript
extends CanvasLayer

@onready var health_container = $MarginContainer/VBoxContainer/Health/Hearts
@onready var score_label = $MarginContainer/VBoxContainer/Score/ScoreValue
@onready var coin_label = $MarginContainer/VBoxContainer/Coins/CoinCount

var heart_full = preload("res://assets/sprites/ui/heart_full.png")
var heart_empty = preload("res://assets/sprites/ui/heart_empty.png")

func _ready():
    # 플레이어 시그널 연결
    var player = get_tree().get_first_node_in_group("player")
    if player:
        player.health_changed.connect(_on_health_changed)
        player.coin_collected.connect(_on_coin_collected)

    # GameManager 시그널 연결
    GameManager.score_changed.connect(_on_score_changed)

    update_display()

func _on_health_changed(current, maximum):
    # 하트 업데이트
    for i in range(maximum):
        var heart = health_container.get_child(i) as TextureRect
        if i < current:
            heart.texture = heart_full
        else:
            heart.texture = heart_empty

func _on_coin_collected(value):
    GameManager.add_coins(value)
    coin_label.text = str(GameManager.coins)

func _on_score_changed(new_score):
    score_label.text = str(new_score)

func update_display():
    score_label.text = str(GameManager.score)
    coin_label.text = str(GameManager.coins)
```

### 2. 메인 메뉴

**scenes/ui/main_menu.tscn**

```
MainMenu (Control)
├── ColorRect (배경)
├── VBoxContainer (중앙)
│   ├── Label (타이틀)
│   ├── VBoxContainer (버튼들)
│   │   ├── Button (새 게임)
│   │   ├── Button (이어하기)
│   │   ├── Button (설정)
│   │   └── Button (종료)
```

**main_menu.gd:**
```gdscript
extends Control

@onready var new_game_btn = $VBoxContainer/Buttons/NewGame
@onready var continue_btn = $VBoxContainer/Buttons/Continue
@onready var settings_btn = $VBoxContainer/Buttons/Settings
@onready var quit_btn = $VBoxContainer/Buttons/Quit

func _ready():
    new_game_btn.pressed.connect(_on_new_game)
    continue_btn.pressed.connect(_on_continue)
    settings_btn.pressed.connect(_on_settings)
    quit_btn.pressed.connect(_on_quit)

    # 세이브 파일 확인
    continue_btn.disabled = not SaveManager.has_save()

func _on_new_game():
    GameManager.start_new_game()
    get_tree().change_scene_to_file("res://scenes/levels/level_1.tscn")

func _on_continue():
    SaveManager.load_game()
    var level_path = "res://scenes/levels/level_%d.tscn" % GameManager.current_level
    get_tree().change_scene_to_file(level_path)

func _on_settings():
    # 설정 씬으로
    get_tree().change_scene_to_file("res://scenes/ui/settings.tscn")

func _on_quit():
    get_tree().quit()
```

### 3. 일시정지 메뉴

**pause_menu.gd:**
```gdscript
extends Control

func _ready():
    hide()
    process_mode = Node.PROCESS_MODE_ALWAYS

func _input(event):
    if event.is_action_pressed("pause"):
        toggle_pause()

func toggle_pause():
    visible = not visible
    get_tree().paused = visible

func _on_resume_pressed():
    toggle_pause()

func _on_main_menu_pressed():
    get_tree().paused = false
    get_tree().change_scene_to_file("res://scenes/ui/main_menu.tscn")

func _on_quit_pressed():
    get_tree().quit()
```

## 게임 매니저

### GameManager (AutoLoad)

**scripts/autoload/game_manager.gd**

```gdscript
extends Node

# 게임 상태
var score = 0
var coins = 0
var current_level = 1
var lives = 3

# 시그널
signal score_changed(new_score)
signal coins_changed(new_coins)
signal level_completed(level_num)
signal game_over

func start_new_game():
    score = 0
    coins = 0
    current_level = 1
    lives = 3

func add_score(amount: int):
    score += amount
    score_changed.emit(score)

func add_coins(amount: int):
    coins += amount
    coins_changed.emit(coins)

    # 100 코인마다 생명 추가
    if coins % 100 == 0:
        lives += 1

func complete_level():
    level_completed.emit(current_level)
    current_level += 1

    # 레벨 보너스
    add_score(1000)

    # 다음 레벨로
    load_next_level()

func load_next_level():
    var next_level_path = "res://scenes/levels/level_%d.tscn" % current_level

    if ResourceLoader.exists(next_level_path):
        get_tree().change_scene_to_file(next_level_path)
    else:
        # 게임 클리어
        game_completed()

func game_completed():
    # 엔딩 씬으로
    get_tree().change_scene_to_file("res://scenes/ui/ending.tscn")

func player_died():
    lives -= 1

    if lives > 0:
        # 리스폰
        get_tree().reload_current_scene()
    else:
        # 게임 오버
        game_over.emit()
        await get_tree().create_timer(2.0).timeout
        get_tree().change_scene_to_file("res://scenes/ui/game_over.tscn")
```

### SaveManager (AutoLoad)

**scripts/autoload/save_manager.gd**

```gdscript
extends Node

const SAVE_PATH = "user://savegame.save"

func save_game():
    var save_file = FileAccess.open(SAVE_PATH, FileAccess.WRITE)
    if save_file == null:
        print("Failed to open save file")
        return

    var save_data = {
        "score": GameManager.score,
        "coins": GameManager.coins,
        "level": GameManager.current_level,
        "lives": GameManager.lives
    }

    var json_string = JSON.stringify(save_data)
    save_file.store_line(json_string)
    save_file.close()

func load_game():
    if not has_save():
        return

    var save_file = FileAccess.open(SAVE_PATH, FileAccess.READ)
    if save_file == null:
        return

    var json_string = save_file.get_line()
    save_file.close()

    var json = JSON.new()
    var parse_result = json.parse(json_string)

    if parse_result == OK:
        var save_data = json.data
        GameManager.score = save_data.get("score", 0)
        GameManager.coins = save_data.get("coins", 0)
        GameManager.current_level = save_data.get("level", 1)
        GameManager.lives = save_data.get("lives", 3)

func has_save() -> bool:
    return FileAccess.file_exists(SAVE_PATH)

func delete_save():
    if has_save():
        DirAccess.remove_absolute(SAVE_PATH)
```

### AudioManager (AutoLoad)

**scripts/autoload/audio_manager.gd**

```gdscript
extends Node

var sfx_players = {}
var music_player: AudioStreamPlayer

func _ready():
    # Music player
    music_player = AudioStreamPlayer.new()
    add_child(music_player)
    music_player.bus = "Music"

    # SFX 프리로드
    preload_sfx()

func preload_sfx():
    var sfx_list = {
        "jump": "res://assets/sounds/jump.wav",
        "coin": "res://assets/sounds/coin.wav",
        "hurt": "res://assets/sounds/hurt.wav",
        "enemy_death": "res://assets/sounds/enemy_death.wav",
        "power_up": "res://assets/sounds/power_up.wav"
    }

    for sfx_name in sfx_list:
        var player = AudioStreamPlayer.new()
        add_child(player)
        player.bus = "SFX"
        player.stream = load(sfx_list[sfx_name])
        sfx_players[sfx_name] = player

func play_sfx(sfx_name: String):
    if sfx_players.has(sfx_name):
        sfx_players[sfx_name].play()

func play_music(music_path: String, loop = true):
    music_player.stream = load(music_path)
    if loop and music_player.stream:
        music_player.stream.loop = true
    music_player.play()

func stop_music():
    music_player.stop()
```

## 최종 완성

### 체크리스트

```
✅ 플레이어 움직임 완성
✅ 적 AI 구현
✅ 아이템 시스템
✅ UI (HUD, 메뉴)
✅ 레벨 디자인 (최소 3개)
✅ 사운드 및 음악
✅ 세이브/로드
✅ 게임 매니저
```

### 빌드 및 배포

**Project > Export**

1. Export Template 다운로드
2. Export Preset 추가 (Windows, Linux, macOS, Web)
3. 설정 조정
4. Export Project

### 최적화 팁

1. **Sprite 아틀라스 사용**
2. **오브젝트 풀링** (적, 총알 등)
3. **VisibleOnScreenNotifier2D** 사용
4. **불필요한 _process 비활성화**

축하합니다! 완전한 2D 플랫포머 게임을 완성했습니다!
