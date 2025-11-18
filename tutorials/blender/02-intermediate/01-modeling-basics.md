# 모델링 기초: 폴리곤 모델링

## 목차
1. [모델링 기초 개념](#모델링-기초-개념)
2. [Edit Mode 완벽 가이드](#edit-mode-완벽-가이드)
3. [기본 모델링 도구](#기본-모델링-도구)
4. [모디파이어 시스템](#모디파이어-시스템)
5. [실전 프로젝트](#실전-프로젝트)

## 모델링 기초 개념

### 폴리곤 모델링이란?

3D 오브젝트를 점(Vertex), 선(Edge), 면(Face)으로 구성

```
Vertex (버텍스)     Edge (엣지)        Face (페이스)
    •               •─────•            •─────•
                                       │     │
                                       •─────•
```

### 메시 구조

```
Quad (사각형)       Triangle (삼각형)   N-gon (다각형)
•─────•             •                   •─────•
│     │            ╱│╲                 ╱       ╲
•─────•           •──•                •    •    •
권장                게임용               피해야 함
```

## Edit Mode 완벽 가이드

### 모드 전환

```
Tab: Object Mode ↔ Edit Mode
Ctrl + Tab: 모드 파이 메뉴
```

### 선택 모드

#### 단축키
```
1: Vertex Select (버텍스 선택)
2: Edge Select (엣지 선택)
3: Face Select (페이스 선택)
```

#### 복합 선택
```
1 + 2: Vertex + Edge
2 + 3: Edge + Face
1 + 2 + 3: 모든 모드
```

### 선택 도구

#### 기본 선택
```
Left Click: 단일 선택
Shift + Click: 다중 선택
A: 전체 선택
Alt + A: 선택 해제
Ctrl + I: 선택 반전
```

#### 박스 선택 (B)
```
B: 박스 선택 모드
Left Drag: 선택 영역 지정
Right Click / Esc: 취소
```

#### 서클 선택 (C)
```
C: 서클 선택 모드
Mouse Wheel: 크기 조절
Left Click: 선택
Middle Click: 선택 해제
Right Click / Esc: 종료
```

#### 올가미 선택
```
Ctrl + RMB Drag: 자유형 선택 (폴리곤)
```

#### 루프 선택
```
Alt + Click: 엣지 루프 선택 (Edge Loop)
Alt + Shift + Click: 페이스 루프
```

### 고급 선택

#### Select Similar (유사 선택)
```
Shift + G: 유사 항목 선택
  - Normal: 노멀 방향
  - Coplanar: 동일 평면
  - Area: 면적
  - Perimeter: 둘레
  - Material: 재질
```

#### Select Linked
```
L: 마우스 아래 연결된 모든 요소
Ctrl + L: 선택된 요소와 연결된 모든 요소
```

## 기본 모델링 도구

### 1. Extrude (돌출)

가장 중요한 모델링 도구

```
E: Extrude
E > S: 돌출 후 크기 조절
E > X/Y/Z: 특정 축으로 돌출

Alt + E: Extrude 메뉴
  - Extrude Faces Along Normals
  - Extrude Individual Faces
  - Extrude to Cursor
```

#### 실습
```
1. 큐브 생성 (Shift + A > Mesh > Cube)
2. Edit Mode (Tab)
3. Face Select (3)
4. 상단 면 선택
5. E > Z > 2: Z축으로 2 유닛 돌출
```

### 2. Inset (인셋)

면을 안쪽으로 축소

```
I: Inset
I > O: Outset (바깥쪽)

마우스 이동: 크기 조절
Ctrl: Depth (깊이)
B: Boundary (경계)
```

#### 실습: 창문 만들기
```
1. 면 선택
2. I: Inset (안쪽으로 축소)
3. E > S > 0.9: 돌출 후 약간 축소
4. Delete > Faces: 면 삭제
```

### 3. Loop Cut (루프 컷)

엣지 루프 추가

```
Ctrl + R: Loop Cut
마우스 휠: 컷 개수 조절
Left Click: 확정
Right Click: 중앙에 배치
```

#### 실습
```
1. Cube 선택
2. Edit Mode
3. Ctrl + R: Loop Cut
4. 엣지 위에 마우스
5. Wheel Up: 컷 개수 증가
6. Click: 배치
7. G: 위치 조정
```

### 4. Bevel (베벨)

모서리 따기 (부드럽게)

```
Ctrl + B: Bevel
마우스 휠: 세그먼트 수
S: Spread
P: Profile Shape

Shift + Ctrl + B: Vertex Bevel (버텍스 베벨)
```

#### 실습
```
1. Cube의 엣지 선택 (Alt + Click)
2. Ctrl + B: Bevel
3. Wheel Up (2~3번): 세그먼트 증가
4. 마우스 이동: 크기 조절
```

### 5. Knife Tool (나이프)

자유롭게 컷 추가

```
K: Knife Tool
C: Constrain to Angle (각도 제약)
E: New Cut
Enter: 확정
Esc: 취소
```

#### 실습
```
1. Face Select
2. K: Knife
3. Click: 시작점
4. Click: 끝점
5. Enter: 확정
```

### 6. Merge (병합)

버텍스 합치기

```
Alt + M: Merge Menu
  - At Center: 중심으로
  - At Cursor: 커서 위치로
  - At First: 첫 선택으로
  - At Last: 마지막 선택으로
  - By Distance: 거리 기준
```

#### 실습
```
1. 2개의 버텍스 선택
2. Alt + M > At Center
```

### 7. Fill (채우기)

빈 공간을 면으로 채우기

```
F: Fill
  - 2 버텍스: 엣지 생성
  - 3+ 버텍스: 면 생성
  - 엣지 루프: Grid Fill

Alt + F: Beauty Fill (삼각형을 quad로)
```

### 8. Subdivide (세분화)

면 분할

```
Right Click > Subdivide
Smoothness: 부드럽기 조절
Cuts: 분할 횟수
```

## 모디파이어 시스템

### Modifier 추가

**Properties > Modifiers (렌치 아이콘)**

### 주요 모디파이어

#### 1. Subdivision Surface (세분화)

메시를 부드럽게 만듦

```
Ctrl + 1/2/3: 레벨 1/2/3 세분화 추가

Viewport: 뷰포트에서 보이는 레벨
Render: 렌더시 적용 레벨
```

**사용법:**
```
1. 오브젝트 선택
2. Add Modifier > Subdivision Surface
3. Levels Viewport: 2
4. Levels Render: 3
```

#### 2. Mirror (미러)

대칭 모델링

```
X/Y/Z Axis: 미러 축
Clipping: 중앙 버텍스 병합
Merge: 중복 버텍스 병합
```

**실습: 대칭 캐릭터 모델링**
```
1. Cube 생성
2. Edit Mode > Face Select
3. 오른쪽 절반 선택 (B > Box Select)
4. Delete > Faces
5. Object Mode
6. Add Modifier > Mirror
7. Axis: X
8. Clipping: On
9. Edit Mode에서 한쪽만 편집
```

#### 3. Array (배열)

오브젝트 복제

```
Count: 개수
Relative Offset: 상대 오프셋
Constant Offset: 고정 오프셋
```

**실습: 계단 만들기**
```
1. Cube 생성
2. S > Z > 0.2: 얇게
3. Add Modifier > Array
4. Count: 10
5. Relative Offset X: 1.1
6. Relative Offset Z: 0.2
```

#### 4. Solidify (솔리디파이)

두께 추가

```
Thickness: 두께
Offset: 두께 방향 (안/밖)
Even Thickness: 균일한 두께
```

**실습: 컵 만들기**
```
1. Cylinder 생성
2. Edit Mode
3. Face Select > 상단 면 선택
4. Delete > Faces
5. Object Mode
6. Add Modifier > Solidify
7. Thickness: 0.05
```

#### 5. Bevel (베벨 모디파이어)

```
Width: 베벨 폭
Segments: 세그먼트 수
Limit Method:
  - None: 모든 엣지
  - Angle: 각도 기준
  - Weight: 가중치 기준
```

### 모디파이어 순서

모디파이어는 위에서 아래로 순서대로 적용됨

```
올바른 순서 예:
1. Mirror
2. Subdivision Surface
3. Solidify

드래그로 순서 변경 가능
```

### 모디파이어 적용

```
Apply: 모디파이어 적용 (되돌릴 수 없음)
Duplicate: 복제
Remove: 제거
```

## 실전 프로젝트

### 프로젝트 1: 간단한 테이블

```gdscript
1. 새 파일 (Ctrl + N)

2. 상판 만들기
   - Cube 생성
   - S > Z > 0.1: 얇게
   - S > X > 1.5, S > Y > 1.2: 크기 조절
   - G > Z > 1: 위로 이동

3. 다리 만들기
   - Shift + A > Mesh > Cube
   - S > 0.05: 작게
   - S > Z > 5: 길게
   - G > X > 0.6, G > Y > 0.5: 위치 조정

4. Array로 복제
   - Add Modifier > Array
   - Count: 2
   - Relative Offset X: -1.2, Y: 0, Z: 0
   - Apply
   - 다시 Array
   - Count: 2
   - Relative Offset X: 0, Y: -1, Z: 0
   - Apply

5. 부모 설정
   - 모든 다리 선택 > 상판 선택
   - Ctrl + P > Object (Keep Transform)
```

### 프로젝트 2: 심플 의자

```
1. 좌석
   - Cube: S > Z > 0.1
   - S > X/Y > 0.8
   - G > Z > 0.5

2. 등받이
   - Shift + D: 좌석 복제
   - R > Y > 90: 회전
   - G > Z/Y: 위치 조정
   - S > Z > 1.5: 높이

3. 다리 (테이블과 유사)

4. 베벨 추가
   - 모든 파트 선택
   - Ctrl + B: 모서리 베벨

5. Subdivision Surface
   - 각 파트에 Subsurf 모디파이어
```

### 프로젝트 3: 머그컵

```
1. Cylinder 생성
   - S: 적당한 크기
   - S > Z > 1.5: 높이

2. Edit Mode
   - Face Select (3)
   - 상단 면 선택 (클릭)
   - Delete > Faces

3. Solidify
   - Object Mode
   - Add Modifier > Solidify
   - Thickness: 0.05

4. 손잡이
   - Shift + A > Mesh > Torus
   - S: 크기 조절
   - R > Y > 90: 회전
   - Edit Mode
   - 절반 선택 (B)
   - Delete > Vertices
   - G: 컵 옆에 배치

5. 디테일
   - Subsurf 추가 (레벨 2)
   - Bevel 모디파이어
```

## 모델링 베스트 프랙티스

### 1. Quad Topology (사각형 위상)
- 삼각형 최소화
- N-gon 피하기
- 균일한 폴리곤 크기

### 2. Edge Flow (엣지 흐름)
- 자연스러운 엣지 루프
- 형태를 따라 흐르는 엣지

### 3. Non-Destructive Workflow
- 모디파이어 활용
- 원본 보존
- 나중에 수정 가능하게

### 4. 적절한 폴리곤 수
- 게임: Low-poly (최적화)
- 영화: High-poly (디테일)
- 필요한 만큼만

### 5. Clean Mesh
- 중복 버텍스 제거: Mesh > Clean Up > Merge by Distance
- 노멀 재계산: Mesh > Normals > Recalculate Outside (Shift + N)

## 다음 단계

모델링 기초를 마스터했다면:
- 고급 모델링 기법
- 하드 서페이스 모델링
- 캐릭터 모델링
- UV 언래핑

## 요약

- ✅ Edit Mode 완벽 이해
- ✅ 기본 모델링 도구 습득
- ✅ 모디파이어 시스템 활용
- ✅ 실전 프로젝트 완성

폴리곤 모델링 기초를 완성했습니다!
