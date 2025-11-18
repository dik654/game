# 게임 빌드 및 배포 완벽 가이드

## 목차
1. [Export 준비](#export-준비)
2. [Export Template 설치](#export-template-설치)
3. [플랫폼별 Export](#플랫폼별-export)
4. [최적화](#최적화)
5. [배포 및 퍼블리싱](#배포-및-퍼블리싱)

## Export 준비

### 프로젝트 점검 체크리스트

```
✓ 게임이 정상 작동하는지 테스트
✓ 모든 에러/경고 수정
✓ 리소스 경로 확인 (res:// 사용)
✓ 게임 아이콘 준비
✓ 버전 번호 설정
✓ 크레딧 및 라이선스 준비
```

### 게임 아이콘 준비

**필요한 아이콘 크기:**
```
Windows:
  - icon.ico (256x256, 128x128, 64x64, 48x48, 32x32, 16x16)

macOS:
  - icon.icns (1024x1024, 512x512, 256x256, 128x128, 64x64, 32x32, 16x16)

Linux:
  - icon.png (512x512 권장)

Android:
  - xxxhdpi: 192x192
  - xxhdpi: 144x144
  - xhdpi: 96x96
  - hdpi: 72x72
  - mdpi: 48x48

iOS:
  - 1024x1024 (App Store)
  - 180x180, 120x120, 87x87, 80x80, 60x60, 58x58, 40x40, 29x29

Web:
  - favicon.png (256x256)
```

**아이콘 생성 도구:**
- Online: https://realfavicongenerator.net/
- GIMP/Photoshop으로 직접 생성

## Export Template 설치

### 자동 설치 (권장)

```
단계별:
1. Editor 메뉴 클릭
2. "Manage Export Templates" 선택
3. "Download and Install" 버튼 클릭
4. 진행률 표시
5. 완료 후 "Close" 클릭

경로:
  Windows: %APPDATA%\Godot\export_templates\4.x.stable\
  macOS: ~/Library/Application Support/Godot/export_templates/
  Linux: ~/.local/share/godot/export_templates/
```

### 수동 설치

```
1. https://godotengine.org/download 접속
2. "Export templates" 다운로드
3. .tpz 파일 다운로드
4. Editor > Manage Export Templates
5. "Install from File" 클릭
6. .tpz 파일 선택
```

## 플랫폼별 Export

### Windows (.exe)

#### 1. Export Preset 추가

```
단계별:
1. Project 메뉴
2. "Export" 클릭
3. "Add..." 버튼
4. "Windows Desktop" 선택
5. 이름: "Windows" (기본값)
```

#### 2. 기본 설정

**Options > Custom Template:**
```
Release: (비워둠 - 기본 템플릿 사용)
Debug: (비워둠)
```

**Options > Binary Format:**
```
64 Bits: On (권장)
32 Bits: Off (구형 시스템 지원 시 On)

Embed PCK: On
  - On: 실행 파일 하나로 (권장)
  - Off: .exe + .pck 파일 분리
```

**Application:**
```
Icon: icon.ico 파일 선택
File Version: 1.0.0
Product Version: 1.0.0
Company Name: 회사/개발자 이름
Product Name: 게임 이름
File Description: 게임 설명
Copyright: Copyright © 2025 ...
Trademarks: (비워둠)
```

**Options > Texture Format:**
```
S3TC BPTC: On (기본, 데스크톱)
ETC2 ASTC: Off
```

**Options > Codesign:**
```
Enable: Off (서명 없음)
  또는
Enable: On
  Identity: 인증서 선택
  Password: 비밀번호
```

#### 3. Export

```
1. "Export Project" 버튼 클릭
2. 저장 위치 선택
   예: C:\Exports\MyGame\MyGame.exe
3. 파일명 입력: MyGame.exe
4. "Save" 클릭

결과:
  MyGame.exe 생성!
```

#### 4. 테스트

```
1. MyGame.exe 더블클릭
2. 게임이 정상 실행되는지 확인
3. 세이브/로드 테스트
4. 전체화면/창모드 테스트
5. 컨트롤러 테스트 (있는 경우)
```

### macOS (.app)

#### 1. Export Preset 추가

```
Project > Export > Add > macOS
```

#### 2. 설정

**Application:**
```
Icon: icon.icns
Bundle Identifier: com.yourcompany.yourgame
  (역방향 도메인 형식)

Signature: (비워둠 또는 서명)
App Category: games
  (App Store용)
```

**Options > Architectures:**
```
Intel (x86_64): On
Apple Silicon (arm64): On
  - Universal binary 생성 (둘 다 On)
```

**Notarization (공증):**
```
Apple ID: your@email.com
App Password: (App-specific password)
Team ID: (Apple Developer Team ID)

주의: 배포 시 필수!
```

#### 3. Export

```
Export Project > MyGame.app
```

#### 4. 공증 (Notarization)

macOS 10.15+ 배포 시 필수

```bash
# 터미널에서
xcrun notarytool submit MyGame.zip \
  --apple-id "your@email.com" \
  --password "app-specific-password" \
  --team-id "TEAM_ID"

# 확인
xcrun stapler staple MyGame.app
```

### Linux (.x86_64)

#### 1. Export Preset

```
Project > Export > Add > Linux/X11
```

#### 2. 설정

**Options:**
```
64 Bits: On
32 Bits: Off

Embed PCK: On

Texture Format:
  S3TC BPTC: On
```

#### 3. Export

```
Export Project > MyGame.x86_64
```

#### 4. 실행 권한 부여

```bash
chmod +x MyGame.x86_64
./MyGame.x86_64
```

### Android (.apk)

#### 1. Android SDK 설치

**Editor > Editor Settings > Export > Android:**

```
Android SDK Path: SDK 경로
  예: C:\Android\SDK

필수 구성요소:
  - Android SDK Tools
  - Android SDK Platform-Tools
  - Android SDK Build-Tools
  - Android NDK
```

**자동 설치:**
```
1. Godot 4.x부터 "Download Android SDK" 버튼
2. 자동 다운로드 및 설치
```

#### 2. Keystore 생성 (첫 배포 시)

```bash
keytool -genkey -v \
  -keystore mygame.keystore \
  -alias mygame \
  -keyalg RSA -keysize 2048 \
  -validity 10000

정보 입력:
  비밀번호: (안전하게 보관!)
  이름, 조직, 지역 등
```

#### 3. Export Preset

```
Project > Export > Add > Android
```

#### 4. 설정

**Options > Keystore:**
```
Debug Keystore: (자동 생성)
Release Keystore: mygame.keystore
Release User: mygame
Release Password: (keystore 비밀번호)
```

**Options > Architectures:**
```
armeabi-v7a: On (32-bit ARM)
arm64-v8a: On (64-bit ARM, 필수!)
x86: Off
x86_64: Off
```

**Options > Permissions:**
```
필요한 권한만 체크:
  - INTERNET (온라인 기능)
  - ACCESS_NETWORK_STATE
  - WRITE_EXTERNAL_STORAGE (세이브)
  - VIBRATE (진동)
```

**Options > Screen:**
```
Orientation: Landscape 또는 Portrait
Support: Phone and Tablet
```

**Application:**
```
Package: com.yourcompany.yourgame
Version Name: 1.0
Version Code: 1 (증가 필수!)
```

#### 5. Export

```
Export Project > MyGame.apk

또는

Export AAB:
  - Google Play 업로드용
  - Export > MyGame.aab
```

#### 6. 테스트

```
실제 기기에 설치:
1. USB 디버깅 활성화
2. adb install MyGame.apk
3. 테스트
```

### iOS (.ipa)

#### 1. 준비물

```
필수:
  - macOS (Xcode 필요)
  - Apple Developer Account ($99/년)
  - iOS 기기 (테스트용)
```

#### 2. Export Preset

```
Project > Export > Add > iOS
```

#### 3. 설정

**Application:**
```
Bundle Identifier: com.yourcompany.yourgame
  (App Store Connect에서 등록)

Version: 1.0
```

**Options > Architectures:**
```
arm64: On
```

**Required Icons:**
```
App Icon (1024x1024)
여러 크기 자동 생성
```

#### 4. Xcode로 Export

```
1. Export Project > iOS_Project
   (폴더로 export)
2. Xcode에서 iOS_Project 열기
3. Signing & Capabilities:
   - Team 선택
   - Provisioning Profile 설정
4. Archive
5. Upload to App Store
```

### Web (HTML5)

#### 1. Export Preset

```
Project > Export > Add > Web
```

#### 2. 설정

**Options:**
```
Export Type:
  - Regular: 일반
  - Threads: SharedArrayBuffer 사용 (고성능)
  - GDNATIVE: GDNative 플러그인 사용

Head Include: (custom HTML head)
```

**HTML:**
```
Custom HTML Shell: (커스텀 템플릿)
  기본: (비워둠)

Canvas Resize Policy:
  - None: 크기 고정
  - Project: 프로젝트 설정 사용
  - Adaptive: 브라우저 크기에 맞춤
```

**Options > Progressive Web App:**
```
Enabled: On
  - PWA로 설치 가능

Offline Page: (오프라인 시 표시 페이지)
Icon 144x144: (홈 화면 아이콘)
Icon 180x180:
Icon 512x512:
Background Color: #000000
```

#### 3. Export

```
Export Project > web/ (폴더)

결과:
  web/
  ├── index.html
  ├── MyGame.wasm
  ├── MyGame.pck
  ├── MyGame.js
  └── ...
```

#### 4. 테스트 (로컬)

```
Python 3 사용:
cd web/
python -m http.server 8000

브라우저:
  http://localhost:8000
```

#### 5. 배포

**itch.io (권장):**
```
1. itch.io 계정 생성
2. New Project
3. "HTML" 선택
4. web/ 폴더를 ZIP으로 압축
5. Upload
6. "This file will be played in the browser" 체크
7. Save
```

**자체 호스팅:**
```
CORS 헤더 필수:
  Cross-Origin-Opener-Policy: same-origin
  Cross-Origin-Embedder-Policy: require-corp

.htaccess (Apache):
  Header set Cross-Origin-Opener-Policy "same-origin"
  Header set Cross-Origin-Embedder-Policy "require-corp"

nginx:
  add_header Cross-Origin-Opener-Policy "same-origin";
  add_header Cross-Origin-Embedder-Policy "require-corp";
```

## 최적화

### 텍스처 압축

**Project Settings > Rendering > Textures:**

```
Vram Compression > Import S3TC BPTC: On (데스크톱)
Vram Compression > Import ETC2 ASTC: On (모바일)

자동 압축:
  - PNG → S3TC (데스크톱)
  - PNG → ETC2 (모바일)
```

### 파일 크기 줄이기

**Export 설정:**
```
Options > Resources:
  Export Mode: Export selected resources
    또는
  Export Mode: Export all resources in project

  Filter to export non-resource files: *.txt, *.json
```

**불필요한 파일 제외:**
```
.import/
.godot/
*.blend (Blender 원본)
*.psd (Photoshop 원본)
```

### PCK 파일 암호화

**Export > Encryption:**
```
Encrypt Exported PCK: On
Encryption Key: (32자 Hex)
  예: 1234567890abcdef1234567890abcdef

주의: 키 분실 시 복구 불가!
```

### 성능 최적화

**Project Settings > Rendering:**

```
Renderer: Forward+ (데스크톱)
        또는 Mobile (모바일)

Textures > Canvas Textures > Default Texture Filter:
  Linear Mipmap (3D)
  Nearest (픽셀 아트)

Shadows:
  Positional Shadow Atlas Size: 2048 (모바일 1024)

Quality:
  2D > Use Pixel Snap: On (픽셀 아트)
  3D > MSAA: 2x 또는 4x
```

## 배포 및 퍼블리싱

### Steam

**준비:**
```
1. Steamworks SDK 다운로드
2. 게임 등록 ($100 fee)
3. App ID 받기
```

**Godot 설정:**
```
GodotSteam 플러그인 사용:
  https://github.com/Gramps/GodotSteam

또는

GDNative Steam SDK
```

**빌드:**
```
1. Windows/Linux/Mac 빌드
2. Depots 설정
3. SteamPipe로 업로드
4. Store 페이지 작성
5. 출시!
```

### itch.io

```
1. https://itch.io 계정
2. Create new project
3. Kind of project: Downloadable
4. 파일 업로드:
   - Windows: MyGame.exe
   - Linux: MyGame.x86_64
   - Mac: MyGame.app
   - Web: web.zip
5. 가격 설정 (무료 또는 유료)
6. Publish
```

### Google Play

```
1. Google Play Console 등록 ($25 one-time)
2. Create app
3. Store listing 작성:
   - 스크린샷 (최소 2장)
   - 아이콘
   - 설명
4. Release:
   - Internal testing
   - Closed testing
   - Open testing
   - Production
5. APK/AAB 업로드
6. Submit for review
```

### App Store

```
1. App Store Connect
2. New App
3. Bundle ID 설정
4. Version 정보
5. Build 업로드 (Xcode)
6. Screenshot (여러 크기)
7. Privacy Policy
8. Age Rating
9. Submit for Review
```

### Epic Games Store

```
1. Epic Developer Portal
2. Product 등록
3. Store 설정
4. Build 업로드
5. Release 날짜 설정
```

## 체크리스트

### 출시 전

```
✓ 모든 플랫폼에서 테스트
✓ 크래시/버그 수정
✓ 세이브/로드 작동
✓ 컨트롤러 지원 테스트
✓ 해상도 변경 테스트
✓ 볼륨 조절 테스트
✓ 전체화면/창모드 전환
✓ 로딩 시간 확인
✓ 메모리 사용량 확인
✓ 크레딧 및 라이선스 포함
```

### 출시 후

```
✓ 사용자 피드백 모니터링
✓ 버그 리포트 확인
✓ 패치 준비
✓ 소셜 미디어 홍보
✓ 리뷰 요청
✓ 업데이트 계획
```

## 요약

- ✅ Export Template 설치
- ✅ Windows/macOS/Linux 빌드
- ✅ Android/iOS 빌드
- ✅ Web 빌드
- ✅ Steam/itch.io 배포
- ✅ 최적화 기법

게임 빌드 및 배포 완전 마스터!
