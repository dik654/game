# Godot UI 시스템 완전 가이드

## 목차
1. [UI 시스템 기초](#ui-시스템-기초)
2. [Control 노드 완벽 이해](#control-노드-완벽-이해)
3. [레이아웃 시스템](#레이아웃-시스템)
4. [모든 UI 노드 상세 설명](#모든-ui-노드-상세-설명)
5. [테마 시스템](#테마-시스템)
6. [반응형 UI 만들기](#반응형-ui-만들기)
7. [UI 애니메이션](#ui-애니메이션)
8. [실전 UI 프로젝트](#실전-ui-프로젝트)

## UI 시스템 기초

### UI와 게임의 차이

**3D/2D 게임 노드:**
- Node2D, Node3D 기반
- 월드 좌표계 (미터, 유닛)
- 카메라에 따라 위치 변경

**UI 노드:**
- Control 기반
- 화면 픽셀 좌표계
- 항상 화면에 고정

### CanvasLayer

UI를 다른 레이어에 배치

#### 생성 방법
```
1. 씬에서 우클릭 또는 상단 + 아이콘
2. "Add Child Node" 클릭 (Ctrl + A)
3. 검색창에 "CanvasLayer" 입력
4. CanvasLayer 선택
5. "Create" 버튼 클릭
```

#### 속성 설명
**Inspector > CanvasLayer:**

**Layer:**
```
값: -128 ~ 128
기본값: 1

작동 방식:
- 숫자가 클수록 위에 그려짐
- Layer 1: 게임 위 UI
- Layer 2: UI 위 팝업
- Layer -1: 게임 뒤 배경
```

**Offset:**
```
X, Y: 전체 레이어 이동
예: (10, 20) = 오른쪽 10px, 아래 20px
```

**Rotation:**
```
Degrees: 레이어 회전 (도)
예: 45 = 45도 회전
```

**Scale:**
```
X, Y: 레이어 전체 크기
예: (2, 2) = 2배 확대
예: (0.5, 0.5) = 절반 축소
```

**Follow Viewport:**
```
Enabled: On/Off
Off: 카메라 움직여도 고정 (일반 UI)
On: 카메라 따라 이동 (월드 UI)

Scale: 뷰포트 크기에 따라 스케일 조정
```

## Control 노드 완벽 이해

### Control 노드란?

모든 UI 요소의 기본 클래스

```
Control (기본)
├── Button (버튼)
├── Label (텍스트)
├── Panel (배경 패널)
├── Container (레이아웃)
└── ... (기타 모든 UI)
```

### Control 생성

```
씬에서 단계별:
1. CanvasLayer 노드 선택
2. + 버튼 또는 Ctrl + A
3. "Control" 검색
4. Control 선택
5. Create 클릭

결과:
CanvasLayer
└── Control
```

### Layout 속성 (매우 중요!)

**Inspector > Control > Layout:**

#### Anchors (앵커)

화면 크기가 변해도 위치 유지하는 기준점

```
┌─────────────────┐
│ 0,0      1,0    │  ← 화면 좌표 (0~1)
│                 │
│      0.5,0.5    │  ← 중앙
│                 │
│ 0,1      1,1    │
└─────────────────┘
```

**Anchor Preset (프리셋 버튼):**

Inspector 상단의 앵커 아이콘 클릭 시 메뉴:

```
Top Left (왼쪽 위)
  - Anchor Left: 0
  - Anchor Top: 0
  - Anchor Right: 0
  - Anchor Bottom: 0

Top Right (오른쪽 위)
  - Anchor Left: 1
  - Anchor Top: 0
  - Anchor Right: 1
  - Anchor Bottom: 0

Bottom Left (왼쪽 아래)
  - Anchor Left: 0
  - Anchor Top: 1
  - Anchor Right: 0
  - Anchor Bottom: 1

Bottom Right (오른쪽 아래)
  - Anchor Left: 1
  - Anchor Top: 1
  - Anchor Right: 1
  - Anchor Bottom: 1

Center (중앙)
  - Anchor Left: 0.5
  - Anchor Top: 0.5
  - Anchor Right: 0.5
  - Anchor Bottom: 0.5

Left Wide (왼쪽 전체)
  - Anchor Left: 0
  - Anchor Top: 0
  - Anchor Right: 0
  - Anchor Bottom: 1

Top Wide (위쪽 전체)
  - Anchor Left: 0
  - Anchor Top: 0
  - Anchor Right: 1
  - Anchor Bottom: 0

Full Rect (전체 화면)
  - Anchor Left: 0
  - Anchor Top: 0
  - Anchor Right: 1
  - Anchor Bottom: 1
```

**실습: 화면 우측 하단 버튼 만들기**

```
1. Button 노드 생성
   - CanvasLayer 선택
   - Ctrl + A
   - "Button" 검색, Create

2. Anchor Preset 설정
   - Button 선택
   - Inspector 상단 앵커 아이콘 클릭
   - "Bottom Right" 선택

3. 위치 조정
   - Position X: -120 (오른쪽에서 120px 왼쪽)
   - Position Y: -60 (아래에서 60px 위)

4. 크기 설정
   - Size X: 100
   - Size Y: 40

5. 테스트
   - 게임 실행 (F5)
   - 창 크기 변경
   - 버튼이 항상 우측 하단에 위치!
```

#### Margin / Offset

앵커로부터의 거리

```
Offset Left: 앵커로부터 왼쪽 거리
Offset Top: 앵커로부터 위쪽 거리
Offset Right: 앵커로부터 오른쪽 거리
Offset Bottom: 앵커로부터 아래쪽 거리

예시 (Center 앵커):
  Offset Left: -50    ┐
  Offset Top: -25     │ 중앙에서
  Offset Right: 50    │ 100x50 크기
  Offset Bottom: 25   ┘
```

**간편 속성:**
```
Position: (Offset Left, Offset Top)
Size: (Offset Right - Offset Left, Offset Bottom - Offset Top)
```

#### Grow Direction

부모 크기 변경 시 늘어나는 방향

```
Begin: 시작점 고정, 끝점 이동
End: 끝점 고정, 시작점 이동
Both: 양쪽 모두 이동
```

### Size Flags

컨테이너 내 크기 조절 방식

```
Fill: 가능한 공간 채우기
  - Horizontal: 가로로 채움
  - Vertical: 세로로 채움

Expand: 추가 공간 차지
  - 다른 노드들과 공간 경쟁

Shrink Center: 축소 시 중앙 정렬
Shrink End: 축소 시 끝 정렬
```

**예시:**

```
HBoxContainer
├── Button1 (Fill)        ← 고정 크기
├── Button2 (Fill+Expand) ← 남은 공간 차지
└── Button3 (Fill)        ← 고정 크기
```

### Mouse Filter

마우스 입력 처리 방식

```
Stop: 마우스 이벤트 받고 하위 노드로 전달 안 함
Pass: 마우스 이벤트 받고 하위 노드로도 전달
Ignore: 마우스 이벤트 무시 (투명)
```

**사용 예:**

```
Panel (Stop)          ← 클릭 가능, 뒤 버튼 클릭 안 됨
├── Button (Stop)     ← 클릭 가능

Overlay (Ignore)      ← 클릭 불가, 뒤 버튼 클릭 가능
└── Label (Ignore)    ← 클릭 불가
```

### Focus Mode

키보드/컨트롤러 포커스

```
None: 포커스 불가
Click: 클릭 시만 포커스
All: 클릭 및 Tab 키로 포커스

Focus Neighbor:
  - Left, Right, Top, Bottom: 방향키 이동 시 다음 노드 지정
```

## 레이아웃 시스템

### Container 노드들

자식 노드를 자동 배치

#### 1. VBoxContainer (세로 배치)

위에서 아래로 자식 노드 배치

**생성:**
```
1. CanvasLayer 선택
2. Ctrl + A
3. "VBoxContainer" 검색
4. Create
```

**속성:**
```
Inspector > VBoxContainer:

Alignment:
  - Begin: 위쪽 정렬
  - Center: 중앙 정렬
  - End: 아래쪽 정렬

Custom Constants > Separation:
  - 값: 자식 노드 간 간격 (픽셀)
  - 예: 10 = 10px 간격
```

**실습: 메뉴 버튼 만들기**

```
1. VBoxContainer 생성
   - CanvasLayer 선택
   - Ctrl + A > VBoxContainer

2. 앵커를 중앙으로
   - VBoxContainer 선택
   - Inspector 상단 앵커 아이콘
   - "Center" 선택

3. 버튼 3개 추가
   - VBoxContainer 선택
   - Ctrl + A > Button (3번 반복)

4. 버튼 텍스트 설정
   - Button1 선택
   - Inspector > Button > Text: "새 게임"
   - Button2: "이어하기"
   - Button3: "종료"

5. 버튼 크기 설정
   - 각 Button 선택
   - Inspector > Control > Layout
   - Custom Minimum Size > X: 200

6. 간격 설정
   - VBoxContainer 선택
   - Inspector > Theme Overrides > Constants
   - Separation: 20

결과:
  [새 게임 ]
    (20px)
  [이어하기]
    (20px)
  [ 종료  ]
```

#### 2. HBoxContainer (가로 배치)

왼쪽에서 오른쪽으로 배치

**속성:**
```
Alignment:
  - Begin: 왼쪽 정렬
  - Center: 중앙 정렬
  - End: 오른쪽 정렬

Separation: 자식 간 간격
```

**실습: 체력바 UI**

```
1. HBoxContainer 생성

2. 하트 아이콘 3개 추가
   - HBoxContainer 선택
   - Ctrl + A > TextureRect (3번)

3. 각 하트 이미지 설정
   - TextureRect 선택
   - Inspector > Texture > Load
   - heart.png 선택

4. 크기 설정
   - 각 TextureRect
   - Expand Mode: Keep Size
   - Custom Minimum Size: (32, 32)

5. 간격 설정
   - HBoxContainer
   - Separation: 10

결과: ♥ ♥ ♥ (10px 간격)
```

#### 3. GridContainer (그리드 배치)

격자 형태로 배치

**속성:**
```
Columns: 열 개수
  - 예: 3 = 3x? 그리드

Rows: 행 개수 (자동 계산됨)
```

**실습: 인벤토리 그리드**

```
1. GridContainer 생성

2. 열 개수 설정
   - GridContainer 선택
   - Inspector > Columns: 4

3. 슬롯 16개 추가
   - GridContainer 선택
   - Ctrl + A > Panel (16번 반복)

4. 각 슬롯 크기 설정
   - Panel 전체 선택 (Shift + 클릭)
   - Custom Minimum Size: (64, 64)

5. 간격 설정
   - GridContainer
   - Theme Overrides > Constants
   - H Separation: 5 (가로 간격)
   - V Separation: 5 (세로 간격)

결과:
  [□][□][□][□]
  [□][□][□][□]
  [□][□][□][□]
  [□][□][□][□]
  4x4 그리드
```

#### 4. MarginContainer

자식에 여백 추가

**속성:**
```
Theme Overrides > Constants:
  - Margin Left: 왼쪽 여백
  - Margin Top: 위쪽 여백
  - Margin Right: 오른쪽 여백
  - Margin Bottom: 아래쪽 여백
```

**실습: 화면 테두리 여백**

```
1. MarginContainer 생성
   - CanvasLayer > Ctrl + A > MarginContainer

2. 전체 화면으로 설정
   - MarginContainer 선택
   - 앵커: Full Rect

3. 여백 설정
   - Theme Overrides > Constants
   - Margin Left: 50
   - Margin Top: 50
   - Margin Right: 50
   - Margin Bottom: 50

4. 내용 추가
   - MarginContainer 선택
   - Ctrl + A > Label
   - Label Text: "게임 내용"

결과: 화면 가장자리에서 50px 떨어진 UI
```

#### 5. ScrollContainer

스크롤 가능한 영역

**속성:**
```
Scroll Horizontal: 가로 스크롤
  - Disabled: 불가
  - Auto: 필요 시
  - Always Show: 항상 표시
  - Never Show: 숨김

Scroll Vertical: 세로 스크롤 (동일)

Scroll Deadzone: 스크롤바 감도
```

**실습: 스크롤 가능한 텍스트**

```
1. ScrollContainer 생성

2. 크기 설정
   - Size: (400, 300)

3. Label 추가
   - ScrollContainer 선택
   - Ctrl + A > Label

4. 긴 텍스트 입력
   - Label 선택
   - Text: (긴 텍스트 입력)
   - Autowrap Mode: Word (자동 줄바꿈)

5. Label 크기 설정
   - Custom Minimum Size > X: 380
     (스크롤바 공간 고려)

결과: 텍스트가 길면 스크롤 가능
```

#### 6. CenterContainer

자식을 중앙 정렬

**사용:**
```
1. CenterContainer 생성
2. 자식 노드 추가
3. 자동으로 중앙 배치!

간단하지만 강력함
```

#### 7. AspectRatioContainer

비율 유지

**속성:**
```
Ratio: 가로/세로 비율
  - 예: 16/9 = 1.777...
  - 예: 4/3 = 1.333...

Stretch Mode:
  - Fit: 비율 유지하며 들어맞춤
  - Cover: 비율 유지하며 채움
  - Width: 너비 기준
  - Height: 높이 기준
```

## 모든 UI 노드 상세 설명

### 1. Label (텍스트)

텍스트 표시

**생성:**
```
Ctrl + A > Label
```

**주요 속성:**

**Text (텍스트):**
```
Inspector > Label > Text:
  - 표시할 텍스트 입력
  - 여러 줄: Enter로 줄바꿈
```

**Label Settings (폰트 설정):**
```
Font: 폰트 파일 (.ttf, .otf)
  1. Font 옆 [empty] 클릭
  2. "Load" 클릭
  3. .ttf 파일 선택

Font Size: 글자 크기
  - 기본: 16
  - 예: 32 (2배 크기)

Font Color: 글자 색상
  - Color 클릭
  - 색상 선택

Outline: 외곽선
  - Outline Size: 외곽선 두께 (0 = 없음)
  - Outline Color: 외곽선 색상

Shadow: 그림자
  - Shadow Size: 그림자 크기
  - Shadow Color: 그림자 색상
  - Shadow Offset: 그림자 위치
```

**Horizontal/Vertical Alignment:**
```
Left, Center, Right (가로 정렬)
Top, Center, Bottom (세로 정렬)
```

**Autowrap Mode:**
```
Off: 줄바꿈 안 함
Arbitrary: 아무 곳에서나 줄바꿈
Word: 단어 단위 줄바꿈 (권장)
Word Smart: 스마트 줄바꿈
```

**실습: 타이틀 텍스트**

```
1. Label 생성

2. 텍스트 입력
   - Text: "슈퍼 게임"

3. 폰트 크기 키우기
   - Label Settings > Font Size: 64

4. 폰트 색상
   - Font Color: 노란색

5. 외곽선 추가
   - Outline Size: 4
   - Outline Color: 검정색

6. 중앙 정렬
   - Horizontal Alignment: Center
   - Vertical Alignment: Center

7. 위치
   - Anchor Preset: Center Top
   - Position Y: 100
```

### 2. Button (버튼)

클릭 가능한 버튼

**생성:**
```
Ctrl + A > Button
```

**주요 속성:**

**Text:**
```
Button > Text: 버튼 텍스트
  - 예: "시작", "확인", "취소"
```

**Icon:**
```
Icon: 버튼 아이콘 이미지
  - Load로 이미지 선택
  - Icon Alignment: Left/Center/Right
```

**Flat:**
```
Flat: true
  - 배경 없는 평면 버튼
  - false: 3D 스타일 (기본)
```

**시그널 연결:**

```
방법 1: Node 탭에서
  1. Button 선택
  2. Node 탭 (Inspector 옆)
  3. Signals 섹션
  4. "pressed" 더블클릭
  5. 연결할 노드 선택 (보통 부모 스크립트)
  6. Connect 클릭
  7. 자동으로 함수 생성:
     func _on_button_pressed():
         print("클릭!")

방법 2: 코드에서
  @onready var button = $Button

  func _ready():
      button.pressed.connect(_on_button_pressed)

  func _on_button_pressed():
      print("클릭!")
```

**버튼 스타일 변경:**

```
Theme Overrides:

  Colors:
    - Font Color: 텍스트 색상
    - Font Pressed Color: 누를 때 색상
    - Font Hover Color: 마우스 올렸을 때
    - Font Disabled Color: 비활성화 시

  Constants:
    - Outline Size: 외곽선 크기

  Fonts:
    - Font: 폰트 변경

  Styles:
    - Normal: 기본 상태 스타일
    - Hover: 마우스 올림
    - Pressed: 누름
    - Disabled: 비활성화
    - Focus: 포커스 (키보드)

스타일 생성:
  1. Normal 옆 [empty] 클릭
  2. "New StyleBoxFlat" 선택
  3. 생성된 StyleBox 클릭
  4. 세부 설정:
     - Bg Color: 배경색
     - Border Width: 테두리 두께
     - Border Color: 테두리 색
     - Corner Radius: 모서리 둥글기
```

**실습: 커스텀 버튼**

```
1. Button 생성
   - Text: "게임 시작"

2. 크기 설정
   - Custom Minimum Size: (200, 60)

3. 배경 스타일
   - Theme Overrides > Styles
   - Normal: New StyleBoxFlat
   - StyleBoxFlat 클릭:
     - Bg Color: (0.2, 0.5, 0.8, 1.0) 파란색
     - Border Width (모두): 2
     - Border Color: (1, 1, 1, 1) 흰색
     - Corner Radius (모두): 10

4. Hover 스타일 복사
   - Normal 우클릭 > Copy
   - Hover: Paste
   - Bg Color만 변경: (0.3, 0.6, 0.9, 1.0) 밝은 파란색

5. Pressed 스타일
   - Normal Copy & Paste
   - Bg Color: (0.1, 0.4, 0.7, 1.0) 어두운 파란색

6. 폰트 설정
   - Theme Overrides > Colors
   - Font Color: 흰색
   - Font Size: 24

결과: 파란색 둥근 버튼, 마우스 반응!
```

### 3. TextureRect (이미지)

이미지 표시

**생성:**
```
Ctrl + A > TextureRect
```

**주요 속성:**

**Texture:**
```
Texture: Load로 이미지 선택
  - PNG, JPG, WebP 등
```

**Expand Mode:**
```
Keep Size: 원본 크기 유지
Ignore Size: Control 크기 무시
Fit Width: 너비에 맞춤
Fit Height: 높이에 맞춤
```

**Stretch Mode:**
```
Scale: 늘려서 채움
Tile: 반복 (타일)
Keep: 원본 유지
Keep Centered: 중앙 유지
Keep Aspect: 비율 유지
Keep Aspect Centered: 비율 유지 + 중앙
Keep Aspect Covered: 비율 유지 + 전체 덮음
```

**Flip:**
```
Flip H: 좌우 반전
Flip V: 상하 반전
```

**실습: 로고 이미지**

```
1. TextureRect 생성

2. 이미지 로드
   - Texture > Load
   - logo.png 선택

3. 크기 및 위치
   - Anchor: Center Top
   - Position Y: 50
   - Size: (256, 256)

4. 비율 유지
   - Expand Mode: Ignore Size
   - Stretch Mode: Keep Aspect Centered
```

### 4. TextureButton (이미지 버튼)

이미지로 만든 버튼

**주요 속성:**

```
Texture Normal: 기본 상태 이미지
Texture Pressed: 누를 때 이미지
Texture Hover: 마우스 올림 이미지
Texture Disabled: 비활성화 이미지
Texture Focused: 포커스 시 이미지

Ignore Texture Size: 이미지 크기 무시
  - false: 이미지 크기대로
  - true: Custom Size 사용

Stretch Mode: (TextureRect와 동일)
```

**실습: 아이콘 버튼**

```
1. TextureButton 생성

2. 이미지 설정
   - Texture Normal: button_normal.png
   - Texture Hover: button_hover.png
   - Texture Pressed: button_pressed.png

3. 크기
   - Custom Minimum Size: (64, 64)

4. 시그널 연결
   - Node > Signals > pressed
```

### 5. LineEdit (한 줄 입력)

텍스트 입력창 (1줄)

**주요 속성:**

```
Text: 초기 텍스트
Placeholder Text: 힌트 텍스트
  - 예: "이름을 입력하세요"
  - 입력 시 사라짐

Max Length: 최대 글자 수
  - 0: 무제한
  - 예: 10 = 최대 10글자

Secret: 비밀번호 모드
  - true: ● ● ● ● 로 표시
  - Secret Character: "*" 등으로 변경 가능

Editable: 편집 가능 여부
Clear Button Enabled: X 버튼 표시
```

**시그널:**
```
text_changed(new_text): 텍스트 변경 시마다
text_submitted(text): Enter 키 입력 시
```

**실습: 로그인 입력**

```
1. VBoxContainer 생성

2. Label 추가
   - Text: "아이디"

3. LineEdit 추가 (아이디)
   - Placeholder Text: "아이디를 입력하세요"
   - Max Length: 20

4. Label 추가
   - Text: "비밀번호"

5. LineEdit 추가 (비밀번호)
   - Placeholder Text: "비밀번호"
   - Secret: true
   - Max Length: 30

6. 스크립트 연결:
   @onready var id_input = $VBox/IDLineEdit
   @onready var pw_input = $VBox/PWLineEdit

   func _ready():
       pw_input.text_submitted.connect(_on_login)

   func _on_login(text):
       var user_id = id_input.text
       var password = pw_input.text
       print("Login: ", user_id)
```

### 6. TextEdit (여러 줄 입력)

여러 줄 텍스트 편집기

**주요 속성:**

```
Text: 초기 텍스트 (여러 줄 가능)

Editable: 편집 가능
Wrap Mode: 줄바꿈 모드
  - None: 줄바꿈 없음
  - Boundary: 경계에서 줄바꿈

Scroll:
  - Smooth: 부드러운 스크롤
  - V Scroll Speed: 스크롤 속도
```

**실습: 메모장**

```
1. TextEdit 생성
   - Size: (400, 300)

2. 설정
   - Wrap Mode: Boundary
   - Placeholder Text: "메모를 입력하세요..."

3. 스크롤바 스타일 (선택):
   - Theme Overrides > Styles
```

### 7. CheckBox / CheckButton

체크박스

**CheckBox:** 왼쪽 체크 + 텍스트
**CheckButton:** 토글 스위치

**주요 속성:**

```
Text: 라벨 텍스트
Button Pressed: 초기 체크 상태
```

**시그널:**
```
toggled(toggled_on): 체크 변경 시
  - toggled_on: true/false
```

**실습: 설정 메뉴**

```
1. VBoxContainer 생성

2. CheckBox 추가 (3개)
   - Text: "음악", "효과음", "진동"

3. 스크립트:
   @onready var music_check = $VBox/MusicCheck

   func _ready():
       music_check.toggled.connect(_on_music_toggled)

   func _on_music_toggled(is_on):
       if is_on:
           print("음악 ON")
       else:
           print("음악 OFF")
```

### 8. ProgressBar (진행바)

진행 상황 표시

**주요 속성:**

```
Min Value: 최소값 (기본: 0)
Max Value: 최대값 (기본: 100)
Value: 현재 값

Step: 증가 단위
  - 1: 정수만
  - 0.1: 소수점 1자리

Show Percentage: 퍼센트 표시
```

**스타일:**
```
Theme Overrides > Styles:
  - Background: 배경 스타일
  - Fill: 채워진 부분 스타일

예:
  Background: 회색 StyleBoxFlat
  Fill: 초록색 StyleBoxFlat
```

**실습: 체력바**

```
1. ProgressBar 생성
   - Size: (200, 30)

2. 값 설정
   - Min Value: 0
   - Max Value: 100
   - Value: 75 (75% 체력)

3. 스타일
   - Background:
     - New StyleBoxFlat
     - Bg Color: 어두운 빨강
   - Fill:
     - New StyleBoxFlat
     - Bg Color: 밝은 빨강

4. 스크립트로 업데이트:
   @onready var health_bar = $HealthBar

   func update_health(current, maximum):
       health_bar.max_value = maximum
       health_bar.value = current
```

계속해서 더 많은 UI 노드들을 상세히 설명하겠습니다...

## 다음 파트

UI 시스템은 너무 방대하여 여러 파일로 나누어 작성하고 있습니다.

- Part 2: Slider, SpinBox, OptionButton, ItemList 등
- Part 3: TabContainer, Panel, PopupMenu 등
- Part 4: 테마 시스템 심화
- Part 5: 실전 UI 프로젝트들

이어서 작성하시겠습니까?
