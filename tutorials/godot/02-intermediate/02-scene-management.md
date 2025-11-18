# 씬 관리 및 전환

## 목차
1. [씬 전환 기초](#씬-전환-기초)
2. [SceneTree 이해하기](#scenetree-이해하기)
3. [씬 로딩 전략](#씬-로딩-전략)
4. [전환 효과](#전환-효과)
5. [씬 데이터 전달](#씬-데이터-전달)

## 씬 전환 기초

### change_scene_to_file()
```gdscript
# 가장 간단한 씬 전환
func goto_level_2():
    get_tree().change_scene_to_file("res://scenes/level2.tscn")
```

### change_scene_to_packed()
```gdscript
# 미리 로드된 씬으로 전환
var next_scene = preload("res://scenes/level2.tscn")

func change_to_next_level():
    get_tree().change_scene_to_packed(next_scene)
```

### 현재 씬 가져오기
```gdscript
func _ready():
    var current_scene = get_tree().current_scene
    print("Current scene: ", current_scene.name)
```

## SceneTree 이해하기

### SceneTree 구조
```
Root (Viewport)
└── Current Scene
    ├── Player
    ├── Enemies
    └── UI
```

### SceneTree 접근
```gdscript
# SceneTree 객체
var tree = get_tree()

# 루트 노드
var root = tree.root

# 현재 씬
var scene = tree.current_scene

# 모든 노드
var all_nodes = tree.root.get_children()
```

### 그룹으로 노드 관리
```gdscript
# 그룹에 노드 추가
func _ready():
    add_to_group("enemies")

# 그룹의 모든 노드 가져오기
func damage_all_enemies():
    var enemies = get_tree().get_nodes_in_group("enemies")
    for enemy in enemies:
        enemy.take_damage(10)

# 그룹의 모든 노드에 함수 호출
func freeze_enemies():
    get_tree().call_group("enemies", "freeze")
```

## 씬 로딩 전략

### 1. 직접 교체 (Immediate)
```gdscript
# 간단하지만 로딩 시간이 길 수 있음
func change_scene():
    get_tree().change_scene_to_file("res://scenes/large_level.tscn")
```

### 2. 지연 로딩 (Deferred)
```gdscript
# 현재 프레임이 끝난 후 전환
func change_scene_deferred():
    get_tree().call_deferred("change_scene_to_file", "res://scenes/level.tscn")
```

### 3. 수동 씬 교체
```gdscript
func manual_scene_change(scene_path):
    # 현재 씬 제거
    var current = get_tree().current_scene
    current.queue_free()

    # 새 씬 로드
    var next_scene = load(scene_path)
    var instance = next_scene.instantiate()

    # 씬 트리에 추가
    get_tree().root.add_child(instance)
    get_tree().current_scene = instance
```

### 4. 비동기 로딩
```gdscript
# 큰 씬을 백그라운드에서 로드
var loader: ResourceLoader
var scene_path = "res://scenes/huge_level.tscn"

func start_loading():
    loader = ResourceLoader.load_threaded_request(scene_path)
    set_process(true)

func _process(delta):
    var progress = []
    var status = ResourceLoader.load_threaded_get_status(scene_path, progress)

    match status:
        ResourceLoader.THREAD_LOAD_IN_PROGRESS:
            $LoadingBar.value = progress[0] * 100
        ResourceLoader.THREAD_LOAD_LOADED:
            var scene = ResourceLoader.load_threaded_get(scene_path)
            get_tree().change_scene_to_packed(scene)
            set_process(false)
        ResourceLoader.THREAD_LOAD_FAILED:
            print("Failed to load scene")
            set_process(false)
```

## 전환 효과

### 1. 페이드 전환

#### TransitionManager.gd (AutoLoad)
```gdscript
extends CanvasLayer

signal transition_finished

@onready var animation_player = $AnimationPlayer
@onready var color_rect = $ColorRect

func fade_to_scene(scene_path: String):
    # 페이드 아웃
    animation_player.play("fade_out")
    await animation_player.animation_finished

    # 씬 전환
    get_tree().change_scene_to_file(scene_path)

    # 페이드 인
    animation_player.play("fade_in")
    await animation_player.animation_finished

    transition_finished.emit()
```

#### TransitionManager.tscn 구조
```
CanvasLayer
├── ColorRect (검은색, 전체 화면)
└── AnimationPlayer
    ├── fade_out (alpha: 0 → 1)
    └── fade_in (alpha: 1 → 0)
```

#### 사용 예제
```gdscript
func go_to_next_level():
    TransitionManager.fade_to_scene("res://scenes/level2.tscn")
    await TransitionManager.transition_finished
    print("Transition complete!")
```

### 2. 슬라이드 전환
```gdscript
# TransitionManager.gd
func slide_to_scene(scene_path: String, direction: Vector2):
    var viewport_size = get_viewport().size

    # 현재 씬 캡처
    var current_capture = get_viewport().get_texture().get_image()

    # 씬 전환
    get_tree().change_scene_to_file(scene_path)
    await get_tree().process_frame

    # 새 씬 캡처
    var new_capture = get_viewport().get_texture().get_image()

    # 슬라이드 애니메이션 재생
    play_slide_animation(current_capture, new_capture, direction)
```

### 3. 커스텀 로딩 화면
```gdscript
# LoadingScreen.gd
extends Control

@onready var progress_bar = $ProgressBar
@onready var loading_label = $Label

var scene_to_load: String

func load_scene(scene_path: String):
    scene_to_load = scene_path
    visible = true

    ResourceLoader.load_threaded_request(scene_path)
    set_process(true)

func _process(delta):
    var progress = []
    var status = ResourceLoader.load_threaded_get_status(scene_to_load, progress)

    progress_bar.value = progress[0] * 100
    loading_label.text = "Loading... %.0f%%" % (progress[0] * 100)

    if status == ResourceLoader.THREAD_LOAD_LOADED:
        var scene = ResourceLoader.load_threaded_get(scene_to_load)
        get_tree().change_scene_to_packed(scene)
        visible = false
        set_process(false)
```

## 씬 데이터 전달

### 1. AutoLoad 싱글톤 사용
```gdscript
# GlobalData.gd (AutoLoad)
extends Node

var player_name = ""
var current_level = 1
var score = 0
var player_position = Vector2.ZERO

func save_player_state(position: Vector2):
    player_position = position

func load_player_state() -> Vector2:
    return player_position
```

```gdscript
# Level1.gd
func change_to_level_2():
    GlobalData.save_player_state(player.position)
    GlobalData.current_level = 2
    get_tree().change_scene_to_file("res://scenes/level2.tscn")

# Level2.gd
func _ready():
    player.position = GlobalData.load_player_state()
    print("Current level: ", GlobalData.current_level)
```

### 2. 씬 파라미터 전달
```gdscript
# SceneManager.gd (AutoLoad)
extends Node

var scene_params = {}

func change_scene_with_params(scene_path: String, params: Dictionary):
    scene_params = params
    get_tree().change_scene_to_file(scene_path)

func get_param(key: String, default = null):
    return scene_params.get(key, default)

func clear_params():
    scene_params.clear()
```

```gdscript
# From Level1
func go_to_boss():
    SceneManager.change_scene_with_params(
        "res://scenes/boss_level.tscn",
        {
            "boss_type": "dragon",
            "difficulty": "hard",
            "player_health": player.health
        }
    )

# In BossLevel
func _ready():
    var boss_type = SceneManager.get_param("boss_type", "default")
    var difficulty = SceneManager.get_param("difficulty", "normal")
    var health = SceneManager.get_param("player_health", 100)

    spawn_boss(boss_type, difficulty)
    player.health = health

    SceneManager.clear_params()
```

### 3. 시그널을 통한 데이터 전달
```gdscript
# GameEvents.gd (AutoLoad)
extends Node

signal level_completed(level_num: int, score: int, time: float)
signal player_data_ready(data: Dictionary)

# Level1
func complete_level():
    GameEvents.level_completed.emit(1, score, time_elapsed)
    get_tree().change_scene_to_file("res://scenes/level_complete.tscn")

# LevelCompleteScreen
func _ready():
    GameEvents.level_completed.connect(_on_level_completed)

func _on_level_completed(level: int, score: int, time: float):
    $LevelLabel.text = "Level %d Complete!" % level
    $ScoreLabel.text = "Score: %d" % score
    $TimeLabel.text = "Time: %.2f" % time
```

## 실전 씬 매니저

### SceneManager.gd (완전한 구현)
```gdscript
extends Node

signal scene_loading_started(scene_name: String)
signal scene_loading_progress(progress: float)
signal scene_loaded(scene_name: String)
signal scene_transition_finished

var current_scene_path: String = ""
var previous_scene_path: String = ""
var scene_stack: Array[String] = []
var scene_params = {}

func change_scene(scene_path: String, params = {}, use_transition = true):
    scene_params = params
    previous_scene_path = current_scene_path
    current_scene_path = scene_path

    scene_loading_started.emit(scene_path.get_file().get_basename())

    if use_transition:
        await TransitionManager.fade_to_scene(scene_path)
    else:
        get_tree().change_scene_to_file(scene_path)

    scene_loaded.emit(scene_path.get_file().get_basename())
    scene_transition_finished.emit()

func push_scene(scene_path: String, params = {}):
    """현재 씬을 스택에 저장하고 새 씬으로 전환"""
    scene_stack.append(current_scene_path)
    change_scene(scene_path, params)

func pop_scene(params = {}):
    """스택에서 이전 씬으로 돌아가기"""
    if scene_stack.size() > 0:
        var prev_scene = scene_stack.pop_back()
        change_scene(prev_scene, params)

func reload_current_scene():
    """현재 씬 다시 로드"""
    change_scene(current_scene_path)

func get_param(key: String, default = null):
    return scene_params.get(key, default)

func clear_params():
    scene_params.clear()

func get_current_scene_name() -> String:
    return current_scene_path.get_file().get_basename()
```

### 사용 예제
```gdscript
# 메인 메뉴 → 게임
func start_game():
    SceneManager.change_scene("res://scenes/level1.tscn", {
        "difficulty": "normal"
    })

# 레벨 → 보스
func enter_boss_room():
    SceneManager.push_scene("res://scenes/boss.tscn", {
        "player_health": player.health,
        "player_items": player.inventory
    })

# 보스 패배 → 이전 레벨로
func boss_defeated():
    await get_tree().create_timer(2.0).timeout
    SceneManager.pop_scene({
        "boss_defeated": true
    })

# 게임 오버 → 재시작
func game_over():
    SceneManager.reload_current_scene()
```

## 고급 패턴

### 씬 풀링
```gdscript
# ScenePool.gd
extends Node

var pool: Dictionary = {}

func get_scene(scene_path: String) -> PackedScene:
    if not pool.has(scene_path):
        pool[scene_path] = load(scene_path)
    return pool[scene_path]

func preload_scenes(scene_paths: Array):
    for path in scene_paths:
        get_scene(path)

func clear_pool():
    pool.clear()
```

### 멀티 씬 레이어
```gdscript
# LayeredSceneManager.gd
var base_scene: Node = null
var overlay_scenes: Array[Node] = []

func set_base_scene(scene_path: String):
    if base_scene:
        base_scene.queue_free()

    var scene = load(scene_path).instantiate()
    get_tree().root.add_child(scene)
    base_scene = scene

func add_overlay(scene_path: String):
    var scene = load(scene_path).instantiate()
    get_tree().root.add_child(scene)
    overlay_scenes.append(scene)

func remove_overlay(scene: Node):
    if scene in overlay_scenes:
        overlay_scenes.erase(scene)
        scene.queue_free()

func remove_all_overlays():
    for scene in overlay_scenes:
        scene.queue_free()
    overlay_scenes.clear()
```

## 다음 단계

- 세이브/로드 시스템 구현
- 리소스 관리 및 최적화
- 멀티씬 레벨 디자인

## 요약

- ✅ 다양한 씬 전환 방법
- ✅ SceneTree 이해
- ✅ 로딩 전략 및 최적화
- ✅ 전환 효과 구현
- ✅ 씬 간 데이터 전달
