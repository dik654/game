# Godot 애니메이션 시스템 완벽 가이드

## 목차
1. [애니메이션 시스템 개요](#애니메이션-시스템-개요)
2. [AnimationPlayer 완전 정복](#animationplayer-완전-정복)
3. [AnimationTree와 상태 머신](#animationtree와-상태-머신)
4. [2D 스프라이트 애니메이션](#2d-스프라이트-애니메이션)
5. [3D 스켈레탈 애니메이션](#3d-스켈레탈-애니메이션)
6. [트윈 애니메이션](#트윈-애니메이션)
7. [실전 예제](#실전-예제)

## 애니메이션 시스템 개요

### Godot의 애니메이션 도구들

```
1. AnimationPlayer
   - 키프레임 기반 애니메이션
   - 프로퍼티 애니메이션
   - 메서드 호출

2. AnimatedSprite2D/3D
   - 스프라이트 시트 애니메이션
   - 프레임 기반

3. AnimationTree
   - 상태 머신
   - 블렌딩
   - IK

4. Tween
   - 코드 기반 보간
   - 간단한 애니메이션
```

### 애니메이션 워크플로우

```
애니메이션 제작
  ↓
AnimationPlayer로 재생
  ↓
AnimationTree로 제어 (옵션)
  ↓
게임에 통합
```

## AnimationPlayer 완전 정복

### AnimationPlayer 추가

```
단계별:
1. 씬에 노드 추가 (예: Sprite2D)
2. 자식 노드로 AnimationPlayer 추가
   - 노드 우클릭 > Add Child Node
   - "AnimationPlayer" 검색 > Create

3. AnimationPlayer 선택
4. 하단에 Animation 패널 표시
```

### 첫 애니메이션 만들기

#### 1. 새 애니메이션 생성

```
Animation 패널:
1. "Animation" 드롭다운 클릭
2. "New Animation" 선택
3. 이름 입력: "move"
4. OK
```

#### 2. 길이 설정

```
Animation 패널 상단:
- Length (s): 2.0 (2초 애니메이션)
- Step: 0.1 (키프레임 간격)
- Loop: On/Off (반복 여부)
```

#### 3. 트랙 추가

```
1. "Add Track" 버튼 클릭
2. 트랙 타입 선택:
   - Property Track: 프로퍼티 애니메이션
   - 3D Position Track: 3D 위치
   - Call Method Track: 함수 호출
   - Bezier Track: 베지어 곡선
   - Audio Track: 사운드
   - Animation Track: 다른 애니메이션
```

#### 4. 프로퍼티 트랙 추가

```
예시: Sprite2D 이동

1. "Add Track" > Property Track
2. 노드 선택: Sprite2D
3. 프로퍼티 선택: position
4. OK

결과:
  Sprite2D:position 트랙 생성
```

#### 5. 키프레임 추가

```
방법 1: 타임라인에서 직접

1. 타임라인 헤드를 0초로 이동
2. Sprite2D의 position을 (0, 0)으로 설정
3. 트랙 옆 키 아이콘 클릭
   (또는 트랙 우클릭 > Insert Key)

4. 타임라인 헤드를 1초로 이동
5. Sprite2D의 position을 (100, 0)으로 설정
6. 키 아이콘 클릭

방법 2: Inspector에서

1. 타임라인 위치 설정
2. Inspector에서 프로퍼티 변경
3. 프로퍼티 옆 키 아이콘 클릭
   (자동으로 트랙에 키프레임 추가)
```

#### 6. 애니메이션 재생

```
Animation 패널 버튼:
- ▶ Play: 재생
- ⏸ Pause: 일시정지
- ⏹ Stop: 정지
- ↻ Loop: 반복 활성화

단축키:
- Shift + D: Play
```

### 트랙 타입 상세

#### 1. Property Track

모든 프로퍼티 애니메이션

```
예시:
- position: 위치
- rotation: 회전
- scale: 크기
- modulate: 색상
- visible: 가시성
- 커스텀 스크립트 변수
```

**예제: 회전 + 크기 변경**

```
1. Add Track > Property Track > Sprite2D:rotation
   - 0초: 0 (도)
   - 1초: 360

2. Add Track > Property Track > Sprite2D:scale
   - 0초: Vector2(1, 1)
   - 1초: Vector2(2, 2)
   - 2초: Vector2(1, 1)
```

#### 2. Call Method Track

함수 호출

```
1. Add Track > Call Method Track
2. 노드 선택 (함수가 있는 노드)
3. 타임라인에서 위치 클릭
4. 우클릭 > Insert Key
5. 함수 선택 및 파라미터 입력
```

**예제: 점프 시 사운드 재생**

```gdscript
# Player.gd
extends CharacterBody2D

func play_jump_sound():
    $JumpSound.play()

# AnimationPlayer:
# Call Method Track: Player
# 0.5초: play_jump_sound()
```

#### 3. Audio Track

사운드 재생

```
1. Add Track > Audio Playback Track
2. AudioStreamPlayer 노드 선택
3. 타임라인에서 위치 클릭 > Insert Key
4. Stream 선택 (오디오 파일)
```

#### 4. Animation Playback Track

다른 애니메이션 재생

```
용도:
- 애니메이션 조합
- 하위 애니메이션 제어

예:
  "attack" 애니메이션에서
  "sword_swing" 애니메이션 재생
```

### 이징과 보간

#### 트랜지션 모드

```
키프레임 선택 > 우클릭:

1. Linear: 선형 (일정 속도)
2. Discrete: 즉시 변경
3. Cubic: 부드러운 곡선
```

#### 이징 타입

```
키프레임 우클릭 > Easing:

- In: 서서히 시작
- Out: 서서히 종료
- In-Out: 양쪽 부드럽게
- Out-In: 양쪽 급격하게

커브 조정:
- 숫자 입력 또는 그래프 조정
- < 1.0: Ease Out
- > 1.0: Ease In
```

### 애니메이션 블렌딩

#### Auto-Play

```
AnimationPlayer 선택 > Inspector:
- Autoplay on Load: 애니메이션 이름 선택

씬 로드 시 자동 재생
```

#### Blend Times

```
AnimationPlayer 선택 > Animation 패널:
1. Animation > Manage Animations
2. Blend Times 탭
3. From → To 설정
   예: "idle" → "walk": 0.2초

부드러운 전환!
```

### GDScript로 제어

#### 기본 재생

```gdscript
extends Node2D

@onready var anim_player = $AnimationPlayer

func _ready():
    # 애니메이션 재생
    anim_player.play("walk")

    # 역재생
    anim_player.play_backwards("walk")

    # 정지
    anim_player.stop()

    # 일시정지
    anim_player.pause()
```

#### 재생 속도 조절

```gdscript
# 2배속
anim_player.speed_scale = 2.0

# 절반 속도
anim_player.speed_scale = 0.5

# 역재생 (음수)
anim_player.speed_scale = -1.0
```

#### 특정 위치에서 재생

```gdscript
# 0.5초부터 재생
anim_player.play("walk")
anim_player.seek(0.5)

# 특정 프레임으로 점프
anim_player.advance(1.5)
```

#### 애니메이션 종료 감지

```gdscript
func _ready():
    anim_player.animation_finished.connect(_on_animation_finished)

func _on_animation_finished(anim_name: String):
    if anim_name == "attack":
        print("공격 완료!")
        anim_player.play("idle")
```

#### 블렌딩

```gdscript
# 0.3초에 걸쳐 전환
anim_player.play("run", 0.3)

# 커스텀 블렌드
anim_player.set_blend_time("idle", "walk", 0.2)
anim_player.play("walk")
```

#### 큐잉

```gdscript
# 현재 애니메이션 후 재생
anim_player.queue("attack")
anim_player.queue("idle")
```

## AnimationTree와 상태 머신

### AnimationTree 추가

```
1. AnimationPlayer가 있는 씬에
2. AnimationTree 노드 추가 (형제 노드)
3. Inspector:
   - Tree Root: New AnimationNodeBlendTree
   - Anim Player: AnimationPlayer 노드 경로 설정
   - Active: On
```

### BlendTree 편집

```
AnimationTree 선택 > 하단 AnimationTree 패널:

1. 노드 추가:
   - 우클릭 > Add Node
   - 타입 선택

2. 연결:
   - Output 포트를 Input 포트로 드래그

3. Output 노드:
   - 최종 출력 (Animation)
```

### 주요 노드 타입

#### 1. Animation

단일 애니메이션

```
설정:
- Animation: 애니메이션 이름 선택
```

#### 2. BlendSpace1D

1D 블렌딩 (예: 이동 속도)

```
사용 예:
  0.0: idle
  1.0: walk
  5.0: run

속도에 따라 자동 블렌딩!
```

**설정:**

```
1. BlendSpace1D 노드 추가
2. 하단 패널에서 편집:
   - Add Point 클릭
   - Position: 0.0, Animation: "idle"
   - Position: 1.0, Animation: "walk"
   - Position: 5.0, Animation: "run"

3. GDScript로 제어:
```

```gdscript
@onready var anim_tree = $AnimationTree
@onready var state_machine = anim_tree.get("parameters/playback")

func _process(delta):
    var speed = velocity.length()
    anim_tree.set("parameters/BlendSpace1D/blend_position", speed)
```

#### 3. BlendSpace2D

2D 블렌딩 (예: 이동 방향)

```
사용 예:
  (0, 1): walk_forward
  (1, 0): walk_right
  (-1, 0): walk_left
  (0, -1): walk_backward

8방향 이동 애니메이션!
```

**설정:**

```
1. BlendSpace2D 노드 추가
2. 애니메이션 배치:
   - Add Point
   - Position X: 0, Y: 1
   - Animation: "walk_forward"
   (8방향 모두 설정)

3. GDScript:
```

```gdscript
func _process(delta):
    var direction = Input.get_vector("left", "right", "up", "down")
    anim_tree.set("parameters/BlendSpace2D/blend_position", direction)
```

#### 4. StateMachine

상태 기반 애니메이션

```
사용 예:
  Idle → Walk → Run
  Any → Attack → Idle
```

**설정:**

```
1. Tree Root를 AnimationNodeStateMachine으로 변경

2. AnimationTree 패널에서:
   - 우클릭 > Add Animation
   - 애니메이션 추가: idle, walk, run, attack

3. 전환(Transition) 연결:
   - idle → walk
   - walk → run
   - attack → idle

4. 전환 조건 설정:
   - Transition 선택
   - Inspector:
     - Switch Mode: At End
     - Auto Advance: On/Off
```

**GDScript 제어:**

```gdscript
extends CharacterBody2D

@onready var anim_tree = $AnimationTree
@onready var state_machine = anim_tree.get("parameters/playback")

func _ready():
    anim_tree.active = true

func _physics_process(delta):
    var current_state = state_machine.get_current_node()

    if Input.is_action_just_pressed("attack"):
        state_machine.travel("attack")
    elif velocity.length() > 100:
        state_machine.travel("run")
    elif velocity.length() > 0:
        state_machine.travel("walk")
    else:
        state_machine.travel("idle")
```

### 조건부 전환

#### Condition 추가

```
AnimationTree에 파라미터 추가:

parameters/conditions/is_attacking
parameters/conditions/is_grounded
```

**GDScript:**

```gdscript
func attack():
    anim_tree.set("parameters/conditions/is_attacking", true)
    await anim_player.animation_finished
    anim_tree.set("parameters/conditions/is_attacking", false)
```

### IK (Inverse Kinematics)

발 접지, 손 위치 조정 등

```
1. Skeleton3D 필요 (3D)
2. AnimationTree > Add Node > SkeletonIK

설정:
- Root Bone: 시작 뼈
- Tip Bone: 끝 뼈 (손, 발)
- Target: 목표 위치 노드
```

**예제: 발 접지**

```gdscript
@onready var ik = $AnimationTree/SkeletonIK

func _physics_process(delta):
    # 지면 감지
    var raycast = $FootRaycast
    if raycast.is_colliding():
        var hit_point = raycast.get_collision_point()
        $IKTarget.global_position = hit_point
        ik.start()
    else:
        ik.stop()
```

## 2D 스프라이트 애니메이션

### AnimatedSprite2D

프레임 기반 애니메이션

#### SpriteFrames 생성

```
1. AnimatedSprite2D 노드 추가
2. Inspector > Frames > New SpriteFrames
3. SpriteFrames 클릭하여 편집
```

#### 애니메이션 추가

```
하단 SpriteFrames 패널:

1. "default" 애니메이션 이름 변경:
   - 애니메이션 우클릭 > Rename
   - "idle" 입력

2. 새 애니메이션 추가:
   - New Animation 버튼
   - 이름: "walk"

3. 프레임 추가:
   - "Add frames from sprite sheet" 버튼
   - 스프라이트 시트 선택
   - 그리드 설정 (H frames, V frames)
   - 프레임 선택
   - Add Frames
```

#### FPS 설정

```
SpriteFrames 패널:
- Speed (FPS): 10 (초당 10프레임)

각 애니메이션마다 다른 FPS 가능
```

#### 재생

```gdscript
extends CharacterBody2D

@onready var sprite = $AnimatedSprite2D

func _ready():
    sprite.play("idle")

func _physics_process(delta):
    if velocity.x != 0:
        sprite.play("walk")
        sprite.flip_h = velocity.x < 0
    else:
        sprite.play("idle")
```

#### 신호

```gdscript
func _ready():
    sprite.animation_finished.connect(_on_animation_finished)
    sprite.frame_changed.connect(_on_frame_changed)

func _on_animation_finished():
    if sprite.animation == "attack":
        sprite.play("idle")

func _on_frame_changed():
    # 특정 프레임에서 효과
    if sprite.animation == "walk" and sprite.frame == 2:
        play_footstep_sound()
```

### 스프라이트 시트 팁

#### 프레임 순서

```
일반적인 배치:
┌────┬────┬────┬────┐
│ 0  │ 1  │ 2  │ 3  │ Idle
├────┼────┼────┼────┤
│ 4  │ 5  │ 6  │ 7  │ Walk
├────┼────┼────┼────┤
│ 8  │ 9  │ 10 │ 11 │ Run
└────┴────┴────┴────┘
```

#### Import 설정

```
스프라이트 시트 선택 > Import 탭:
- Repeat: Disabled (픽셀 아트)
- Filter: Nearest (픽셀 아트)
- Mipmaps: Off

Reimport
```

## 3D 스켈레탈 애니메이션

### 애니메이션 Import

Blender 등에서 제작한 애니메이션

```
.glb / .fbx 파일에 애니메이션 포함:

1. 파일 Import
2. 씬 인스턴스화
3. AnimationPlayer 자동 생성됨
4. 애니메이션 자동 로드됨
```

### 애니메이션 라이브러리

```
AnimationPlayer > Inspector:
- Libraries: 애니메이션 라이브러리 목록

여러 파일의 애니메이션 통합 가능
```

#### 라이브러리 추가

```
1. AnimationPlayer > Animation > Manage Animations
2. Add Library
3. .res 파일 선택 또는 Import
```

### Bone Attachment

뼈에 오브젝트 부착

```
사용 예:
- 손에 무기
- 머리에 모자
- 등에 배낭

설정:
1. Skeleton3D 자식으로 BoneAttachment3D 추가
2. Inspector > Bone Name: "Hand_R" (뼈 이름)
3. BoneAttachment3D 자식으로 무기 추가
```

```gdscript
# 무기 교체
@onready var bone_attach = $Skeleton3D/BoneAttachment3D

func equip_sword():
    # 기존 무기 제거
    for child in bone_attach.get_children():
        child.queue_free()

    # 새 무기 추가
    var sword = preload("res://weapons/sword.tscn").instantiate()
    bone_attach.add_child(sword)
```

### 루트 모션

캐릭터가 애니메이션에 따라 이동

```
AnimationPlayer 선택:
- Root Motion Track: "Armature/Skeleton3D:position"

GDScript:
```

```gdscript
func _physics_process(delta):
    # 루트 모션 가져오기
    var root_motion = anim_tree.get_root_motion_position()

    # 캐릭터 이동
    velocity = root_motion / delta
    move_and_slide()

    # 루트 모션 리셋
    anim_tree.set_root_motion_position(Vector3.ZERO)
```

## 트윈 애니메이션

코드로 간단한 애니메이션

### 기본 사용법

```gdscript
extends Sprite2D

func _ready():
    # Tween 생성
    var tween = create_tween()

    # 2초에 걸쳐 position을 (200, 100)으로
    tween.tween_property(self, "position", Vector2(200, 100), 2.0)
```

### 트윈 체이닝

```gdscript
func bounce():
    var tween = create_tween()

    # 위로 올라갔다가
    tween.tween_property(self, "position:y", position.y - 100, 0.5)

    # 아래로 내려옴
    tween.tween_property(self, "position:y", position.y, 0.5)
```

### 병렬 트윈

```gdscript
func fade_and_move():
    var tween = create_tween()

    # 병렬로 실행
    tween.set_parallel(true)

    tween.tween_property(self, "modulate:a", 0.0, 1.0)  # 페이드
    tween.tween_property(self, "position:y", position.y + 50, 1.0)  # 이동
```

### 이징

```gdscript
func ease_in_out():
    var tween = create_tween()

    tween.tween_property(self, "position:x", 500, 2.0)\
        .set_ease(Tween.EASE_IN_OUT)\
        .set_trans(Tween.TRANS_CUBIC)
```

**이징 타입:**

```gdscript
Tween.EASE_IN       # 서서히 시작
Tween.EASE_OUT      # 서서히 종료
Tween.EASE_IN_OUT   # 양쪽 부드럽게
Tween.EASE_OUT_IN   # 양쪽 급격
```

**트랜지션 타입:**

```gdscript
Tween.TRANS_LINEAR      # 선형
Tween.TRANS_SINE        # 사인
Tween.TRANS_QUAD        # 제곱
Tween.TRANS_CUBIC       # 세제곱
Tween.TRANS_ELASTIC     # 탄성
Tween.TRANS_BOUNCE      # 바운스
Tween.TRANS_BACK        # 뒤로 갔다가
```

### 반복

```gdscript
func loop_animation():
    var tween = create_tween()
    tween.set_loops()  # 무한 반복

    tween.tween_property(self, "rotation", TAU, 2.0)

# 또는 횟수 지정
func repeat_3_times():
    var tween = create_tween()
    tween.set_loops(3)

    tween.tween_property(self, "scale", Vector2(1.5, 1.5), 0.5)
    tween.tween_property(self, "scale", Vector2(1, 1), 0.5)
```

### 콜백

```gdscript
func tween_with_callback():
    var tween = create_tween()

    tween.tween_property(self, "position:x", 300, 1.0)
    tween.tween_callback(on_move_complete)

func on_move_complete():
    print("이동 완료!")
```

### 트윈 제어

```gdscript
var my_tween: Tween

func start_animation():
    my_tween = create_tween()
    my_tween.tween_property(self, "position:x", 500, 3.0)

func pause_animation():
    if my_tween:
        my_tween.pause()

func resume_animation():
    if my_tween:
        my_tween.play()

func stop_animation():
    if my_tween:
        my_tween.kill()
```

### 복잡한 트윈 시퀀스

```gdscript
func complex_animation():
    var tween = create_tween()

    # 페이드 인
    tween.tween_property(self, "modulate:a", 1.0, 0.5).from(0.0)

    # 잠깐 대기
    tween.tween_interval(0.5)

    # 회전
    tween.tween_property(self, "rotation", TAU, 1.0)

    # 동시에 크기 변경
    tween.set_parallel(true)
    tween.tween_property(self, "scale", Vector2(2, 2), 1.0)

    # 다시 순차
    tween.set_parallel(false)

    # 페이드 아웃
    tween.tween_property(self, "modulate:a", 0.0, 0.5)

    # 완료 콜백
    tween.tween_callback(queue_free)
```

## 실전 예제

### 1. 캐릭터 애니메이션 시스템

```gdscript
extends CharacterBody2D

@onready var anim_tree = $AnimationTree
@onready var state_machine = anim_tree.get("parameters/playback")
@onready var sprite = $Sprite2D

const SPEED = 200.0
const JUMP_VELOCITY = -400.0

func _ready():
    anim_tree.active = true

func _physics_process(delta):
    # 중력
    if not is_on_floor():
        velocity += get_gravity() * delta

    # 점프
    if Input.is_action_just_pressed("jump") and is_on_floor():
        velocity.y = JUMP_VELOCITY
        state_machine.travel("jump")

    # 이동
    var direction = Input.get_axis("left", "right")
    if direction:
        velocity.x = direction * SPEED
        sprite.flip_h = direction < 0
    else:
        velocity.x = move_toward(velocity.x, 0, SPEED)

    move_and_slide()

    # 애니메이션 상태 결정
    update_animation()

func update_animation():
    if not is_on_floor():
        if velocity.y < 0:
            state_machine.travel("jump")
        else:
            state_machine.travel("fall")
    elif Input.is_action_just_pressed("attack"):
        state_machine.travel("attack")
    elif abs(velocity.x) > 10:
        state_machine.travel("run")
        anim_tree.set("parameters/run/blend_position", abs(velocity.x) / SPEED)
    else:
        state_machine.travel("idle")
```

### 2. UI 애니메이션

```gdscript
extends Control

@onready var panel = $Panel

func _ready():
    # 초기 위치 (화면 밖)
    panel.position.x = -panel.size.x
    show_panel()

func show_panel():
    var tween = create_tween()
    tween.set_ease(Tween.EASE_OUT)
    tween.set_trans(Tween.TRANS_BACK)

    # 슬라이드 인
    tween.tween_property(panel, "position:x", 20, 0.5)

func hide_panel():
    var tween = create_tween()
    tween.set_ease(Tween.EASE_IN)
    tween.set_trans(Tween.TRANS_BACK)

    # 슬라이드 아웃
    tween.tween_property(panel, "position:x", -panel.size.x, 0.5)
    tween.tween_callback(queue_free)
```

### 3. 대미지 숫자 팝업

```gdscript
extends Label

func show_damage(amount: int, pos: Vector2):
    text = str(amount)
    position = pos

    var tween = create_tween()
    tween.set_parallel(true)

    # 위로 올라감
    tween.tween_property(self, "position:y", pos.y - 50, 1.0)\
        .set_ease(Tween.EASE_OUT)

    # 페이드 아웃
    tween.tween_property(self, "modulate:a", 0.0, 1.0)\
        .set_ease(Tween.EASE_IN)

    # 크기 변화
    tween.tween_property(self, "scale", Vector2(1.5, 1.5), 0.2)\
        .set_ease(Tween.EASE_OUT)
    tween.tween_property(self, "scale", Vector2(1, 1), 0.8)\
        .set_ease(Tween.EASE_IN).set_delay(0.2)

    tween.set_parallel(false)
    tween.tween_callback(queue_free)
```

### 4. 아이템 수집 효과

```gdscript
extends Sprite2D

signal collected(item)

func collect():
    # 물리 비활성화
    $CollisionShape2D.set_deferred("disabled", true)

    # 애니메이션
    var tween = create_tween()

    # 플레이어 쪽으로 이동
    var player_pos = get_tree().get_first_node_in_group("player").global_position
    tween.tween_property(self, "global_position", player_pos, 0.5)\
        .set_ease(Tween.EASE_IN)\
        .set_trans(Tween.TRANS_CUBIC)

    # 동시에 회전 & 크기 감소
    tween.set_parallel(true)
    tween.tween_property(self, "rotation", TAU * 2, 0.5)
    tween.tween_property(self, "scale", Vector2.ZERO, 0.5)\
        .set_ease(Tween.EASE_IN)

    # 완료
    tween.set_parallel(false)
    tween.tween_callback(func():
        collected.emit(self)
        queue_free()
    )
```

### 5. 보스 등장 씬

```gdscript
extends Node2D

@onready var boss = $Boss
@onready var camera = $Camera2D
@onready var health_bar = $UI/BossHealthBar

func _ready():
    boss_entrance()

func boss_entrance():
    # 보스 초기 위치 (화면 위)
    boss.position.y = -500

    # 카메라 쉐이크 준비
    var original_offset = camera.offset

    var tween = create_tween()

    # 1단계: 보스 하강
    tween.tween_property(boss, "position:y", 0, 2.0)\
        .set_ease(Tween.EASE_OUT)\
        .set_trans(Tween.TRANS_BOUNCE)

    # 2단계: 카메라 쉐이크
    tween.tween_callback(func(): shake_camera(original_offset))

    # 3단계: 체력바 등장
    tween.tween_interval(0.5)
    tween.tween_property(health_bar, "modulate:a", 1.0, 0.5).from(0.0)

    # 4단계: 보스 애니메이션 시작
    tween.tween_callback(func(): boss.start_battle())

func shake_camera(original_offset: Vector2):
    var shake_tween = create_tween()
    shake_tween.set_loops(10)

    shake_tween.tween_property(camera, "offset",
        original_offset + Vector2(randf_range(-10, 10), randf_range(-10, 10)),
        0.05)

    shake_tween.tween_callback(func(): camera.offset = original_offset)
```

### 6. 상태 머신 (점프 공격)

```
StateMachine 구조:

Idle ←→ Walk ←→ Run
  ↓       ↓       ↓
  └──→ Jump ←────┘
         ↓
    JumpAttack
         ↓
      Landing
         ↓
       Idle
```

**AnimationTree 설정:**

```
1. Root: AnimationNodeStateMachine

2. States:
   - idle
   - walk
   - run
   - jump
   - jump_attack
   - landing

3. Transitions:
   - idle ↔ walk: 속도 체크
   - walk ↔ run: 속도 체크
   - any → jump: is_jumping
   - jump → jump_attack: attack_pressed
   - jump_attack → landing: at_end
   - landing → idle: at_end
```

**GDScript:**

```gdscript
extends CharacterBody2D

@onready var anim_tree = $AnimationTree
@onready var state_machine = anim_tree.get("parameters/playback")

var can_jump_attack = false

func _physics_process(delta):
    # ... 이동 로직 ...

    # 점프
    if Input.is_action_just_pressed("jump") and is_on_floor():
        velocity.y = JUMP_VELOCITY
        can_jump_attack = true
        state_machine.travel("jump")

    # 공중 공격
    if Input.is_action_just_pressed("attack") and can_jump_attack:
        state_machine.travel("jump_attack")
        can_jump_attack = false

    # 착지
    if is_on_floor() and state_machine.get_current_node() in ["jump", "fall", "jump_attack"]:
        state_machine.travel("landing")

    move_and_slide()
```

### 7. 부드러운 카메라 따라가기

```gdscript
extends Camera2D

@export var follow_speed: float = 5.0
@export var target: Node2D

func _process(delta):
    if target:
        # 현재 위치에서 타겟까지 부드럽게 보간
        global_position = global_position.lerp(
            target.global_position,
            follow_speed * delta
        )

# 또는 Tween 사용
func follow_with_tween(new_target: Node2D):
    target = new_target

    var tween = create_tween()
    tween.set_ease(Tween.EASE_OUT)
    tween.set_trans(Tween.TRANS_CUBIC)

    tween.tween_property(self, "global_position",
        target.global_position, 1.0)
```

## 최적화 팁

### 1. 애니메이션 압축

```
Import 설정:
- Animation > Compression: Lossy
- Animation > FPS: 30 (60 대신)
```

### 2. 불필요한 트랙 제거

```
애니메이션에서 변하지 않는 프로퍼티는 제거
```

### 3. LOD (Level of Detail)

```gdscript
func _process(delta):
    var dist = global_position.distance_to(camera.global_position)

    if dist > 1000:
        # 멀면 애니메이션 비활성화
        anim_player.pause()
    else:
        anim_player.play()
```

### 4. 애니메이션 캐싱

```gdscript
# 자주 쓰는 애니메이션 미리 로드
@onready var idle_anim = anim_player.get_animation("idle")
@onready var walk_anim = anim_player.get_animation("walk")
```

## 요약

- ✅ AnimationPlayer 키프레임 애니메이션
- ✅ AnimationTree 상태 머신과 블렌딩
- ✅ 2D 스프라이트 애니메이션
- ✅ 3D 스켈레탈 애니메이션 (루트 모션, IK)
- ✅ Tween 코드 애니메이션
- ✅ 실전 예제 (캐릭터, UI, 이펙트)

Godot 애니메이션 시스템 완전 마스터!
