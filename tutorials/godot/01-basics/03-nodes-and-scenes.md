# 노드(Node)와 씬(Scene) 시스템

## 목차
1. [노드란 무엇인가](#노드란-무엇인가)
2. [씬이란 무엇인가](#씬이란-무엇인가)
3. [노드 계층 구조](#노드-계층-구조)
4. [첫 씬 만들기](#첫-씬-만들기)
5. [노드 타입](#노드-타입)
6. [씬 인스턴싱](#씬-인스턴싱)
7. [씬 재사용과 조합](#씬-재사용과-조합)

## 노드란 무엇인가

### 기본 개념
**노드(Node)**는 Godot의 가장 기본적인 빌딩 블록입니다.

#### 노드의 특징
- **단일 기능**: 각 노드는 하나의 명확한 목적을 가짐
- **계층 구조**: 부모-자식 관계로 구성
- **속성**: 각 노드는 고유한 속성(Properties)을 가짐
- **메서드**: 특정 기능을 수행하는 함수들
- **시그널**: 이벤트 통신 메커니즘

### 노드의 구성 요소

#### 1. 이름 (Name)
```
Player  # 노드 이름
```
- 고유 식별자
- 씬 내에서 다른 노드 참조에 사용
- 의미 있는 이름 사용 권장

#### 2. 속성 (Properties)
```gdscript
position = Vector2(100, 200)
rotation = 1.57
scale = Vector2(2, 2)
```

#### 3. 메서드 (Methods)
```gdscript
queue_free()  # 노드 삭제
get_parent()  # 부모 노드 얻기
add_child()   # 자식 노드 추가
```

#### 4. 시그널 (Signals)
```gdscript
signal health_changed
signal died
```

## 씬이란 무엇인가

### 기본 개념
**씬(Scene)**은 노드들의 모음입니다.

#### 씬의 특징
- **재사용 가능**: 여러 곳에서 사용 가능
- **독립적**: 자체 완결적인 구조
- **계층적**: 씬 안에 씬을 포함 가능
- **저장 가능**: .tscn 파일로 저장

### 씬의 구조
```
Scene (루트 노드)
├── 자식 노드 1
│   ├── 손자 노드 1
│   └── 손자 노드 2
└── 자식 노드 2
```

### 씬 파일 (.tscn)
- 텍스트 기반 씬 파일 (기본)
- .scn: 바이너리 씬 파일
- res:// 경로로 참조

## 노드 계층 구조

### 부모-자식 관계

#### 계층 구조 예시
```
Player (CharacterBody2D)          # 루트
├── Sprite2D                      # 레벨 1
├── CollisionShape2D              # 레벨 1
├── Camera2D                      # 레벨 1
└── WeaponHolder (Node2D)         # 레벨 1
    └── Weapon (Sprite2D)         # 레벨 2
```

### 계층 구조의 영향

#### 1. 변환 상속 (Transform Inheritance)
```gdscript
# 부모가 이동하면 자식도 함께 이동
Parent.position = Vector2(100, 0)
# Child의 절대 위치도 100픽셀 이동됨
```

#### 2. 상대 좌표
```gdscript
# 자식의 position은 부모 기준 상대 좌표
Child.position = Vector2(10, 0)  # 부모로부터 10픽셀 오른쪽
```

#### 3. 회전과 스케일
```gdscript
# 부모의 회전/스케일이 자식에게 영향
Parent.rotation = PI / 4  # 45도 회전
# Child도 함께 회전됨
```

#### 4. 가시성
```gdscript
# 부모를 숨기면 자식도 숨겨짐
Parent.visible = false
# 모든 자식도 보이지 않음
```

### 노드 경로 (Node Path)

#### 절대 경로
```gdscript
get_node("/root/Main/Player")
```

#### 상대 경로
```gdscript
get_node("../Player")        # 형제 노드
get_node("Player/Sprite2D")  # 자식의 자식
$Player/Sprite2D             # 단축 문법
```

#### $ 문법
```gdscript
$Player              # get_node("Player")와 동일
$"Player/Weapon"     # get_node("Player/Weapon")
$"../Enemy"          # 부모의 다른 자식
```

## 첫 씬 만들기

### 단계별 가이드

#### 1. 새 씬 생성
1. Scene 메뉴 > New Scene (Ctrl + N)
2. 또는 프로젝트 매니저에서 "New Scene"

#### 2. 루트 노드 선택
Scene 패널에서 다음 중 선택:
- **2D Scene**: Node2D (2D 게임)
- **3D Scene**: Node3D (3D 게임)
- **User Interface**: Control (UI)
- **Other Node**: 커스텀 루트 노드

#### 3. 루트 노드 이름 변경
```
Node2D → Player
```

#### 4. 자식 노드 추가
1. 루트 노드 선택
2. + 버튼 또는 Ctrl + A
3. 노드 타입 검색 (예: Sprite2D)
4. Create 클릭

#### 5. 노드 구성
```
Player (CharacterBody2D)
├── Sprite2D
└── CollisionShape2D
```

#### 6. 씬 저장
1. Scene > Save Scene (Ctrl + S)
2. 파일명: player.tscn
3. 경로: res://scenes/player.tscn

### 실전 예제: 플레이어 캐릭터

#### 완성 구조
```
Player (CharacterBody2D)
├── AnimatedSprite2D
├── CollisionShape2D
├── Camera2D
└── RayCast2D
```

#### 단계별 구성

**1단계: 루트 노드 생성**
- CharacterBody2D 노드 생성
- 이름: Player

**2단계: 비주얼 추가**
- AnimatedSprite2D 추가
- Sprite Frames 설정
- 애니메이션 프레임 추가

**3단계: 충돌 형태 추가**
- CollisionShape2D 추가
- Shape 속성에서 CapsuleShape2D 선택
- 크기 조절

**4단계: 카메라 추가**
- Camera2D 추가
- Enabled 체크
- Position Mode: Follow

**5단계: 저장**
- Ctrl + S
- res://scenes/player.tscn

## 노드 타입

### 2D 노드

#### 기본 2D 노드
- **Node2D**: 2D 변환을 가진 기본 노드
- **Sprite2D**: 2D 이미지 표시
- **AnimatedSprite2D**: 애니메이션 스프라이트
- **TileMap**: 타일맵
- **ParallaxBackground**: 패럴랙스 배경

#### 물리 2D 노드
- **RigidBody2D**: 물리 시뮬레이션 바디
- **CharacterBody2D**: 캐릭터 컨트롤러
- **StaticBody2D**: 정적 바디 (벽, 바닥)
- **Area2D**: 영역 감지
- **CollisionShape2D**: 충돌 형태
- **CollisionPolygon2D**: 폴리곤 충돌 형태

#### UI 노드
- **Control**: UI 요소의 기본
- **Button**: 버튼
- **Label**: 텍스트 레이블
- **TextureRect**: 텍스처 표시
- **Container**: 레이아웃 컨테이너

### 3D 노드

#### 기본 3D 노드
- **Node3D**: 3D 변환을 가진 기본 노드
- **MeshInstance3D**: 3D 메시 표시
- **Camera3D**: 3D 카메라
- **Light3D**: 조명
- **WorldEnvironment**: 환경 설정

#### 물리 3D 노드
- **RigidBody3D**: 3D 물리 바디
- **CharacterBody3D**: 3D 캐릭터
- **StaticBody3D**: 정적 3D 바디
- **Area3D**: 3D 영역
- **CollisionShape3D**: 3D 충돌 형태

### 유틸리티 노드

#### 로직 & 타이머
- **Node**: 기본 로직 노드
- **Timer**: 타이머
- **AnimationPlayer**: 애니메이션 플레이어
- **AudioStreamPlayer**: 오디오 재생

#### 리소스 관리
- **ResourcePreloader**: 리소스 프리로드
- **Path2D / Path3D**: 경로
- **PathFollow2D / PathFollow3D**: 경로 추적

## 씬 인스턴싱

### 기본 개념
인스턴싱은 씬을 다른 씬에 재사용하는 것입니다.

### 씬 인스턴스 생성

#### 에디터에서
1. 부모 노드 선택
2. 우클릭 > Instance Child Scene
3. 씬 파일 선택 (예: player.tscn)
4. Open 클릭

#### 스크립트에서
```gdscript
# 씬 로드
var player_scene = preload("res://scenes/player.tscn")

# 인스턴스 생성
var player = player_scene.instantiate()

# 씬에 추가
add_child(player)

# 위치 설정
player.position = Vector2(100, 100)
```

### 인스턴스 특징

#### 독립성
- 각 인스턴스는 독립적
- 속성 변경이 다른 인스턴스에 영향 없음

#### 원본 씬 연결
- 원본 씬 수정 시 모든 인스턴스 업데이트
- 개별 인스턴스 오버라이드 가능

#### 인스턴스 표시
- Scene 패널에서 분홍색 화살표 아이콘
- 우클릭 > Open in Editor로 원본 편집

### 로컬 변경 (Local Override)

#### 속성 오버라이드
```
# 원본 씬
Player (position: 0, 0)

# 인스턴스 1
Player (position: 100, 100)  # 오버라이드

# 인스턴스 2
Player (position: 200, 50)   # 오버라이드
```

#### 오버라이드 표시
- Inspector에서 초록색 점으로 표시
- 우클릭 > Revert로 원본 값으로 복원

## 씬 재사용과 조합

### 조합 패턴

#### 예제: 게임 레벨
```
Level (Node2D)
├── Player (인스턴스)
├── Enemies (Node2D)
│   ├── Enemy (인스턴스)
│   ├── Enemy (인스턴스)
│   └── Enemy (인스턴스)
├── Collectibles (Node2D)
│   ├── Coin (인스턴스)
│   ├── Coin (인스턴스)
│   └── PowerUp (인스턴스)
└── Environment (Node2D)
    ├── TileMap
    └── Background (인스턴스)
```

### 씬 설계 원칙

#### 1. 단일 책임
각 씬은 하나의 명확한 목적:
- Player.tscn: 플레이어 캐릭터
- Enemy.tscn: 적 캐릭터
- UI.tscn: 사용자 인터페이스

#### 2. 재사용성
자주 사용되는 요소는 별도 씬으로:
- Button.tscn
- Coin.tscn
- Particle.tscn

#### 3. 계층 분리
복잡한 시스템을 작은 씬으로 분할:
```
Game
├── Level.tscn
├── Player.tscn
├── UI.tscn
└── Audio.tscn
```

### 동적 씬 관리

#### 씬 생성
```gdscript
func spawn_enemy():
    var enemy_scene = preload("res://scenes/enemy.tscn")
    var enemy = enemy_scene.instantiate()
    enemy.position = spawn_position
    add_child(enemy)
```

#### 씬 제거
```gdscript
func remove_enemy(enemy):
    enemy.queue_free()  # 안전한 삭제
```

#### 씬 교체
```gdscript
func change_scene():
    get_tree().change_scene_to_file("res://scenes/level2.tscn")
```

## 실전 팁

### 1. 명명 규칙
```
좋은 예:
- PlayerCharacter
- EnemySpawner
- UIHealthBar

나쁜 예:
- Node2D
- Sprite
- Area
```

### 2. 씬 구조화
```
res://
├── scenes/
│   ├── characters/
│   │   ├── player.tscn
│   │   └── enemy.tscn
│   ├── levels/
│   │   ├── level1.tscn
│   │   └── level2.tscn
│   └── ui/
│       ├── main_menu.tscn
│       └── hud.tscn
```

### 3. 씬 편집 워크플로우
1. 씬을 열어서 편집
2. 저장 (Ctrl + S)
3. 인스턴스가 자동으로 업데이트됨

### 4. 그룹 활용
```gdscript
# 노드를 그룹에 추가
add_to_group("enemies")

# 그룹의 모든 노드에 접근
get_tree().call_group("enemies", "take_damage", 10)
```

## 다음 단계

노드와 씬을 이해했다면:
- GDScript로 노드 제어하기
- 시그널을 통한 노드 통신
- 실제 게임 프로젝트 시작

## 요약

- **노드**: Godot의 기본 빌딩 블록
- **씬**: 노드의 모음, 재사용 가능
- **계층 구조**: 부모-자식 관계
- **인스턴싱**: 씬 재사용
- **조합**: 작은 씬들을 조합하여 복잡한 시스템 구축
