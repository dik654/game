# 애니메이션 기초

## 목차
1. [애니메이션 시스템 개요](#애니메이션-시스템-개요)
2. [키프레임 애니메이션](#키프레임-애니메이션)
3. [타임라인과 도프시트](#타임라인과-도프시트)
4. [그래프 에디터](#그래프-에디터)
5. [NLA 에디터](#nla-에디터)

## 애니메이션 시스템 개요

### Animation 작업공간

**Topbar > Animation**

```
┌──────────────────────────────────────┐
│   3D Viewport                        │
├──────────────────────────────────────┤
│   Dope Sheet / Graph Editor          │
├──────────────────────────────────────┤
│   Timeline                           │
└──────────────────────────────────────┘
```

### 프레임 레이트

**Scene Properties > Frame Rate**
```
24 fps: 영화
30 fps: TV
60 fps: 게임
```

## 키프레임 애니메이션

### 기본 워크플로우

#### 1. 오브젝트 선택

#### 2. 키프레임 삽입

```
I 키: Insert Keyframe 메뉴
  - Location: 위치
  - Rotation: 회전
  - Scale: 크기
  - LocRot: 위치 + 회전
  - LocRotScale: 전체
```

#### 3. 타임라인 이동

```
← →: 프레임 이동
Shift + ←→: 10프레임 점프
↑ ↓: 다음/이전 키프레임
Home/End: 처음/마지막 프레임
```

#### 4. 애니메이션 재생

```
Space: 재생/정지
Shift + Space: 역재생
```

### 실습: 공 튀기기

```
1. Sphere 추가

2. Frame 1에서:
   - 위치: (0, 5, 0)
   - I > Location

3. Frame 20에서:
   - 위치: (0, 0, 0)
   - I > Location

4. Frame 40에서:
   - 위치: (0, 3, 0)
   - I > Location

5. Frame 60에서:
   - 위치: (0, 0, 0)
   - I > Location

6. Space로 재생
```

### 보간(Interpolation)

키프레임 간 부드러운 전환

#### 타입

**T 키 (선택한 키프레임):**
- **Constant**: 단계적 (즉시 변경)
- **Linear**: 선형 (일정 속도)
- **Bezier**: 곡선 (부드러움, 기본)

### 이징(Easing)

**Graph Editor에서:**
```
Shift + E: Easing 메뉴
  - Ease In: 서서히 시작
  - Ease Out: 서서히 종료
  - Ease In-Out: 양쪽 부드럽게
```

## 타임라인과 도프시트

### Timeline (하단)

기본 재생 컨트롤

```
시작/끝 프레임 설정
재생 헤드 이동
키프레임 마커
```

### Dope Sheet

키프레임 전체 뷰

#### 주요 기능

**키프레임 편집:**
```
G: 이동
S: 스케일 (타이밍 조정)
Shift + D: 복제
X: 삭제
```

**Marker 추가:**
```
M: 마커 추가
Shift + M: 마커 이름 변경
Ctrl + M: 카메라에 마커 바인딩
```

## 그래프 에디터

### 개요

F-Curve (함수 곡선) 편집

```
┌────────────────────────────────────┐
│  Y (값)                            │
│   │    ╱─╲                         │
│   │   ╱   ╲                        │
│   │  ╱     ╲                       │
│   │ ╱       ╲                      │
│   └────────────────→ X (시간)      │
└────────────────────────────────────┘
```

### 핸들 조정

**V 키: Handle Type**
```
- Vector: 꺾인 선
- Aligned: 정렬된 곡선
- Free: 자유 곡선
- Auto: 자동 (권장)
```

### 모디파이어

**Modifiers > Add Modifier**

#### Noise (노이즈)
```
카메라 흔들림
자연스러운 움직임
```

#### Cycles (반복)
```
Before: 시작 전 반복
After: 끝 후 반복
Repeat: 단순 반복
Repeat with Offset: 오프셋 반복
```

## NLA 에디터

### 개요

Non-Linear Animation
여러 애니메이션 조합

### 사용법

#### 1. 애니메이션을 Action으로 변환

**Dope Sheet > Action Editor**
```
Action 이름 지정
Push Down (↓ 아이콘)
NLA Track 생성
```

#### 2. NLA Strip 편집

```
G: 이동
S: 스케일 (재생 속도)
Ctrl + T: Trim (자르기)
Shift + D: 복제
```

#### 3. Blend 모드

```
Strip Properties:
  - Replace: 교체
  - Add: 추가
  - Subtract: 빼기
  - Multiply: 곱하기
```

## 게임용 애니메이션

### 원칙

1. **루프 가능**: 시작 = 끝
2. **Root Motion**: 제자리 또는 루트 본 이동
3. **프레임 레이트**: 60fps 권장
4. **최적화**: 불필요한 키 제거

### 실습: 걷기 사이클

```
8프레임 걷기 사이클:

Frame 1: 발 전체 착지 (왼발)
Frame 3: 중간 자세
Frame 5: 발 전체 착지 (오른발)
Frame 7: 중간 자세
Frame 9: Frame 1과 동일 (루프)

각 포즈:
  - 위치
  - 팔 스윙
  - 머리 바운스
```

### Export 설정

**File > Export > FBX**

```
Armature:
  [✓] Add Leaf Bones

Animation:
  [✓] Bake Animation
  Simplify: 0.1

  [✓] NLA Strips
  또는
  [✓] All Actions
```

## 요약

- ✅ 키프레임 애니메이션
- ✅ 타임라인 사용
- ✅ 그래프 에디터
- ✅ NLA 시스템
- ✅ 게임용 애니메이션

애니메이션 기초 완성!
