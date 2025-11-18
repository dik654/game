# Blender 인터페이스와 네비게이션

## 목차
1. [인터페이스 개요](#인터페이스-개요)
2. [3D 뷰포트 네비게이션](#3d-뷰포트-네비게이션)
3. [에디터 타입](#에디터-타입)
4. [작업 공간](#작업-공간)
5. [필수 단축키](#필수-단축키)

## 인터페이스 개요

### 메인 화면 구조

```
┌─────────────────────────────────────────────────┐
│  Topbar (상단바)                                 │
├─────────┬───────────────────────────┬───────────┤
│         │                           │           │
│Outliner │   3D Viewport             │Properties │
│(아웃라  │   (3D 뷰포트)               │(속성 패널) │
│이너)    │                           │           │
│         │                           │           │
├─────────┴───────────────────────────┴───────────┤
│  Timeline (타임라인)                             │
└─────────────────────────────────────────────────┘
```

### Topbar (상단바)

#### 왼쪽 섹션
- **Blender 아이콘**: 스플래시 화면
- **File**: 파일 작업
- **Edit**: 편집 및 환경설정
- **Render**: 렌더링
- **Window**: 창 관리
- **Help**: 도움말

#### 중앙 섹션
- **작업 공간 탭**: Modeling, Sculpting, Shading 등

#### 오른쪽 섹션
- **Scenes**: 씬 선택
- **View Layers**: 뷰 레이어
- **버전 정보**

## 3D 뷰포트 네비게이션

### 기본 네비게이션 (마우스)

#### 뷰 회전 (Rotate View)
**마우스 가운데 버튼 드래그** (MMB)
- 3D 공간에서 뷰를 회전
- 선택된 오브젝트 중심으로 회전

#### 뷰 팬 (Pan View)
**Shift + MMB 드래그**
- 뷰를 좌우/상하로 이동

#### 뷰 줌 (Zoom View)
**마우스 휠**
- 위로: 줌 인
- 아래로: 줌 아웃

**Ctrl + MMB 드래그** (대체)
- 위: 줌 인
- 아래: 줌 아웃

### 숫자 키패드 뷰

**정면/측면/상단 뷰**
- `Numpad 1`: Front (정면)
- `Numpad 3`: Right (우측)
- `Numpad 7`: Top (상단)
- `Numpad 9`: Bottom (하단, 카메라 반전)

**반대편 뷰**
- `Ctrl + Numpad 1`: Back (후면)
- `Ctrl + Numpad 3`: Left (좌측)
- `Ctrl + Numpad 7`: Bottom (하단)

**카메라 뷰**
- `Numpad 0`: 카메라 뷰 토글

**뷰 전환**
- `Numpad .` (Period): 선택한 오브젝트로 줌
- `Home`: 모든 오브젝트 보기

### 키보드 네비게이션 (숫자 키패드 없이)

**Emulate Numpad 활성화 필요**
Edit > Preferences > Input > Emulate Numpad

- `1`, `3`, `7`: 정면, 우측, 상단
- `Ctrl + 1/3/7`: 후면, 좌측, 하단
- `0`: 카메라 뷰

### 뷰 컨트롤 Gizmo

**우측 상단 Gizmo** (뷰 큐브)
- 축 클릭: 해당 방향 뷰로 전환
- 모서리 클릭: 등각 뷰
- 카메라 아이콘: 카메라 뷰

### 뷰포트 셰이딩

**상단 우측 4개 아이콘** (또는 `Z` 키)

1. **Wireframe** (`Z` > 1)
   - 와이어프레임만 표시
   - 모든 엣지 보임

2. **Solid** (`Z` > 2)
   - 솔리드 셰이딩
   - 기본 작업 모드

3. **Material Preview** (`Z` > 3)
   - 재질 미리보기
   - HDRI 라이팅

4. **Rendered** (`Z` > 4)
   - 실시간 렌더 미리보기
   - Eevee 또는 Cycles

### 뷰포트 오버레이

**상단 우측 Overlay 아이콘**
- **Grid**: 그리드 표시
- **Floor**: 바닥 평면
- **Axes**: 축 표시
- **Relationship Lines**: 부모-자식 관계선
- **Wireframe**: 와이어프레임 오버레이

## 에디터 타입

### 주요 에디터

#### 3D Viewport (3D 뷰포트)
- 3D 씬 편집
- 모델링, 조각, 애니메이션

#### Shader Editor (셰이더 에디터)
- 재질 및 노드 편집
- 텍스처 작업

#### UV Editor (UV 에디터)
- UV 맵 편집
- 텍스처 언랩

#### Compositor (컴포지터)
- 후처리 효과
- 렌더 레이어 합성

#### Geometry Nodes (지오메트리 노드)
- 절차적 모델링
- 노드 기반 지오메트리

#### Video Sequencer (비디오 시퀀서)
- 비디오 편집
- 컷, 이펙트, 오디오

#### Text Editor (텍스트 에디터)
- Python 스크립트
- 로그 확인

#### Outliner (아웃라이너)
- 씬 계층 구조
- 오브젝트 관리

#### Properties (속성 패널)
- 오브젝트 속성
- 렌더 설정
- 월드, 씬 설정

#### Timeline (타임라인)
- 애니메이션 타임라인
- 키프레임 표시

### 에디터 분할 및 병합

#### 에디터 분할
1. 에디터 모서리에 마우스 커서
2. 십자가 아이콘 표시
3. 클릭 후 드래그
4. 수직 또는 수평 분할

#### 에디터 병합
1. 에디터 모서리 클릭
2. 인접한 에디터로 드래그
3. 화살표 방향으로 병합 확인

#### 에디터 타입 변경
- 좌측 상단 아이콘 클릭
- 에디터 타입 목록에서 선택

```
┌─────────────┐
│ ≡ (에디터)  │
├─────────────┤
│ 3D Viewport │
│ Shader Editor│
│ UV Editor   │
│ ...         │
└─────────────┘
```

## 작업 공간

### 기본 작업 공간

Topbar에 탭으로 표시:

#### Modeling (모델링)
- 3D Viewport (중앙)
- Outliner (우측 상단)
- Properties (우측 하단)

#### Sculpting (스컬팅)
- 3D Viewport (전체)
- 스컬팅 도구
- 브러시 설정

#### Shading (셰이딩)
- 3D Viewport (상단)
- Shader Editor (하단)

#### UV Editing (UV 편집)
- UV Editor (좌측)
- 3D Viewport (우측)

#### Texture Paint (텍스처 페인팅)
- 3D Viewport (텍스처 페인트 모드)
- 이미지 에디터

#### Geometry Nodes (지오메트리 노드)
- 3D Viewport (상단)
- Geometry Nodes Editor (하단)

#### Rendering (렌더링)
- 3D Viewport
- Render 속성
- Dope Sheet

#### Animation (애니메이션)
- 3D Viewport (상단)
- Dope Sheet (하단)
- Timeline

#### Compositing (컴포지팅)
- Compositor (중앙)
- 노드 편집

### 커스텀 작업 공간

#### 생성
1. 작업 공간 탭에서 `+` 클릭
2. 이름 입력
3. 레이아웃 커스터마이징

#### 삭제
1. 작업 공간 탭 우클릭
2. "Delete Workspace" 선택

## 필수 단축키

### 선택

```
Left Click: 선택
Shift + Click: 다중 선택
A: 전체 선택
Alt + A: 선택 해제
Ctrl + I: 선택 반전
B: 박스 선택
C: 서클 선택
```

### 변환 (Transform)

```
G: 이동 (Grab/Move)
R: 회전 (Rotate)
S: 크기 조절 (Scale)

축 고정:
G > X: X축으로만 이동
G > Y: Y축으로만 이동
G > Z: Z축으로만 이동

G > Shift + X: X축 제외하고 이동 (YZ 평면)

숫자 입력:
G > 2 > Enter: 2 유닛 이동
R > 90 > Enter: 90도 회전
S > 0.5 > Enter: 50% 크기
```

### 오브젝트 작업

```
Tab: Edit Mode ↔ Object Mode
Ctrl + Tab: 모드 파이 메뉴

Delete / X: 삭제
D: 복제 (Duplicate)
Alt + D: 링크 복제
H: 숨기기
Alt + H: 모두 보이기
Shift + H: 선택한 것만 보이기

Ctrl + A: 적용 (Apply)
  - Location: 위치 적용
  - Rotation: 회전 적용
  - Scale: 크기 적용
```

### 뷰 및 카메라

```
Numpad 1/3/7: Front/Right/Top 뷰
Ctrl + Numpad 1/3/7: 반대 뷰
Numpad 0: 카메라 뷰
Numpad .: 선택한 오브젝트로 줌
Home: 전체 보기

Z: 셰이딩 모드 파이 메뉴
Alt + Z: X-Ray 모드 토글
/ (슬래시): 로컬 뷰 (선택한 것만 보기)
```

### 편집 모드 (Edit Mode)

```
1: 버텍스 선택 모드
2: 엣지 선택 모드
3: 페이스 선택 모드

E: Extrude (돌출)
I: Inset (면 안쪽으로 축소)
Ctrl + R: Loop Cut (루프 컷)
K: Knife Tool (나이프)
Ctrl + B: Bevel (베벨)

F: 면 생성
Alt + M: Merge (병합)
P: Separate (분리)
Ctrl + J: Join (결합)
```

### 기타 필수 단축키

```
Ctrl + Z: 실행 취소
Ctrl + Shift + Z: 다시 실행
Ctrl + S: 저장
Ctrl + O: 열기
Ctrl + N: 새 파일

Spacebar: 재생/정지 (애니메이션)
  또는 도구 검색 (설정에 따라)

Shift + A: 추가 (Add) 메뉴
N: 사이드바 토글
T: 툴바 토글

F3: 검색 메뉴 (모든 명령어)
```

### 단축키 커스터마이징

**Edit > Preferences > Keymap**
- 기본 키맵 변경
- 커스텀 단축키 설정
- 프리셋: Blender, Industry Compatible 등

## 마우스 & 선택 방식

### 선택 방식 설정

**Edit > Preferences > Keymap > Select With**

#### Left (왼쪽 클릭 선택)
- 일반적인 소프트웨어와 동일
- 초보자 추천

#### Right (오른쪽 클릭 선택)
- Blender 전통 방식
- 숙련자 선호

### 3버튼 마우스

Blender는 3버튼 마우스 권장:
- **LMB** (Left): 선택 또는 배치
- **RMB** (Right): 컨텍스트 메뉴
- **MMB** (Middle): 뷰 네비게이션

**2버튼 마우스 사용자:**
Edit > Preferences > Input > Emulate 3 Button Mouse
- `Alt + LMB`: MMB 대체

## 유용한 팁

### 1. Pie Menu (파이 메뉴)
많은 단축키가 파이 메뉴를 엽니다:
- `Z`: 셰이딩 모드
- `Tab`: 모드 전환
- `.` (Period): Pivot Point
- `,` (Comma): Orientation

### 2. Quick Favorites (즐겨찾기)
**우클릭 > Add to Quick Favorites**
`Q` 키로 빠른 접근

### 3. Search (검색)
**F3**: 모든 명령어 검색
- 단축키를 모를 때 유용
- 명령어 이름으로 찾기

### 4. 툴팁
마우스를 올리면 툴팁 표시:
- 단축키 표시
- Python API 정보 (활성화 시)

### 5. Context Menu (컨텍스트 메뉴)
**우클릭**: 상황별 메뉴
- 오브젝트, 버텍스, 엣지, 페이스 등에 따라 다름

## 다음 단계

인터페이스를 이해했다면:
- 기본 모델링 시작
- 오브젝트 추가 및 편집
- 재질 및 라이팅 기초

## 요약

- ✅ 인터페이스 구조 이해
- ✅ 3D 뷰포트 네비게이션
- ✅ 에디터 타입 및 관리
- ✅ 작업 공간 활용
- ✅ 필수 단축키 습득

Blender 인터페이스를 마스터했습니다!
