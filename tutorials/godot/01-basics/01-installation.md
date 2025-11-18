# Godot Engine 설치하기

## 목차
1. [시스템 요구사항](#시스템-요구사항)
2. [다운로드 및 설치](#다운로드-및-설치)
3. [첫 실행](#첫-실행)
4. [프로젝트 매니저 이해하기](#프로젝트-매니저-이해하기)

## 시스템 요구사항

### 최소 요구사항
- **운영체제**: Windows 7, macOS 10.12, Linux (64-bit)
- **프로세서**: x86_64 또는 ARM64
- **메모리**: 2 GB RAM
- **그래픽**: OpenGL 3.3 / DirectX 11 / Vulkan 1.0 지원 GPU
- **저장공간**: 200 MB

### 권장 요구사항
- **운영체제**: Windows 10, macOS 11+, Ubuntu 20.04+
- **프로세서**: 멀티코어 프로세서
- **메모리**: 4 GB RAM 이상
- **그래픽**: 전용 GPU
- **저장공간**: 1 GB (프로젝트 파일 포함)

## 다운로드 및 설치

### 1. 공식 웹사이트 접속
- https://godotengine.org/download 접속
- 최신 안정(Stable) 버전 선택 권장

### 2. 버전 선택
두 가지 버전 중 선택:

#### Standard 버전
- 일반적인 게임 개발에 적합
- C#을 사용하지 않는 경우
- 파일 크기가 작음
- GDScript, GDNative 지원

#### .NET (Mono) 버전
- C# 스크립팅이 필요한 경우
- .NET Framework 필요
- Unity에서 전환하는 개발자에게 적합
- 파일 크기가 더 큼

### 3. 설치 과정

#### Windows
1. `.exe` 파일 다운로드
2. 압축 해제 (설치 프로그램 아님)
3. 원하는 폴더에 실행 파일 배치
4. `Godot_v4.x-stable_win64.exe` 실행
5. (선택) 바로가기 생성

#### macOS
1. `.dmg` 또는 `.zip` 파일 다운로드
2. Applications 폴더로 이동
3. 처음 실행 시 "확인되지 않은 개발자" 경고 시:
   - System Preferences > Security & Privacy
   - "Open Anyway" 클릭

#### Linux
1. `.tar.xz` 파일 다운로드
2. 압축 해제:
   ```bash
   tar -xvf Godot_v4.x-stable_linux.x86_64.tar.xz
   ```
3. 실행 권한 부여:
   ```bash
   chmod +x Godot_v4.x-stable_linux.x86_64
   ```
4. 실행:
   ```bash
   ./Godot_v4.x-stable_linux.x86_64
   ```

## 첫 실행

### 초기 설정
1. Godot 실행
2. 프로젝트 매니저 창 표시
3. 언어 설정 (Editor > Editor Settings > Interface > Editor Language)
4. 에디터 테마 설정 (선택사항)

### 에디터 언어 변경
1. 프로젝트 매니저에서 상단 메뉴 "Editor" 클릭
2. "Editor Settings" 선택
3. "Interface" > "Editor" > "Editor Language" 에서 "한국어" 선택
4. Godot 재시작

## 프로젝트 매니저 이해하기

### 주요 기능

#### 1. 프로젝트 목록
- 기존 프로젝트 표시
- 프로젝트 경로 확인
- 마지막 수정 날짜 표시

#### 2. 새 프로젝트 생성
- "New Project" 버튼 클릭
- 프로젝트 이름 지정
- 저장 경로 선택
- 렌더러 선택:
  - **Forward+**: 최고 품질, 데스크톱 게임
  - **Mobile**: 모바일 기기 최적화
  - **Compatibility**: 구형 하드웨어 지원

#### 3. 프로젝트 가져오기
- "Import" 버튼 클릭
- `project.godot` 파일 선택
- 기존 Godot 프로젝트 불러오기

#### 4. 프로젝트 관리
- **Edit**: 프로젝트 열기
- **Run**: 프로젝트 직접 실행
- **Scan**: 프로젝트 폴더 스캔
- **Remove**: 목록에서 제거 (파일 삭제 아님)

### 프로젝트 매니저 설정

#### 에디터 설정 접근
- Editor > Editor Settings
- 주요 설정 항목:
  - **Text Editor**: 코드 편집기 설정
  - **External Editor**: 외부 편집기 연동 (VS Code 등)
  - **Auto Import**: 자동 임포트 설정

## 다음 단계

설치가 완료되었습니다! 다음 튜토리얼에서는:
- Godot 인터페이스 탐색
- 첫 프로젝트 생성
- 기본 씬(Scene) 만들기

## 문제 해결

### 실행이 안 될 때
- 그래픽 드라이버 최신 버전 업데이트
- OpenGL/Vulkan 지원 확인
- 바이러스 백신 예외 추가

### 한글 입력 문제
- IME 설정 확인
- OS별 입력기 설정 확인

### 권한 오류 (Linux/macOS)
- 실행 권한 확인: `chmod +x`
- 관리자 권한으로 실행하지 않기 (권장하지 않음)

## 유용한 링크
- [공식 문서](https://docs.godotengine.org/)
- [커뮤니티 포럼](https://godotengine.org/community)
- [Q&A](https://ask.godotengine.org/)
