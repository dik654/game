# 리깅 기초: 캐릭터에 뼈대 넣기

## 목차
1. [리깅이란?](#리깅이란)
2. [Armature 생성](#armature-생성)
3. [본(Bone) 편집](#본bone-편집)
4. [스키닝(Skinning)](#스키닝skinning)
5. [Rigify 자동 리깅](#rigify-자동-리깅)

## 리깅이란?

### 개념
3D 모델에 뼈대(Skeleton)를 넣어 애니메이션 가능하게 만드는 과정

```
3D 모델     Rig(뼈대)      애니메이션
  ┌─┐         ├┤             ╱
  │ │    →    ││      →     ╱
  │ │         ││           └─
  └─┘         ││
```

### 용어

- **Armature**: 뼈대 오브젝트
- **Bone**: 개별 뼈
- **Joint**: 관절 (본 연결점)
- **Weight**: 버텍스가 본에 영향받는 정도
- **IK**: Inverse Kinematics (역운동학)

## Armature 생성

### 1. Armature 추가

```
Shift + A > Armature > Single Bone
```

### 2. Edit Mode 진입

```
Tab (Armature 선택 시)
```

### Bone 구조

```
    Tip (머리)
      ●
      │
      │  Body (몸통)
      │
      ●
    Tail (꼬리)
```

## 본(Bone) 편집

### Edit Mode 도구

#### 본 추가

```
Shift + A: Add Bone
E (Bone 선택): Extrude (돌출)
```

#### 본 선택

```
Click: Tip/Tail/Body 선택
Shift + Click: 다중 선택
A: 전체 선택
```

#### 본 이동/회전

```
G: 이동
R: 회전
S: 스케일

G/R > X/Y/Z: 축 제한
```

#### 부모 설정

```
선택: 자식 본 → 부모 본
Ctrl + P: Make Parent
  - Connected: 연결됨
  - Keep Offset: 오프셋 유지
```

#### 대칭 편집

```
Armature 옵션:
  X-Axis Mirror: On

이름 규칙:
  왼쪽: .L (예: arm.L)
  오른쪽: .R (예: arm.R)
```

### 실습: 간단한 팔 리그

```
1. Single Bone 추가

2. Edit Mode (Tab)

3. 상완(Upper Arm):
   - 이름: upper_arm.L
   - 길이 조정

4. 하완(Forearm):
   - upper_arm.L 선택
   - E: Extrude
   - 이름: forearm.L

5. 손(Hand):
   - forearm.L 선택
   - E: Extrude
   - 이름: hand.L

6. 미러:
   - 전체 선택 (A)
   - Armature > Symmetrize

7. Object Mode
```

## 휴머노이드 리그

### 기본 구조

```
Root
├── Spine
│   ├── Spine1
│   ├── Spine2
│   └── Neck
│       └── Head
├── Shoulder.L
│   └── Upper_Arm.L
│       └── Forearm.L
│           └── Hand.L
├── Shoulder.R
│   └── Upper_Arm.R
│       └── Forearm.R
│           └── Hand.R
├── Upper_Leg.L
│   └── Lower_Leg.L
│       └── Foot.L
└── Upper_Leg.R
    └── Lower_Leg.R
        └── Foot.R
```

### 본 배치 가이드라인

#### 위치
- **관절 위치**에 배치
- 메시 중앙 관통

#### 개수
- **최소한**: 움직임에 필요한 만큼
- **게임**: 적을수록 좋음 (성능)
- **영화**: 디테일 중시

#### 이름 규칙
```
부위.위치
예:
  upper_arm.L
  upper_arm.R
  spine_01
```

## 스키닝(Skinning)

### Weight Painting

메시 버텍스가 본에 영향받는 정도

#### 1. 자동 가중치

```
1. Object Mode
2. 메시 선택
3. Shift + Armature 선택
4. Ctrl + P > Automatic Weights
```

#### 2. Weight Paint Mode

```
메시 선택 > Ctrl + Tab > Weight Paint

색상:
  빨강(1.0): 100% 영향
  노랑(0.5): 50% 영향
  파랑(0.0): 0% 영향
```

#### 3. Weight 편집

```
브러시:
  - Draw: 그리기 (가중치 추가)
  - Blur: 블러 (부드럽게)
  - Smooth: 평활화

Weight: 0.0 ~ 1.0
Strength: 브러시 강도
```

### Vertex Groups

**Object Data Properties > Vertex Groups**

각 본마다 Vertex Group 생성

```
Assign: 선택한 버텍스에 가중치 할당
Remove: 제거
Select: 그룹 버텍스 선택
Deselect: 선택 해제
```

## Pose Mode

애니메이션 포즈 작업

### Pose Mode 진입

```
Armature 선택 > Ctrl + Tab
또는 모드 드롭다운 > Pose Mode
```

### 본 조작

```
R: 회전 (주로 사용)
G: 이동
S: 스케일

I: 키프레임 삽입
```

### 제약(Constraints)

**Bone Constraints**

#### IK (Inverse Kinematics)

```
1. 타겟 본 생성 (예: hand_IK.L)

2. 제어할 본 선택 (예: forearm.L)

3. Bone Constraints > Add Constraint > IK

4. Target: Armature
   Bone: hand_IK.L
   Chain Length: 2 (상완 + 하완)

5. Pose Mode에서 hand_IK.L 이동
   → 팔 자동 굽힘!
```

#### Copy Rotation

```
한 본이 다른 본의 회전 따라가기

예: 눈이 타겟을 따라봄
```

## Rigify 자동 리깅

### Rigify 활성화

**Edit > Preferences > Add-ons**
```
검색: Rigify
[✓] Rigging: Rigify
```

### 사용법

#### 1. Rigify 메타릭 추가

```
Shift + A > Armature > Basic > Human (Meta-Rig)
```

#### 2. 캐릭터에 맞게 조정

```
Edit Mode:
  본 위치 및 크기 조정
  캐릭터 형태에 맞춤
```

#### 3. 리그 생성

```
Object Mode
Armature Properties > Rigify Buttons
Generate Rig 클릭
```

#### 4. 메시 연결

```
메시 선택 > Generated Rig 선택
Ctrl + P > Automatic Weights
```

### Rigify 컨트롤

생성된 리그는 3개 레이어:

```
1. 제어 본 (파랑/초록)
   - 애니메이터용
   - IK/FK 스위치

2. 메커니즘 본 (빨강)
   - 내부 메커니즘
   - 숨김

3. 변형 본 (노랑)
   - 실제 메시 변형
   - 숨김
```

## 게임 엔진용 리그

### 최적화

#### 본 개수 제한
```
모바일: ~30개
PC: ~75개
하이엔드: 제한 없음
```

#### 불필요한 본 제거
- 페이스 리그 (LOD)
- 손가락 (옵션)
- 보조 본

### Export 설정

**glTF Export:**

```
Include:
  [✓] Selected Objects

Transform:
  +Y Up

Data:
  [✓] Apply Modifiers
  [✓] UVs
  [✓] Normals
  [✓] Skinning

Animation:
  [✓] Export Deformation Bones Only
```

## 실전 팁

### 1. T-Pose로 리깅
- 팔을 수평으로
- 다리 약간 벌림
- 대칭 작업 용이

### 2. Weight Painting 순서
1. 자동 가중치로 시작
2. 관절 부분 수동 조정
3. Smooth로 자연스럽게

### 3. 테스트
- 극단적인 포즈 테스트
- 관절 꺾임 확인
- 메시 뚫림 확인

## 요약

- ✅ Armature 생성
- ✅ Bone 편집 및 부모 설정
- ✅ Weight Painting (스키닝)
- ✅ IK 제약
- ✅ Rigify 자동 리깅
- ✅ 게임 엔진 최적화

리깅 기초 완성!
