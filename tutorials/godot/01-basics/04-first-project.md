# 첫 번째 프로젝트: 간단한 2D 게임

## 목차
1. [프로젝트 개요](#프로젝트-개요)
2. [프로젝트 설정](#프로젝트-설정)
3. [플레이어 만들기](#플레이어-만들기)
4. [움직임 구현](#움직임-구현)
5. [테스트 환경 만들기](#테스트-환경-만들기)
6. [실행 및 테스트](#실행-및-테스트)

## 프로젝트 개요

### 만들 게임
간단한 2D 플랫포머 캐릭터 컨트롤러

### 학습 목표
- 프로젝트 생성 및 설정
- 캐릭터 씬 만들기
- 기본 이동 스크립트 작성
- 물리 엔진 사용
- 게임 실행 및 디버깅

### 필요한 리소스
- 플레이어 스프라이트 (또는 placeholder)
- 타일 또는 플랫폼 스프라이트

## 프로젝트 설정

### 1. 새 프로젝트 생성
1. Godot 프로젝트 매니저 열기
2. "New Project" 클릭
3. 설정:
   - **Project Name**: FirstGame
   - **Project Path**: 원하는 경로 선택
   - **Renderer**: Forward+ (또는 Mobile)
4. "Create & Edit" 클릭

### 2. 프로젝트 설정 구성
1. Project > Project Settings
2. **Display > Window**:
   ```
   Width: 1280
   Height: 720
   Mode: Windowed
   ```
3. **Rendering > Textures**:
   ```
   Default Texture Filter: Nearest (픽셀 아트용)
   ```

### 3. 폴더 구조 생성
FileSystem에서 폴더 생성:
```
res://
├── scenes/
├── scripts/
├── assets/
│   ├── sprites/
│   └── tilesets/
└── project.godot
```

## 플레이어 만들기

### 1. 플레이어 씬 생성

#### 새 씬 만들기
1. Scene > New Scene (Ctrl + N)
2. "Other Node" 클릭
3. "CharacterBody2D" 검색 및 선택
4. Create 클릭

#### 노드 이름 변경
```
CharacterBody2D → Player
```

### 2. 비주얼 추가

#### Sprite2D 노드 추가
1. Player 노드 선택
2. + 버튼 클릭
3. "Sprite2D" 검색
4. Create

#### 임시 텍스처 사용
스프라이트가 없는 경우:
1. Sprite2D 선택
2. Inspector > Texture
3. "New ImageTexture" 또는 "Load" 클릭
4. 또는 Placeholder 사용:
   ```gdscript
   # 나중에 추가할 방법
   ```

#### 실제 이미지 사용
1. assets/sprites/에 이미지 드래그
2. Sprite2D > Texture에 드래그
3. 또는 "Load" 버튼으로 선택

### 3. 충돌 형태 추가

#### CollisionShape2D 추가
1. Player 노드 선택
2. + 버튼 > "CollisionShape2D"
3. Create

#### Shape 설정
1. CollisionShape2D 선택
2. Inspector > Shape
3. "[Empty]" 클릭 > "New CapsuleShape2D"
4. 뷰포트에서 크기 조절:
   - 오렌지색 핸들을 드래그
   - 캐릭터 스프라이트에 맞게 조절

### 4. 씬 저장
1. Scene > Save Scene (Ctrl + S)
2. 경로: res://scenes/player.tscn
3. Save

### 완성된 구조
```
Player (CharacterBody2D)
├── Sprite2D
│   └── Texture: [your_sprite.png]
└── CollisionShape2D
    └── Shape: CapsuleShape2D
```

## 움직임 구현

### 1. 스크립트 추가

#### 새 스크립트 생성
1. Player 노드 선택
2. 우클릭 > "Attach Script" 또는 스크립트 아이콘 클릭
3. 설정:
   - **Language**: GDScript
   - **Path**: res://scripts/player.gd
   - **Template**: CharacterBody2D: Basic Movement
4. Create

### 2. 기본 이동 코드

#### 완전한 플레이어 스크립트
```gdscript
extends CharacterBody2D

# 이동 속도
const SPEED = 300.0

# 점프 강도
const JUMP_VELOCITY = -400.0

# 중력 (프로젝트 설정에서 가져옴)
var gravity = ProjectSettings.get_setting("physics/2d/default_gravity")

func _physics_process(delta):
    # 중력 적용
    if not is_on_floor():
        velocity.y += gravity * delta

    # 점프 처리
    if Input.is_action_just_pressed("ui_accept") and is_on_floor():
        velocity.y = JUMP_VELOCITY

    # 좌우 이동 입력 받기
    var direction = Input.get_axis("ui_left", "ui_right")

    if direction:
        # 입력이 있으면 해당 방향으로 이동
        velocity.x = direction * SPEED
    else:
        # 입력이 없으면 서서히 정지
        velocity.x = move_toward(velocity.x, 0, SPEED)

    # 물리 엔진으로 이동 처리
    move_and_slide()
```

### 3. 코드 이해하기

#### extends CharacterBody2D
```gdscript
extends CharacterBody2D
```
- 이 스크립트가 CharacterBody2D를 확장함
- CharacterBody2D의 모든 기능 사용 가능

#### 상수 정의
```gdscript
const SPEED = 300.0          # 이동 속도 (픽셀/초)
const JUMP_VELOCITY = -400.0 # 점프 속도 (음수 = 위쪽)
```

#### 중력 설정
```gdscript
var gravity = ProjectSettings.get_setting("physics/2d/default_gravity")
```
- 프로젝트 설정의 중력 값 사용
- 기본값: 980 (픽셀/초²)

#### _physics_process(delta)
```gdscript
func _physics_process(delta):
```
- 물리 프레임마다 호출 (60 FPS)
- delta: 이전 프레임과의 시간 차이

#### 중력 적용
```gdscript
if not is_on_floor():
    velocity.y += gravity * delta
```
- 바닥에 있지 않으면 중력 적용
- delta를 곱해 프레임 독립적으로 만듦

#### 점프 처리
```gdscript
if Input.is_action_just_pressed("ui_accept") and is_on_floor():
    velocity.y = JUMP_VELOCITY
```
- 스페이스바 누름 AND 바닥에 있음
- 위쪽 속도 부여 (음수)

#### 좌우 이동
```gdscript
var direction = Input.get_axis("ui_left", "ui_right")
```
- 화살표 키 입력 받기
- 왼쪽: -1, 오른쪽: +1, 입력 없음: 0

```gdscript
if direction:
    velocity.x = direction * SPEED
else:
    velocity.x = move_toward(velocity.x, 0, SPEED)
```
- 입력이 있으면: 해당 방향으로 이동
- 입력이 없으면: 부드럽게 정지

#### 이동 실행
```gdscript
move_and_slide()
```
- CharacterBody2D의 내장 함수
- velocity를 사용해 이동 및 충돌 처리

### 4. 입력 매핑 확인

#### 기본 입력 확인
1. Project > Project Settings
2. "Input Map" 탭
3. 기본 액션 확인:
   - **ui_left**: 왼쪽 화살표, A
   - **ui_right**: 오른쪽 화살표, D
   - **ui_accept**: 스페이스, Enter

#### 커스텀 입력 추가 (선택)
1. "Add New Action" 입력창에 "jump" 입력
2. Add 클릭
3. + 버튼 클릭 > "Key" 선택
4. Space 키 누르기
5. OK

코드 수정:
```gdscript
if Input.is_action_just_pressed("jump") and is_on_floor():
```

## 테스트 환경 만들기

### 1. 레벨 씬 생성

#### 새 씬 만들기
1. Scene > New Scene
2. "2D Scene" 선택 (Node2D 자동 생성)
3. 이름: Level

### 2. 플레이어 인스턴스 추가
1. Level 노드 선택
2. 우클릭 > "Instance Child Scene"
3. player.tscn 선택
4. Open

### 3. 플랫폼 추가

#### StaticBody2D로 플랫폼 만들기
1. Level 노드 선택
2. + 버튼 > "StaticBody2D"
3. 이름: Ground

#### 비주얼 추가
1. Ground 노드 선택
2. + 버튼 > "ColorRect" 또는 "Sprite2D"
3. ColorRect 사용 시:
   - Size: (800, 100)
   - Color: 원하는 색

#### 충돌 형태 추가
1. Ground 선택
2. + 버튼 > "CollisionShape2D"
3. Shape > "New RectangleShape2D"
4. 크기 조절

### 4. 카메라 추가 (선택)

#### Player에 카메라 추가
1. player.tscn 열기
2. Player 노드 선택
3. + 버튼 > "Camera2D"
4. Inspector에서:
   - **Enabled**: 체크
   - **Position Smoothing > Enabled**: 체크
   - **Smoothing Speed**: 5

### 5. 레벨 씬 저장
1. Scene > Save Scene
2. 경로: res://scenes/level.tscn
3. Save

### 완성된 레벨 구조
```
Level (Node2D)
├── Player (인스턴스)
│   ├── Sprite2D
│   ├── CollisionShape2D
│   └── Camera2D
└── Ground (StaticBody2D)
    ├── ColorRect
    └── CollisionShape2D
```

## 실행 및 테스트

### 1. 메인 씬 설정
1. Project > Project Settings
2. "Application" > "Run"
3. **Main Scene**: res://scenes/level.tscn 선택
4. Close

또는:
1. level.tscn 열기
2. Scene 패널에서 재생 버튼 옆 별 아이콘 클릭

### 2. 프로젝트 실행
**F5** 키 누르기 또는 상단의 재생 버튼 클릭

### 3. 테스트 체크리스트
- [ ] 플레이어가 화면에 표시됨
- [ ] 중력으로 플레이어가 떨어짐
- [ ] 플랫폼에 착지함
- [ ] 왼쪽 화살표로 왼쪽 이동
- [ ] 오른쪽 화살표로 오른쪽 이동
- [ ] 스페이스바로 점프
- [ ] 카메라가 플레이어를 따라감

### 4. 디버깅

#### 플레이어가 떨어지지 않음
- Ground의 CollisionShape2D 확인
- Player의 CollisionShape2D 확인
- 프로젝트 설정의 중력 확인

#### 입력이 작동하지 않음
- Project Settings > Input Map 확인
- 스크립트 오류 확인 (출력 패널)

#### 플레이어가 보이지 않음
- Sprite2D의 Texture 확인
- 카메라 위치 확인
- Player의 position 확인

#### 충돌이 작동하지 않음
- CollisionShape2D의 Shape가 설정되었는지 확인
- 레이어 및 마스크 확인

## 개선 아이디어

### 1. 코요테 타임 (Coyote Time)
플랫폼에서 떨어진 후 짧은 시간 동안 점프 허용:
```gdscript
var coyote_time = 0.1
var coyote_timer = 0.0

func _physics_process(delta):
    if is_on_floor():
        coyote_timer = coyote_time
    else:
        coyote_timer -= delta

    if Input.is_action_just_pressed("ui_accept") and coyote_timer > 0:
        velocity.y = JUMP_VELOCITY
        coyote_timer = 0
```

### 2. 점프 버퍼링
점프 입력을 짧은 시간 동안 기억:
```gdscript
var jump_buffer_time = 0.1
var jump_buffer_timer = 0.0

func _physics_process(delta):
    if Input.is_action_just_pressed("ui_accept"):
        jump_buffer_timer = jump_buffer_time
    else:
        jump_buffer_timer -= delta

    if jump_buffer_timer > 0 and is_on_floor():
        velocity.y = JUMP_VELOCITY
        jump_buffer_timer = 0
```

### 3. 가변 점프 높이
버튼을 길게 누를수록 높이 점프:
```gdscript
func _physics_process(delta):
    if not is_on_floor():
        velocity.y += gravity * delta

        # 점프 버튼을 놓으면 상승 속도 감소
        if velocity.y < 0 and not Input.is_action_pressed("ui_accept"):
            velocity.y += gravity * delta * 0.5
```

### 4. 스프라이트 방향 전환
이동 방향에 따라 스프라이트 뒤집기:
```gdscript
@onready var sprite = $Sprite2D

func _physics_process(delta):
    var direction = Input.get_axis("ui_left", "ui_right")

    if direction != 0:
        sprite.flip_h = direction < 0
```

## 다음 단계

첫 프로젝트를 완성했습니다! 다음으로:
- GDScript 심화 학습
- 애니메이션 추가
- 적 및 수집 아이템 만들기
- UI 추가 (점수, 체력 등)
- 레벨 디자인

## 요약

이 튜토리얼에서 배운 내용:
- ✅ 프로젝트 생성 및 설정
- ✅ CharacterBody2D 사용
- ✅ 기본 물리 및 이동 구현
- ✅ 입력 처리
- ✅ 씬 인스턴싱
- ✅ 게임 실행 및 테스트

축하합니다! 첫 번째 Godot 프로젝트를 완성했습니다!
