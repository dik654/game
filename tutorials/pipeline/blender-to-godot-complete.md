# Blender to Godot 완전한 파이프라인

## 목차
1. [파이프라인 개요](#파이프라인-개요)
2. [캐릭터 제작 (Blender)](#캐릭터-제작-blender)
3. [환경 에셋 제작](#환경-에셋-제작)
4. [Export 설정](#export-설정)
5. [Godot Import](#godot-import)
6. [최적화 및 테스트](#최적화-및-테스트)

## 파이프라인 개요

### 전체 워크플로우

```
[Blender]                          [Godot]

1. 모델링                          6. Import
    ↓
2. UV 언래핑                       7. 재질 설정
    ↓
3. 텍스처 (PBR)                    8. 씬 구성
    ↓
4. 리깅                            9. 스크립트 연결
    ↓
5. 애니메이션                      10. 테스트 & 최적화
    ↓
    Export (.glb)
```

### 파일 포맷

#### glTF 2.0 (.glb/.gltf) - 권장
```
장점:
  - 오픈 표준
  - PBR 재질 지원
  - 애니메이션 포함
  - 파일 크기 작음

사용:
  - 캐릭터 (애니메이션)
  - 환경 에셋
  - UI 3D 요소
```

#### FBX (.fbx) - 대안
```
장점:
  - 업계 표준
  - 호환성 높음

단점:
  - 파일 크기 큼
  - 때때로 문제 발생

사용:
  - 레거시 에셋
  - 다른 툴과 호환
```

#### OBJ (.obj) - 정적만
```
장점:
  - 단순함
  - 어디서나 지원

단점:
  - 애니메이션 없음
  - 재질 제한적

사용:
  - 정적 프롭
  - 레벨 지오메트리
```

## 캐릭터 제작 (Blender)

### 1. 모델링

#### 게임용 모델링 가이드라인

**폴리곤 수:**
```
모바일:
  - 메인 캐릭터: 2,000~5,000 tris
  - NPC: 1,000~2,000 tris

PC:
  - 메인 캐릭터: 10,000~20,000 tris
  - NPC: 3,000~7,000 tris

하이엔드:
  - 제한 없음 (60,000+ tris)
```

**토폴로지:**
- Quads만 사용
- 균일한 폴리곤 밀도
- 자연스러운 엣지 플로우

**스케일:**
```
Blender 유닛 = Godot 미터
캐릭터 높이: ~1.8 유닛 (180cm)
```

#### 실습: 간단한 캐릭터

```
1. 몸통:
   - Cube 시작
   - Subdivision Surface
   - 형태 조각

2. 팔다리:
   - Cylinder
   - Loop Cut으로 관절
   - Mirror Modifier

3. 머리:
   - UV Sphere
   - 얼굴 디테일

4. 손:
   - 간단한 mittens (모바일)
   - 또는 손가락 (PC)

5. 최종 폴리곤: ~3,000 tris
```

### 2. UV 언래핑

#### 게임용 UV 전략

**텍스처 아틀라스:**
```
┌──────────────────────┐
│        ┌─────┐       │
│ 머리   │ 몸  │  팔   │
│        └─────┘       │
├──────────────────────┤
│  다리  │ 다리 │ 손   │
└──────────────────────┘

1024x1024 또는 2048x2048
```

**UV 배치:**
```
1. 중요도 순 공간 할당:
   - 얼굴: 30%
   - 몸통: 35%
   - 팔다리: 30%
   - 손: 5%

2. 대칭 활용:
   - 왼쪽 = 오른쪽 UV
   - 텍스처 메모리 절약

3. Padding:
   - Island Margin: 0.01
   - Bleeding 방지
```

### 3. 텍스처 (PBR)

#### 필수 텍스처 맵

**1. BaseColor (Albedo)**
```
해상도: 2048x2048
포맷: PNG (손실 없음)
sRGB: Yes
```

**2. Normal Map**
```
해상도: 2048x2048
포맷: PNG
sRGB: No (Linear)
```

**3. Roughness**
```
해상도: 1024x1024
포맷: PNG
sRGB: No
```

**4. Metallic (선택)**
```
해상도: 1024x1024
포맷: PNG
sRGB: No
```

#### 텍스처 베이킹

**Blender에서:**

```
1. UV 언래핑 완료

2. 새 이미지 생성:
   - Image Editor > New
   - 이름: Character_BaseColor
   - 2048x2048, RGBA

3. 재질 노드:
   - Image Texture 노드 추가
   - Character_BaseColor 선택
   - 노드 선택 (활성화)

4. Render Properties:
   - Render Engine: Cycles
   - Bake > Bake Type: Diffuse
   - Influence > Color: On
   - Bake

5. 이미지 저장:
   - Image Editor > Image > Save As

6. 다른 맵들도 반복:
   - Normal
   - Roughness
   - Metallic
```

### 4. 리깅

#### Rigify 사용

```
1. 캐릭터를 T-Pose로

2. Rigify Meta-Rig 추가:
   - Shift + A > Armature > Human

3. Meta-Rig 조정:
   - Edit Mode
   - 캐릭터에 맞게 본 배치

4. Generate Rig:
   - Armature Properties
   - Generate Rig

5. 메시 연결:
   - 메시 선택
   - Rig 선택
   - Ctrl + P > Automatic Weights

6. Weight Painting:
   - 관절 부분 조정
```

#### 게임용 Rig 최적화

**Deformation Bones만 Export:**

```
Object Data Properties (Armature):
  Skeleton:
    [✓] Deform

각 Bone:
  - 제어 본: Deform Off
  - 변형 본: Deform On
```

### 5. 애니메이션

#### 게임 애니메이션 원칙

**1. Root Motion**
```
옵션 A: 제자리 (In-Place)
  - 캐릭터는 제자리
  - 엔진이 이동 처리

옵션 B: Root Bone 이동
  - Root Bone이 실제 이동
  - Godot에서 Root Motion 추출
```

**2. 루프 애니메이션**
```
시작 프레임 = 끝 프레임

예: 걷기 사이클
  Frame 1: 왼발 착지
  Frame 10: 오른발 착지
  Frame 20: 왼발 착지 (= Frame 1)
```

#### 필수 애니메이션

**이동:**
```
- Idle (대기)
- Walk (걷기)
- Run (달리기)
- Jump_Start (점프 시작)
- Jump_Loop (공중)
- Jump_Land (착지)
```

**전투:**
```
- Attack_1
- Attack_2
- Attack_3
- Block
- Hit
- Death
```

#### 애니메이션 작성

```
1. Pose Mode

2. Auto Key On:
   - Timeline > 자동 키프레임

3. 포즈 작성:
   - 본 회전 (주로)
   - I: 키프레임 삽입

4. 타이밍 조정:
   - Dope Sheet

5. 다듬기:
   - Graph Editor
   - F-Curve 조정

6. 이름 지정:
   - Action Editor
   - 명확한 이름 (walk, run 등)
```

## 환경 에셋 제작

### 모듈러 레벨 피스

#### 원칙

**1. 그리드 스냅**
```
1m x 1m 그리드
Blender: 1 unit = 1m
Godot: 1 unit = 1m
```

**2. 피벗 포인트**
```
중앙 또는 모서리에 배치
일관성 유지
```

**3. LOD (Level of Detail)**
```
LOD0: 0-10m (높은 디테일)
LOD1: 10-25m (중간)
LOD2: 25-50m (낮음)
LOD3: 50m+ (매우 낮음)
```

### 실습: 벽 모듈

```
1. 1m x 2.5m x 0.2m 벽

2. UV:
   - 타일 텍스처 사용
   - UV Scale 조정

3. Collision:
   - 단순 Box Collider
   - 별도 메시

4. Export:
   - wall_1m.glb
```

## Export 설정

### glTF 2.0 Export (권장)

**File > Export > glTF 2.0 (.glb/.gltf)**

#### 필수 설정

```
Format:
  ○ glTF Binary (.glb)  ← 선택

Include:
  [✓] Selected Objects (선택한 것만)
  또는
  [ ] (모두)

  [✓] Custom Properties
  [✓] Cameras (필요시)
  [✓] Punctual Lights (조명)

Transform:
  [✓] +Y Up (Godot 호환)

Geometry:
  [✓] Apply Modifiers
  [✓] UVs
  [✓] Normals
  [✓] Tangents
  [✓] Vertex Colors (선택)

  [ ] Loose Edges
  [ ] Loose Points

Compression:
  [ ] Compress (품질 유지)

Material:
  Images: Automatic (텍스처 자동 포함)

Shape Keys:
  [✓] Shape Keys
  [✓] Shape Key Normals
  [✓] Shape Key Tangents

Armature:
  [✓] Skinning
  [✓] Include All Bone Influences (품질)

  [✓] Export Deformation Bones Only (최적화)

Animation:
  [✓] Use Current Frame (정적)
  또는
  [✓] Animation
    [✓] Limit to Playback Range
    Sampling Rate: 60 (60 FPS)
    [✓] Always Sample Animations

    [✓] Export all Armature Actions (모든 애니메이션)
    또는
    [✓] NLA Strips

    [✓] Optimize Animation Size
    [ ] Force Sample Rate (자동)
```

### 폴더 구조

```
blender_project/
├── character.blend
├── export/
│   └── character.glb
└── textures/
    ├── character_basecolor.png
    ├── character_normal.png
    ├── character_roughness.png
    └── character_metallic.png
```

## Godot Import

### 1. 파일 복사

```
godot_project/
└── assets/
    └── characters/
        └── player/
            ├── player.glb
            └── textures/
```

### 2. Import 설정

**.glb 파일 선택 > Import 탭**

#### Scene

```
Root Type: Node3D
Root Name: player

Post-Import Script: (비워둠)
```

#### Meshes

```
Ensure Tangents: On
Generate LODs: On (자동 LOD)
Create Shadow Meshes: On
Light Baking: Disabled

LOD:
  Normal Merge Angle: 60
  Normal Split Angle: 25
```

#### Materials

```
Location: Mesh
Storage: Built-In

Filter:
  [✓] Apply

Use Named Skins: On
```

#### Animation

```
Import:
  [✓] Animation

Optimizer:
  Enabled: On
  Max Linear Error: 0.05
  Max Angular Error: 0.01

Compression:
  Enabled: Off (품질 유지)

Import Tracks:
  [✓] Position
  [✓] Rotation
  [✓] Scale

FPS: 60

Import Rest as RESET: Off
```

#### Skeleton

```
[✓] Create Skeleton

Bone Map: (비워둠)
```

#### 3. Re-Import

**Import > Re-Import**

### 3. 씬 구조

Import 후 자동 생성:

```
player.glb
├── Skeleton3D
├── MeshInstance3D
│   └── Surface Material
└── AnimationPlayer
    ├── idle
    ├── walk
    ├── run
    └── jump
```

### 4. 재질 확인

**MeshInstance3D > Material:**

```
Material:
  - Albedo Texture: ✓
  - Normal Map: ✓
  - Roughness: ✓
  - Metallic: ✓

조정:
  - UV1 Scale: (1, 1)
  - Cull Mode: Back
```

## 최적화 및 테스트

### 퍼포먼스 체크

#### 폴리곤 수

```
Godot > Debug > Visible Information:
  - Primitive Count 확인
  - 목표: 60 FPS 유지
```

#### 텍스처 메모리

```
목표:
  - 캐릭터: 8-16 MB
  - 환경: 전체 50-100 MB
```

### 일반적인 문제 해결

#### 1. 재질이 핑크색

```
원인: 텍스처 경로 문제
해결:
  - 텍스처 파일 확인
  - Re-Import
  - Material 재설정
```

#### 2. 애니메이션 안 보임

```
원인: AnimationPlayer 트랙 없음
해결:
  - Blender에서 Export 설정 확인
  - "Export all Armature Actions" 체크
  - Re-Import
```

#### 3. 스케일 이상

```
원인: 단위 불일치
해결:
  - Blender: Apply Scale (Ctrl+A)
  - glTF Export: +Y Up 확인
```

#### 4. 회전 문제

```
원인: 좌표계 차이
해결:
  - Blender: +Y Up Export
  - Godot: Import 설정 확인
```

### 테스트 씬

**test_character.tscn:**

```
TestScene (Node3D)
├── Player (player.glb 인스턴스)
├── Camera3D
├── DirectionalLight3D
└── Ground (CSGBox3D)

스크립트:
  - 애니메이션 재생 테스트
  - 회전 테스트
  - 스케일 확인
```

```gdscript
extends Node3D

@onready var anim_player = $Player/AnimationPlayer

func _ready():
    # 애니메이션 리스트 출력
    for anim_name in anim_player.get_animation_list():
        print("Animation: ", anim_name)

    # Idle 재생
    anim_player.play("idle")

func _input(event):
    if event.is_action_pressed("ui_accept"):
        anim_player.play("walk")
    elif event.is_action_pressed("ui_cancel"):
        anim_player.play("idle")
```

## 베스트 프랙티스

### 1. 파일 명명 규칙

```
character_name_version.blend
character_name_version.glb

예:
  knight_player_v01.blend
  knight_player_v01.glb
```

### 2. 버전 관리

```
Git 사용:
  - .blend: LFS (Large File Storage)
  - .glb: 일반 추적
  - textures/: LFS
```

### 3. 반복 워크플로우

```
1. Blender 수정
2. Export (덮어쓰기)
3. Godot 자동 Re-Import (파일 감지)
4. 테스트
5. 반복
```

### 4. 협업

```
assets/
├── blender/
│   └── characters/
│       └── knight/
│           ├── knight.blend
│           └── textures/
└── godot/
    └── characters/
        └── knight/
            └── knight.glb (Export된 것만)
```

## 체크리스트

### Export 전

```
✓ 모델 폴리곤 수 확인
✓ UV 언래핑 완료
✓ 텍스처 베이킹 완료
✓ Rig 테스트
✓ 애니메이션 루프 확인
✓ Scale Apply (Ctrl+A)
✓ 파일명 확인
```

### Import 후

```
✓ 재질 정상 표시
✓ 애니메이션 재생
✓ 스케일 정확
✓ 회전 정상
✓ 충돌 형태 확인
✓ 퍼포먼스 테스트
```

## 요약

- ✅ Blender에서 게임 에셋 제작
- ✅ UV 언래핑 및 텍스처
- ✅ 리깅 및 애니메이션
- ✅ glTF Export 설정
- ✅ Godot Import 및 설정
- ✅ 문제 해결 및 최적화

완전한 Blender to Godot 파이프라인 완성!
