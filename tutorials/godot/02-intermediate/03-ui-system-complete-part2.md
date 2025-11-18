# Godot UI 시스템 Part 2 - 고급 위젯들

## 목차
1. [Slider 계열](#slider-계열)
2. [선택 위젯들](#선택-위젯들)
3. [Tree와 ItemList](#tree와-itemlist)
4. [TabContainer](#tabcontainer)
5. [팝업 시스템](#팝업-시스템)
6. [Panel과 배경](#panel과-배경)
7. [VideoStreamPlayer](#videostreamplayer)

## Slider 계열

### HSlider (가로 슬라이더)

가로 방향 값 조절

**생성:**
```
Ctrl + A > HSlider
```

**주요 속성:**

```
Min Value: 최소값
  - 예: 0

Max Value: 최대값
  - 예: 100

Step: 증가 단위
  - 1: 정수만 (0, 1, 2, ...)
  - 0.1: 소수점 1자리 (0.0, 0.1, 0.2, ...)
  - 0: 연속 값

Value: 현재 값
  - 시작 값 설정

Rounded: 반올림
  - true: Step에 맞춰 반올림
  - false: 정확한 값

Editable: 편집 가능 여부
Scrollable: 마우스 휠로 조절
Tick Count: 눈금 개수
  - 0: 눈금 없음
  - 5: 5개 눈금 표시
Ticks On Borders: 양 끝에 눈금
```

**시그널:**
```
value_changed(value): 값 변경 시
  - value: 새로운 값 (float)

drag_started(): 드래그 시작
drag_ended(value_changed): 드래그 종료
  - value_changed: 값이 변경되었는지 (bool)
```

**스타일 커스터마이징:**
```
Theme Overrides > Styles:
  - Slider: 슬라이더 배경 (빈 부분)
  - Grabber Area: 그래버 영역
  - Grabber Area Highlight: 마우스 올림 시

Theme Overrides > Icons:
  - Grabber: 잡는 부분 아이콘
  - Grabber Highlight: 마우스 올림 시
  - Grabber Disabled: 비활성화 시
```

**실습 1: 볼륨 슬라이더**

```
1. VBoxContainer 생성

2. Label 추가
   - Text: "음악 볼륨"

3. HSlider 추가
   설정:
   - Min Value: 0
   - Max Value: 100
   - Step: 1
   - Value: 75 (기본 75%)
   - Size X: 300

4. 현재 값 표시 Label
   - Text: "75%"

5. 스크립트 연결:
   @onready var volume_slider = $VBox/VolumeSlider
   @onready var volume_label = $VBox/VolumeLabel

   func _ready():
       volume_slider.value_changed.connect(_on_volume_changed)

   func _on_volume_changed(value):
       volume_label.text = "%d%%" % value
       # 실제 볼륨 조절
       var volume_db = linear_to_db(value / 100.0)
       AudioServer.set_bus_volume_db(
           AudioServer.get_bus_index("Master"),
           volume_db
       )
```

**실습 2: 밝기 슬라이더**

```
1. HSlider 생성
   - Min: 0
   - Max: 1
   - Step: 0.1
   - Value: 0.5

2. 스크립트:
   func _on_brightness_changed(value):
       # 화면 밝기 조절
       var env = get_viewport().world_3d.environment
       if env:
           env.adjustment_brightness = value
```

### VSlider (세로 슬라이더)

세로 방향 값 조절 (HSlider와 동일, 방향만 다름)

**사용 예:**
- 이퀄라이저
- 음량 믹서
- 층수 선택

### SpinBox (숫자 입력 상자)

슬라이더 + 직접 입력 + 증감 버튼

**생성:**
```
Ctrl + A > SpinBox
```

**주요 속성:**

```
(Range 속성 - Slider와 동일)
Min Value, Max Value, Step, Value

Alignment: 텍스트 정렬
  - Left, Center, Right

Editable: 직접 입력 가능
Update On Text Changed: 입력 시마다 업데이트
  - true: 타이핑하는 즉시
  - false: Enter 후

Prefix: 접두사
  - 예: "$" → $100
Suffix: 접미사
  - 예: "원" → 100원

Custom Arrow Step: 화살표 클릭 시 증가량
  - 0: Step 사용
  - 10: 화살표는 10씩 증가
```

**실습: 가격 입력**

```
1. HBoxContainer 생성

2. Label 추가
   - Text: "구매 개수:"

3. SpinBox 추가
   설정:
   - Min Value: 1
   - Max Value: 99
   - Step: 1
   - Value: 1
   - Suffix: "개"
   - Custom Minimum Size X: 100

4. Label 추가 (가격 표시)
   - Text: "가격: 0원"

5. 스크립트:
   @onready var count_spin = $HBox/CountSpinBox
   @onready var price_label = $HBox/PriceLabel

   const ITEM_PRICE = 1000

   func _ready():
       count_spin.value_changed.connect(_on_count_changed)
       _on_count_changed(1)  # 초기 가격

   func _on_count_changed(value):
       var total = int(value) * ITEM_PRICE
       price_label.text = "가격: %d원" % total
```

## 선택 위젯들

### OptionButton (드롭다운)

여러 선택지 중 하나 선택

**생성:**
```
Ctrl + A > OptionButton
```

**아이템 추가 (에디터):**
```
Inspector > OptionButton > Items:
  1. Items 펼치기 (▶)
  2. 우측 + 버튼 클릭
  3. Item 0 펼치기:
     - Text: "쉬움"
     - ID: 0
  4. + 버튼으로 더 추가:
     - Item 1: "보통", ID: 1
     - Item 2: "어려움", ID: 2
```

**아이템 추가 (스크립트):**
```gdscript
@onready var option = $OptionButton

func _ready():
    # 아이템 추가
    option.add_item("쉬움", 0)
    option.add_item("보통", 1)
    option.add_item("어려움", 2)

    # 아이콘 추가
    option.add_icon_item(icon_texture, "아이템명", 0)

    # 구분선
    option.add_separator()

    # 초기 선택
    option.selected = 1  # "보통" 선택
```

**주요 메서드:**
```gdscript
# 아이템 관리
option.add_item(text, id)           # 추가
option.remove_item(idx)             # 제거
option.clear()                      # 전체 삭제
option.get_item_count()             # 개수

# 선택
option.select(idx)                  # 인덱스로 선택
option.selected                     # 현재 선택된 인덱스
option.get_selected_id()            # 선택된 ID

# 아이템 정보
option.get_item_text(idx)           # 텍스트 얻기
option.get_item_id(idx)             # ID 얻기
option.set_item_disabled(idx, true) # 비활성화
```

**시그널:**
```
item_selected(index): 아이템 선택 시
  - index: 선택된 인덱스
```

**실습: 해상도 선택**

```
1. VBoxContainer 생성

2. Label 추가
   - Text: "해상도"

3. OptionButton 추가

4. 스크립트:
   @onready var resolution_option = $VBox/ResolutionOption

   const RESOLUTIONS = {
       0: Vector2i(1280, 720),
       1: Vector2i(1920, 1080),
       2: Vector2i(2560, 1440),
       3: Vector2i(3840, 2160)
   }

   func _ready():
       # 아이템 추가
       resolution_option.add_item("HD (1280x720)", 0)
       resolution_option.add_item("Full HD (1920x1080)", 1)
       resolution_option.add_item("QHD (2560x1440)", 2)
       resolution_option.add_item("4K (3840x2160)", 3)

       # 현재 해상도 감지
       var current = DisplayServer.window_get_size()
       for id in RESOLUTIONS:
           if RESOLUTIONS[id] == current:
               resolution_option.selected = id
               break

       # 시그널 연결
       resolution_option.item_selected.connect(_on_resolution_selected)

   func _on_resolution_selected(index):
       var id = resolution_option.get_selected_id()
       var resolution = RESOLUTIONS[id]

       # 해상도 변경
       DisplayServer.window_set_size(resolution)

       print("해상도 변경: %dx%d" % [resolution.x, resolution.y])
```

### MenuButton

클릭 시 팝업 메뉴

**생성:**
```
Ctrl + A > MenuButton
```

**아이템 추가:**
```gdscript
@onready var menu_button = $MenuButton
@onready var popup = menu_button.get_popup()

func _ready():
    # 아이템 추가
    popup.add_item("새 파일", 0)
    popup.add_item("열기", 1)
    popup.add_separator()
    popup.add_item("저장", 2)
    popup.add_item("다른 이름으로 저장", 3)
    popup.add_separator()
    popup.add_item("종료", 4)

    # 단축키 추가
    popup.set_item_shortcut(0, create_shortcut(KEY_N, KEY_MASK_CTRL))
    popup.set_item_shortcut(1, create_shortcut(KEY_O, KEY_MASK_CTRL))

    # 시그널
    popup.id_pressed.connect(_on_menu_item_pressed)

func _on_menu_item_pressed(id):
    match id:
        0:
            print("새 파일")
        1:
            print("열기")
        2:
            print("저장")
        4:
            get_tree().quit()

func create_shortcut(key, modifier = 0):
    var shortcut = Shortcut.new()
    var event = InputEventKey.new()
    event.keycode = key
    event.ctrl_pressed = (modifier & KEY_MASK_CTRL) != 0
    event.shift_pressed = (modifier & KEY_MASK_SHIFT) != 0
    event.alt_pressed = (modifier & KEY_MASK_ALT) != 0
    shortcut.events = [event]
    return shortcut
```

## Tree와 ItemList

### ItemList (아이템 목록)

스크롤 가능한 아이템 목록

**생성:**
```
Ctrl + A > ItemList
```

**주요 속성:**

```
Select Mode: 선택 모드
  - Single: 하나만 선택
  - Multi: 여러 개 선택

Icon Mode: 아이콘 표시 방식
  - Top: 아이콘 위, 텍스트 아래
  - Left: 아이콘 왼쪽, 텍스트 오른쪽

Icon Scale: 아이콘 크기

Max Columns: 최대 열 개수
  - 0: 무제한 (세로로만)
  - 3: 3열 그리드

Fixed Column Width: 고정 열 너비
  - 0: 자동
  - 100: 100픽셀 고정

Same Column Width: 모든 열 같은 너비
```

**아이템 추가:**

```gdscript
@onready var item_list = $ItemList

func _ready():
    # 텍스트만
    item_list.add_item("아이템 1")
    item_list.add_item("아이템 2")

    # 아이콘 + 텍스트
    var icon = preload("res://icon.png")
    item_list.add_icon_item(icon, "아이콘 아이템")

    # 아이템 설정
    item_list.set_item_disabled(0, true)  # 비활성화
    item_list.set_item_tooltip(1, "툴팁 텍스트")  # 툴팁
    item_list.set_item_metadata(2, {"id": 123})  # 메타데이터

    # 시그널
    item_list.item_selected.connect(_on_item_selected)
    item_list.item_activated.connect(_on_item_activated)  # 더블클릭

func _on_item_selected(index):
    var text = item_list.get_item_text(index)
    print("선택: ", text)

func _on_item_activated(index):
    print("활성화 (더블클릭): ", index)
```

**실습: 인벤토리 목록**

```
1. VBoxContainer 생성

2. Label 추가
   - Text: "인벤토리"

3. ItemList 추가
   설정:
   - Select Mode: Single
   - Icon Mode: Left
   - Custom Minimum Size: (300, 400)

4. 스크립트:
   @onready var inventory_list = $VBox/InventoryList

   # 아이템 데이터
   var items = [
       {"name": "체력 포션", "icon": "res://items/potion.png", "quantity": 5},
       {"name": "마나 포션", "icon": "res://items/mana.png", "quantity": 3},
       {"name": "검", "icon": "res://items/sword.png", "quantity": 1},
   ]

   func _ready():
       refresh_inventory()
       inventory_list.item_activated.connect(_on_item_used)

   func refresh_inventory():
       inventory_list.clear()

       for item in items:
           var icon = load(item.icon)
           var text = "%s x%d" % [item.name, item.quantity]
           var index = inventory_list.add_icon_item(icon, text)
           inventory_list.set_item_metadata(index, item)

   func _on_item_used(index):
       var item = inventory_list.get_item_metadata(index)
       print("사용: ", item.name)

       # 개수 감소
       item.quantity -= 1
       if item.quantity <= 0:
           items.erase(item)

       refresh_inventory()
```

### Tree (트리 구조)

계층적 데이터 표시

**생성:**
```
Ctrl + A > Tree
```

**주요 속성:**

```
Hide Root: 루트 숨김
  - true: 최상위 항목 안 보임

Hide Folding: 접기/펼치기 버튼 숨김

Columns: 열 개수
  - 1: 단일 열
  - 2+: 다중 열 (표 형태)

Allow Reselect: 재선택 허용
Allow Rmb Select: 우클릭 선택
```

**트리 구성:**

```gdscript
@onready var tree = $Tree

func _ready():
    # 열 설정
    tree.columns = 2
    tree.set_column_title(0, "이름")
    tree.set_column_title(1, "값")
    tree.set_column_titles_visible(true)

    # 루트 생성
    var root = tree.create_item()
    tree.hide_root = true

    # 아이템 추가
    var item1 = tree.create_item(root)
    item1.set_text(0, "카테고리 1")
    item1.set_text(1, "값1")

    # 자식 아이템
    var child1 = tree.create_item(item1)
    child1.set_text(0, "서브 1")
    child1.set_text(1, "100")

    var child2 = tree.create_item(item1)
    child2.set_text(0, "서브 2")
    child2.set_text(1, "200")

    # 아이콘
    var icon = preload("res://icon.png")
    item1.set_icon(0, icon)

    # 편집 가능
    child1.set_editable(1, true)

    # 시그널
    tree.item_selected.connect(_on_item_selected)
    tree.item_edited.connect(_on_item_edited)

func _on_item_selected():
    var selected = tree.get_selected()
    print("선택: ", selected.get_text(0))

func _on_item_edited():
    var edited = tree.get_edited()
    var column = tree.get_edited_column()
    var new_value = edited.get_text(column)
    print("편집: ", new_value)
```

**실습: 파일 브라우저**

```
func create_file_tree():
    var root = tree.create_item()
    tree.hide_root = true

    # 폴더 구조
    var folders = {
        "프로젝트": {
            "씬": ["level1.tscn", "level2.tscn"],
            "스크립트": ["player.gd", "enemy.gd"],
            "에셋": ["player.png", "enemy.png"]
        }
    }

    for folder_name in folders:
        var folder_item = tree.create_item(root)
        folder_item.set_text(0, folder_name)
        folder_item.set_icon(0, folder_icon)

        for subfolder in folders[folder_name]:
            var sub_item = tree.create_item(folder_item)
            sub_item.set_text(0, subfolder)
            sub_item.set_icon(0, folder_icon)

            for file in folders[folder_name][subfolder]:
                var file_item = tree.create_item(sub_item)
                file_item.set_text(0, file)
                file_item.set_icon(0, file_icon)
                file_item.set_metadata(0, "path/to/" + file)
```

## TabContainer

탭으로 전환 가능한 컨테이너

**생성:**
```
Ctrl + A > TabContainer
```

**설정 방법:**

```
1. TabContainer 생성

2. 자식으로 Control 노드들 추가:
   TabContainer
   ├── Control (이름: "탭1")
   ├── Control (이름: "탭2")
   └── Control (이름: "탭3")

3. 각 Control 이름이 탭 이름이 됨!

4. 각 탭 내용 추가:
   - Control 선택
   - 자식 노드들 추가 (Label, Button 등)
```

**주요 속성:**

```
Current Tab: 현재 탭 (0부터 시작)

Tab Alignment: 탭 정렬
  - Left: 왼쪽
  - Center: 중앙
  - Right: 오른쪽

Tabs Visible: 탭 표시/숨김
All Tabs In Front: 모든 탭 앞에 표시

Drag To Rearrange Tabs: 드래그로 순서 변경
```

**스크립트:**

```gdscript
@onready var tab_container = $TabContainer

func _ready():
    # 현재 탭
    print("현재 탭: ", tab_container.current_tab)

    # 탭 전환
    tab_container.current_tab = 1  # 두 번째 탭

    # 탭 개수
    print("탭 수: ", tab_container.get_tab_count())

    # 탭 이름
    print("첫 탭: ", tab_container.get_tab_title(0))

    # 탭 숨김/비활성화
    tab_container.set_tab_hidden(0, true)
    tab_container.set_tab_disabled(1, true)

    # 탭 아이콘
    var icon = preload("res://icon.png")
    tab_container.set_tab_icon(0, icon)

    # 시그널
    tab_container.tab_changed.connect(_on_tab_changed)

func _on_tab_changed(tab):
    print("탭 변경: ", tab)
```

**실습: 설정 창**

```
1. TabContainer 생성
   - Size: (600, 400)
   - Anchor: Center

2. 탭 3개 추가:
   TabContainer
   ├── Control (이름: "그래픽")
   ├── Control (이름: "사운드")
   └── Control (이름: "게임플레이")

3. 그래픽 탭 내용:
   Control (그래픽)
   └── VBoxContainer
       ├── Label (해상도)
       ├── OptionButton
       ├── Label (품질)
       └── OptionButton

4. 사운드 탭 내용:
   Control (사운드)
   └── VBoxContainer
       ├── Label (음악)
       ├── HSlider
       ├── Label (효과음)
       └── HSlider

5. 게임플레이 탭 내용:
   Control (게임플레이)
   └── VBoxContainer
       ├── Label (난이도)
       ├── OptionButton
       └── CheckBox (자동 저장)
```

## 팝업 시스템

### Popup

팝업 창 기본

**생성:**
```
Ctrl + A > Popup
```

**주요 메서드:**

```gdscript
@onready var popup = $Popup

# 팝업 표시
popup.popup()  # 기본 크기
popup.popup_centered()  # 화면 중앙
popup.popup_centered_ratio(0.5)  # 화면의 50% 크기
popup.popup_centered_clamped(Vector2(400, 300))  # 최대 크기 제한

# 팝업 숨김
popup.hide()

# 크기 및 위치 지정
popup.popup(Rect2(100, 100, 300, 200))
```

**시그널:**
```
popup_hide: 팝업이 숨겨질 때
about_to_popup: 팝업되기 직전
```

**실습: 확인 대화상자**

```
1. Popup 생성
   - Size: (400, 200)

2. Popup 내용:
   Popup
   └── VBoxContainer (Full Rect)
       ├── Label ("정말 삭제하시겠습니까?")
       ├── HSeparator
       └── HBoxContainer
           ├── Button ("취소")
           └── Button ("확인")

3. 스크립트:
   @onready var confirm_popup = $ConfirmPopup
   @onready var cancel_btn = $ConfirmPopup/VBox/HBox/Cancel
   @onready var confirm_btn = $ConfirmPopup/VBox/HBox/Confirm

   signal delete_confirmed

   func _ready():
       cancel_btn.pressed.connect(confirm_popup.hide)
       confirm_btn.pressed.connect(_on_confirm)

   func show_confirm_dialog():
       confirm_popup.popup_centered()

   func _on_confirm():
       delete_confirmed.emit()
       confirm_popup.hide()
```

### PopupMenu

팝업 메뉴 (MenuButton과 동일한 구조)

**생성:**
```
Ctrl + A > PopupMenu
```

**사용:**
```gdscript
@onready var context_menu = $PopupMenu

func _ready():
    context_menu.add_item("복사", 0)
    context_menu.add_item("붙여넣기", 1)
    context_menu.add_separator()
    context_menu.add_item("삭제", 2)

    context_menu.id_pressed.connect(_on_menu_selected)

func _on_menu_selected(id):
    match id:
        0: print("복사")
        1: print("붙여넣기")
        2: print("삭제")

# 우클릭 시 표시
func _gui_input(event):
    if event is InputEventMouseButton:
        if event.button_index == MOUSE_BUTTON_RIGHT and event.pressed:
            context_menu.popup(Rect2(event.position, Vector2.ZERO))
```

### PopupDialog / AcceptDialog / ConfirmationDialog

내장 대화상자들

**AcceptDialog (확인 대화상자):**
```
Ctrl + A > AcceptDialog
```

**설정:**
```gdscript
@onready var alert = $AcceptDialog

func _ready():
    # 내용 설정
    alert.dialog_text = "저장이 완료되었습니다!"
    alert.title = "알림"

    # 버튼 텍스트
    alert.ok_button_text = "확인"

    # 시그널
    alert.confirmed.connect(_on_alert_confirmed)
    alert.canceled.connect(_on_alert_canceled)

func show_alert(message):
    alert.dialog_text = message
    alert.popup_centered()

func _on_alert_confirmed():
    print("확인 클릭")
```

**ConfirmationDialog (확인/취소 대화상자):**
```
Ctrl + A > ConfirmationDialog
```

```gdscript
@onready var confirmation = $ConfirmationDialog

func _ready():
    confirmation.dialog_text = "저장하지 않은 변경사항이 있습니다.\n계속하시겠습니까?"
    confirmation.title = "경고"
    confirmation.ok_button_text = "예"
    confirmation.cancel_button_text = "아니오"

    confirmation.confirmed.connect(_on_confirmed)
    confirmation.canceled.connect(_on_canceled)

func show_exit_confirmation():
    confirmation.popup_centered()

func _on_confirmed():
    get_tree().quit()

func _on_canceled():
    print("취소됨")
```

### FileDialog

파일 선택 대화상자

**생성:**
```
Ctrl + A > FileDialog
```

**주요 속성:**

```
File Mode: 파일 모드
  - Open File: 파일 열기
  - Open Files: 여러 파일 열기
  - Open Dir: 폴더 열기
  - Open Any: 파일 또는 폴더
  - Save File: 파일 저장

Access: 접근 권한
  - Resources: res:// 폴더만
  - User Data: user:// 폴더만
  - File System: 전체 시스템

Filters: 파일 필터
  - 예: *.png, *.jpg; PNG/JPG Images
  - 예: *.json; JSON Files
```

**사용:**
```gdscript
@onready var file_dialog = $FileDialog

func _ready():
    # 설정
    file_dialog.file_mode = FileDialog.FILE_MODE_OPEN_FILE
    file_dialog.access = FileDialog.ACCESS_FILESYSTEM

    # 필터 추가
    file_dialog.add_filter("*.png, *.jpg; Image Files")
    file_dialog.add_filter("*.json; JSON Files")

    # 시그널
    file_dialog.file_selected.connect(_on_file_selected)
    file_dialog.files_selected.connect(_on_files_selected)

func open_file_dialog():
    file_dialog.popup_centered_ratio(0.8)

func _on_file_selected(path):
    print("선택된 파일: ", path)
    # 파일 로드
    var image = Image.load_from_file(path)

func _on_files_selected(paths):
    print("선택된 파일들: ", paths)
```

### ColorPickerButton

색상 선택 버튼

**생성:**
```
Ctrl + A > ColorPickerButton
```

**사용:**
```gdscript
@onready var color_picker = $ColorPickerButton

func _ready():
    # 초기 색상
    color_picker.color = Color.RED

    # 알파 채널
    color_picker.edit_alpha = true

    # 시그널
    color_picker.color_changed.connect(_on_color_changed)

func _on_color_changed(color):
    print("색상: ", color)
    # 배경색 변경 등
    $Panel.self_modulate = color
```

계속해서 Panel, VideoStreamPlayer, 테마 시스템 등을 작성하겠습니다...

## 다음 내용

Part 3에서 다룰 내용:
- Panel과 배경 커스터마이징
- VideoStreamPlayer
- RichTextLabel (서식 있는 텍스트)
- 완전한 테마 시스템
- 실전 UI 프로젝트 (메인 메뉴, HUD, 인벤토리 등)

계속 작성하시겠습니까?
