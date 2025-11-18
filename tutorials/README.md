# Godot & Blender 완전 튜토리얼

Godot Engine과 Blender를 기초부터 마스터 레벨까지 학습할 수 있는 종합 튜토리얼입니다.

## 📚 목차

- [Godot Engine 튜토리얼](#godot-engine-튜토리얼)
- [Blender 튜토리얼](#blender-튜토리얼)
- [통합 워크플로우](#통합-워크플로우)
- [학습 가이드](#학습-가이드)

---

## 🎮 Godot Engine 튜토리얼

### 01. 기초 (Basics)

완전 초보자를 위한 Godot 시작하기

- [01. 설치](godot/01-basics/01-installation.md)
  - 시스템 요구사항
  - 다운로드 및 설치
  - 첫 실행
  - 프로젝트 매니저

- [02. 인터페이스](godot/01-basics/02-interface.md)
  - 메인 화면 구성
  - 뷰포트 사용법
  - 씬 도크
  - 파일시스템
  - 인스펙터
  - 단축키

- [03. 노드와 씬](godot/01-basics/03-nodes-and-scenes.md)
  - 노드 시스템 이해
  - 씬 구조
  - 계층 구조
  - 인스턴싱
  - 씬 재사용

- [04. 첫 프로젝트](godot/01-basics/04-first-project.md)
  - 프로젝트 생성
  - 플레이어 캐릭터 만들기
  - 움직임 구현
  - 물리 엔진 기초
  - 게임 실행

- [05. GDScript 기초](godot/01-basics/05-gdscript-basics.md)
  - 변수와 데이터 타입
  - 함수
  - 제어문
  - 연산자
  - 내장 함수

### 02. 중급 (Intermediate)

게임 개발의 핵심 개념

- [01. 시그널과 이벤트](godot/02-intermediate/01-signals-and-events.md)
  - 시그널 시스템
  - 노드 간 통신
  - 커스텀 시그널
  - 실전 패턴

- [02. 씬 관리](godot/02-intermediate/02-scene-management.md)
  - 씬 전환
  - SceneTree
  - 로딩 전략
  - 전환 효과
  - 데이터 전달

- 03. 입력 시스템 (예정)
- 04. 리소스 관리 (예정)
- 05. UI 시스템 (예정)

### 03. 고급 (Advanced)

전문적인 게임 개발 기술

- [01. 물리 엔진](godot/03-advanced/01-physics-engine.md)
  - 물리 바디 타입
  - 충돌 레이어
  - 레이캐스팅
  - 조인트
  - 고급 물리

- 02. 애니메이션 시스템 (예정)
- 03. 셰이더 프로그래밍 (예정)
- 04. 상태 머신 (예정)
- 05. AI 및 내비게이션 (예정)

### 04. 전문가 (Expert)

프로덕션 레벨의 최적화와 고급 기술

- 01. 성능 최적화 (예정)
- 02. 멀티플레이어 네트워킹 (예정)
- 03. 플러그인 개발 (예정)
- 04. 에디터 확장 (예정)
- 05. C# 통합 (예정)

---

## 🎨 Blender 튜토리얼

### 01. 기초 (Basics)

3D 아트의 첫 걸음

- [01. 설치](blender/01-basics/01-installation.md)
  - 시스템 요구사항
  - 다운로드 및 설치
  - GPU 렌더링 설정
  - 필수 애드온

- [02. 인터페이스와 네비게이션](blender/01-basics/02-interface-and-navigation.md)
  - 인터페이스 구조
  - 3D 뷰포트 네비게이션
  - 에디터 타입
  - 작업 공간
  - 필수 단축키

- 03. 기본 오브젝트 (예정)
- 04. 변환과 편집 (예정)
- 05. 첫 3D 모델 (예정)

### 02. 중급 (Intermediate)

전문적인 3D 모델링

- [01. 모델링 기초](blender/02-intermediate/01-modeling-basics.md)
  - Edit Mode 완벽 가이드
  - 기본 모델링 도구
  - 모디파이어 시스템
  - 실전 프로젝트

- 02. 재질과 텍스처 (예정)
- 03. UV 언래핑 (예정)
- 04. 셰이더 노드 (예정)
- 05. 라이팅 기초 (예정)

### 03. 고급 (Advanced)

애니메이션과 리깅

- 01. 애니메이션 원리 (예정)
- 02. 리깅 시스템 (예정)
- 03. 고급 라이팅 (예정)
- 04. 렌더링 최적화 (예정)
- 05. 컴포지팅 (예정)

### 04. 전문가 (Expert)

프로페셔널 워크플로우

- 01. 스컬팅 (예정)
- 02. 시뮬레이션 (예정)
- 03. 지오메트리 노드 (예정)
- 04. 그리스 펜슬 (예정)
- 05. Python 스크립팅 (예정)

---

## 🔄 통합 워크플로우

Godot와 Blender를 함께 사용하기

### Blender → Godot 파이프라인
1. **모델링**: Blender에서 3D 모델 제작
2. **텍스처**: UV 언래핑 및 텍스처 베이킹
3. **애니메이션**: 캐릭터 리깅 및 애니메이션
4. **익스포트**:
   - `.gltf` / `.glb` (권장)
   - `.fbx` (대안)
   - `.obj` (정적 메시만)
5. **임포트**: Godot에서 사용

### 권장 익스포트 설정 (Blender)
```
File > Export > glTF 2.0
- Format: glTF Binary (.glb)
- Include: Selected Objects
- Transform: +Y Up
- Geometry: Apply Modifiers
- Animation: Animations checked
```

### Godot 임포트 설정
```
임포트 도크에서:
- Root Type: Node3D
- Root Name: 모델명
```

---

## 📖 학습 가이드

### 권장 학습 순서

#### 완전 초보자
1. **Godot 기초** (1-2주)
   - 01-05 모두 학습
   - 간단한 2D 게임 제작

2. **Blender 기초** (1-2주)
   - 인터페이스 익히기
   - 간단한 3D 모델 제작

3. **통합 연습** (1주)
   - Blender에서 모델 제작
   - Godot에 임포트
   - 간단한 3D 씬 구성

#### 게임 개발 집중
1. Godot 기초 → 중급 → 고급
2. Blender는 필요한 부분만 학습
3. 에셋 스토어 활용 고려

#### 3D 아트 집중
1. Blender 기초 → 중급 → 고급 → 전문가
2. Godot는 기초만 학습하여 포트폴리오 뷰어 제작
3. 렌더링 및 애니메이션 심화

### 학습 팁

#### Godot
- 매일 30분씩 실습
- 작은 프로젝트를 완성하는 것이 중요
- 공식 문서 적극 활용
- 커뮤니티 참여 (Discord, Reddit)

#### Blender
- 단축키 암기 필수
- 유튜브 튜토리얼 병행
- 매일 간단한 모델 하나씩 제작
- 렌더링 결과물 공유하여 피드백 받기

### 프로젝트 아이디어

#### 초급
- 2D 플랫포머
- 탑다운 슈터
- 퍼즐 게임

#### 중급
- 3D 어드벤처
- 인벤토리 시스템이 있는 RPG
- 멀티플레이어 게임

#### 고급
- 오픈월드 게임
- 프로시저럴 생성 시스템
- VR/AR 게임

---

## 🔗 유용한 리소스

### Godot
- [공식 문서](https://docs.godotengine.org/)
- [Q&A](https://ask.godotengine.org/)
- [Discord](https://discord.gg/godotengine)
- [Reddit](https://reddit.com/r/godot)
- [YouTube - GDQuest](https://www.youtube.com/c/gdquest)

### Blender
- [공식 매뉴얼](https://docs.blender.org/)
- [Blender Artists](https://blenderartists.org/)
- [Blender Stack Exchange](https://blender.stackexchange.com/)
- [YouTube - Blender Guru](https://www.youtube.com/user/AndrewPPrice)
- [YouTube - CG Geek](https://www.youtube.com/user/Blenderfan93)

### 에셋
- [OpenGameArt](https://opengameart.org/)
- [Kenney Assets](https://kenney.nl/assets)
- [Poly Haven](https://polyhaven.com/) (텍스처, HDRI, 모델)
- [Mixamo](https://www.mixamo.com/) (캐릭터, 애니메이션)

---

## 🤝 기여하기

이 튜토리얼은 오픈소스 프로젝트입니다.

- 오류 발견 시 Issue 생성
- 개선 사항 제안
- 추가 튜토리얼 작성
- 번역 기여

---

## 📝 라이선스

이 튜토리얼의 모든 내용은 학습 목적으로 자유롭게 사용할 수 있습니다.

---

## ✨ 업데이트 로그

### 2025-11-18
- ✅ Godot 기초 튜토리얼 5개 완성
- ✅ Godot 중급 튜토리얼 2개 완성
- ✅ Godot 고급 튜토리얼 1개 완성
- ✅ Blender 기초 튜토리얼 2개 완성
- ✅ Blender 중급 튜토리얼 1개 완성
- ✅ 메인 README 작성

### 예정
- Godot: 입력 시스템, UI 시스템, 애니메이션
- Blender: 재질, 텍스처, 라이팅, 리깅
- 통합 워크플로우 심화 가이드

---

**Happy Creating! 🎮🎨**

시작이 반입니다. 하나씩 차근차근 학습하세요!
