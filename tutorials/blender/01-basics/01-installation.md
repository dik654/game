# Blender 설치하기

## 목차
1. [시스템 요구사항](#시스템-요구사항)
2. [다운로드 및 설치](#다운로드-및-설치)
3. [첫 실행 및 설정](#첫-실행-및-설정)
4. [초기 환경 설정](#초기-환경-설정)

## 시스템 요구사항

### 최소 요구사항
- **운영체제**: Windows 8.1, macOS 10.13, Linux (64-bit)
- **프로세서**: 64-bit 듀얼코어 2 GHz CPU (SSE2 지원)
- **메모리**: 4 GB RAM
- **그래픽**: 1 GB VRAM, OpenGL 3.3 지원
- **디스플레이**: 1920 x 1080 (Full HD)
- **저장공간**: 500 MB

### 권장 요구사항
- **운영체제**: Windows 10/11, macOS 11+, Ubuntu 20.04+
- **프로세서**: 8코어 CPU
- **메모리**: 16 GB RAM 이상
- **그래픽**: 4 GB+ VRAM (NVIDIA/AMD 전용 GPU)
  - CUDA, OptiX, HIP 지원 GPU (렌더링용)
- **디스플레이**: 2560 x 1440 이상
- **입력**: 3버튼 마우스, 그래픽 태블릿 (선택)
- **저장공간**: 2 GB (추가 Add-on 및 Assets 포함)

### GPU 요구사항 (렌더링)

#### NVIDIA (CUDA/OptiX)
- **최소**: GTX 900 시리즈
- **권장**: RTX 20 시리즈 이상 (OptiX 지원)

#### AMD (HIP)
- **최소**: RX 400 시리즈
- **권장**: RX 6000 시리즈 이상

#### Intel
- Arc A 시리즈 (제한적 지원)

## 다운로드 및 설치

### 1. 공식 웹사이트 접속
```
https://www.blender.org/download/
```

### 2. 버전 선택

#### Stable (안정 버전)
- 현재: Blender 4.x
- 프로덕션 사용 권장
- 안정적이고 버그가 적음

#### LTS (장기 지원 버전)
- 2년간 버그 수정 지원
- 스튜디오 및 장기 프로젝트용
- 예: Blender 3.6 LTS

#### Experimental (실험 버전)
- 최신 기능 테스트
- 불안정할 수 있음
- 개발자 및 얼리어답터용

### 3. 설치 과정

#### Windows

**방법 1: 인스톨러 (.msi)**
1. `blender-4.x.x-windows-x64.msi` 다운로드
2. 다운로드한 파일 실행
3. 설치 마법사 따라하기:
   - Install Location 선택
   - Start Menu 바로가기 생성
   - Desktop 바로가기 생성 (선택)
4. Install 클릭
5. 완료 후 Launch Blender

**방법 2: Portable (.zip)**
1. `blender-4.x.x-windows-x64.zip` 다운로드
2. 원하는 폴더에 압축 해제
3. `blender.exe` 실행
4. USB 등에 넣어 이동 가능

**방법 3: Microsoft Store**
1. Microsoft Store 앱 열기
2. "Blender" 검색
3. 설치 (자동 업데이트)

#### macOS

**Intel Mac**
1. `blender-4.x.x-macos-x64.dmg` 다운로드
2. DMG 파일 열기
3. Blender 아이콘을 Applications 폴더로 드래그
4. Applications에서 Blender 실행

**Apple Silicon (M1/M2/M3)**
1. `blender-4.x.x-macos-arm64.dmg` 다운로드
2. 위와 동일한 설치 과정

**첫 실행 시**
1. 우클릭 > Open (또는 Control + 클릭)
2. "확인되지 않은 개발자" 경고 시:
   - System Preferences > Security & Privacy
   - "Open Anyway" 클릭

#### Linux

**Ubuntu/Debian (.deb)**
```bash
# 다운로드
wget https://www.blender.org/download/.../blender-4.x.x-linux-x64.tar.xz

# 압축 해제
tar -xvf blender-4.x.x-linux-x64.tar.xz

# 폴더 이동
sudo mv blender-4.x.x-linux-x64 /opt/blender

# 심볼릭 링크 생성
sudo ln -s /opt/blender/blender /usr/local/bin/blender

# 실행
blender
```

**Snap (권장)**
```bash
sudo snap install blender --classic
```

**Flatpak**
```bash
flatpak install flathub org.blender.Blender
flatpak run org.blender.Blender
```

**AppImage**
1. `.AppImage` 파일 다운로드
2. 실행 권한 부여:
   ```bash
   chmod +x blender-4.x.x-linux-x64.AppImage
   ```
3. 실행:
   ```bash
   ./blender-4.x.x-linux-x64.AppImage
   ```

## 첫 실행 및 설정

### 스플래시 스크린

첫 실행 시 스플래시 화면이 나타납니다:

#### Quick Setup
- **Language**: 한국어 선택
- **Shortcuts**:
  - **Blender** (권장, 기본)
  - Industry Compatible (Maya/Max 스타일)
- **Select With**:
  - Left (왼쪽 클릭 선택)
  - Right (오른쪽 클릭 선택)
- **Spacebar**:
  - Play (애니메이션 재생)
  - Tools (도구 메뉴)
  - Search (검색)
- **Theme**:
  - Blender Dark (기본)
  - Blender Light
  - Custom

#### New File
템플릿 선택:
- **General > General**: 기본 씬
- **Modeling > Sculpting**: 스컬팅 환경
- **Animation**: 애니메이션 작업
- **VFX**: VFX 및 모션 트래킹
- **Video Editing**: 비디오 편집
- **2D Animation**: 2D 애니메이션 (Grease Pencil)

### 초기 인터페이스 둘러보기

```
┌────────────────────────────────────────────────┐
│  Topbar (상단바)                                │
├──────┬─────────────────────────────┬───────────┤
│      │                             │           │
│ Out- │     3D Viewport             │ Properties│
│liner │     (3D 뷰포트)               │           │
│      │                             │           │
├──────┴─────────────────────────────┴───────────┤
│  Timeline (타임라인)                            │
└────────────────────────────────────────────────┘
```

## 초기 환경 설정

### 1. Preferences (환경설정) 접근

**Edit > Preferences** (또는 `F4` > Preferences)

### 2. Interface (인터페이스)

#### Display
- **Resolution Scale**: 1.0 (4K 모니터는 1.5~2.0)
- **Line Width**: Thin/Auto/Thick
- **Tooltip**:
  - Python Tooltips 체크 (스크립트 참고용)

#### Translation
- **Language**: 한국어
- **Translate**: Interface, Tooltips, New Data (선택)

### 3. Input (입력)

#### Keyboard
- **Emulate Numpad**: 숫자 키패드 없는 경우 체크
- **Emulate 3 Button Mouse**: 2버튼 마우스 사용 시 체크

#### Mouse
- **Drag Threshold**: 드래그 감도 (기본: 3px)

#### Tablet
- Wacom 또는 그래픽 태블릿 설정

### 4. System (시스템)

#### Cycles Render Devices
GPU 렌더링 활성화 (매우 중요!)

**NVIDIA (CUDA/OptiX)**
```
Cycles Render Devices: CUDA / OptiX
[✓] GeForce RTX 3080
```

**AMD (HIP)**
```
Cycles Render Devices: HIP
[✓] Radeon RX 6800 XT
```

#### Memory & Limits
- **Undo Steps**: 32 (기본) ~ 256 (메모리 충분 시)
- **Texture Timeout**: 300

### 5. Add-ons (애드온)

기본 추천 애드온:

#### Import-Export
- [✓] **Import-Export: glTF 2.0** (게임 엔진용)
- [✓] **Import-Export: FBX** (Unity, Unreal 등)
- [✓] **Import-Export: Wavefront OBJ**

#### Mesh
- [✓] **Mesh: F2** (빠른 면 생성)
- [✓] **Mesh: LoopTools** (루프 편집 도구)

#### Interface
- [✓] **Interface: Copy Attributes Menu**

#### Rigging
- [✓] **Rigging: Rigify** (자동 리깅)

### 6. Themes (테마)

**Edit > Preferences > Themes**

- **Blender Dark** (기본, 어두운 테마)
- **Blender Light** (밝은 테마)
- 커스텀 색상 조정 가능

### 7. Save & Load (저장 및 로드)

**Edit > Preferences > Save & Load**

- **Auto Save**: 자동 저장 간격 (기본: 2분)
- **Save Versions**: 백업 버전 수 (기본: 2)
- **Recent Files**: 최근 파일 목록 수 (기본: 10)
- **Save Prompt**: 저장 안 한 채 종료 시 경고

### 8. File Paths (파일 경로)

**Edit > Preferences > File Paths**

- **Data > Scripts**: 스크립트 경로
- **Data > Temporary Files**: 임시 파일 경로
- **Render Output**: 기본 렌더 출력 경로
- **Auto Run Python Scripts**: 보안 위험 주의

## 설정 저장

### 현재 설정을 기본값으로 저장
**File > Defaults > Save Startup File**

다음 번 Blender 실행 시 현재 씬과 설정으로 시작됩니다.

### 공장 초기화
**File > Defaults > Load Factory Settings**

모든 설정을 초기 상태로 되돌립니다.

## 업데이트

### 자동 업데이트 확인
**Help > Check for Updates**

### 수동 업데이트
1. 새 버전 다운로드
2. 기존 버전 제거 또는 덮어쓰기
3. 설정은 자동으로 유지됨

**설정 백업 경로:**
- **Windows**: `%APPDATA%\Blender Foundation\Blender\4.x\`
- **macOS**: `~/Library/Application Support/Blender/4.x/`
- **Linux**: `~/.config/blender/4.x/`

## 문제 해결

### Blender가 실행되지 않음
- 그래픽 드라이버 최신 버전 확인
- OpenGL 3.3+ 지원 확인
- `blender --debug-all` (콘솔에서 실행)

### GPU 렌더링이 작동하지 않음
1. 최신 GPU 드라이버 설치
2. Edit > Preferences > System
3. Cycles Render Devices에서 GPU 활성화

### 한글 폰트가 깨짐
1. Edit > Preferences > Interface
2. Text Rendering > International Fonts 확인
3. 시스템 한글 폰트 설치 확인

### 저장 파일이 열리지 않음
- Blender 버전 확인 (하위 호환성 제한적)
- File > Recover > Auto Save 사용

## 다음 단계

설치를 완료했다면:
- Blender 인터페이스 익히기
- 기본 네비게이션 배우기
- 첫 3D 오브젝트 만들기

## 유용한 리소스

- **공식 매뉴얼**: https://docs.blender.org/
- **Blender Cloud**: https://cloud.blender.org/
- **커뮤니티**: https://blender.community/
- **Q&A**: https://blender.stackexchange.com/
- **한국 커뮤니티**: https://blenderkorea.org/

## 요약

- ✅ 시스템 요구사항 확인
- ✅ Blender 다운로드 및 설치
- ✅ 첫 실행 및 초기 설정
- ✅ GPU 렌더링 활성화
- ✅ 필수 애드온 활성화
- ✅ 기본 환경설정 완료

Blender 설치를 완료했습니다!
