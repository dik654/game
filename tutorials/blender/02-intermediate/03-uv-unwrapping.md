# UV 언래핑 완벽 가이드

## 목차
1. [UV 언래핑이란?](#uv-언래핑이란)
2. [UV 에디터](#uv-에디터)
3. [언래핑 방법](#언래핑-방법)
4. [심(Seam) 배치 전략](#심seam-배치-전략)
5. [게임 에셋 UV 최적화](#게임-에셋-uv-최적화)

## UV 언래핑이란?

### 개념
3D 오브젝트를 2D 평면으로 펼치는 과정

```
3D 모델         언래핑         2D UV Map
  ┌─┐            →           ┌─────────┐
  │ │                        │  ┌─┐    │
  │ │                        │  │ │    │
  └─┘                        │  └─┘    │
                             └─────────┘
```

### UV 좌표
```
V (세로)
↑
1 ┌───────┐
  │       │
  │       │
0 └───────┘→ U (가로)
  0       1
```

### 왜 필요한가?
- 텍스처를 3D 모델에 정확히 매핑
- 텍스처 페인팅
- 베이킹
- 게임 엔진 호환성

## UV 에디터

### UV Editing 작업공간

**Topbar > UV Editing**

```
┌──────────────┬──────────────┐
│  UV Editor   │ 3D Viewport  │
│  (2D)        │  (3D)        │
│              │              │
└──────────────┴──────────────┘
```

### UV 에디터 인터페이스

#### 선택 모드
```
1: Vertex (버텍스)
2: Edge (엣지)
3: Face (페이스)
4: Island (아일랜드 - 연결된 UV 그룹)
```

#### 보기 옵션
```
- UV 그리드
- Texture 미리보기
- Stretch Overlay (늘어남 표시)
```

## 언래핑 방법

### 1. Smart UV Project

가장 간단한 자동 언래핑

```
Edit Mode
A: 전체 선택
U: UV 메뉴
> Smart UV Project
  - Angle Limit: 66° (기본)
  - Island Margin: 0.02
OK
```

**장점:**
- 빠름
- 자동

**단점:**
- 많은 조각으로 분리됨
- 최적화 부족

**용도:**
- 빠른 테스트
- 복잡한 오브젝트

### 2. Unwrap (심 기반)

가장 많이 사용하는 방법

```
1. Edit Mode
2. Edge Select (2)
3. 심(Seam) 마킹:
   - 엣지 선택
   - Ctrl + E > Mark Seam (빨간선)
4. A: 전체 선택
5. U > Unwrap
```

**장점:**
- 정확한 제어
- 최적화 가능
- 늘어남 최소화

**단점:**
- 시간 소요
- 심 배치 전략 필요

### 3. Cube Projection

큐브 형태에 적합

```
A: 전체 선택
U > Cube Projection
```

**용도:**
- 박스, 건물
- 각진 오브젝트

### 4. Cylinder Projection

원기둥 형태

```
A: 전체 선택
U > Cylinder Projection
```

**용도:**
- 캐릭터 팔다리
- 기둥, 파이프

### 5. Sphere Projection

구 형태

```
A: 전체 선택
U > Sphere Projection
```

**용도:**
- 머리
- 공
- 둥근 오브젝트

## 심(Seam) 배치 전략

### 기본 원칙

#### 1. 최소한의 심
- 꼭 필요한 곳만
- 늘어남 방지

#### 2. 잘 안 보이는 곳
- 뒷면
- 아래쪽
- 숨겨진 부분

#### 3. 자연스러운 경계
- 재질 경계
- 색상 변화 지점

### 캐릭터 UV 심 배치

```
머리:
- 뒷머리 중앙 세로선
- 목 아래 가로선

몸통:
- 옆구리 세로선
- 팔 연결부

팔:
- 팔 안쪽 세로선

다리:
- 다리 안쪽 세로선
```

### 하드 서페이스 심 배치

```
기계 부품:
- 숨겨진 엣지
- 분리 가능한 부분
- 대칭선 (미러링 시)
```

## 언래핑 실습

### 예제 1: 심플 큐브

```
1. Cube 생성

2. Edit Mode
   Tab

3. Edge Select
   2

4. 심 마킹:
   Alt + Click: 엣지 루프 선택
   상단 4개 엣지 선택
   Ctrl + E > Mark Seam

   하단 4개 엣지도 동일

5. 언래핑:
   A: 전체 선택
   U > Unwrap

6. UV Editor 확인:
   정육면체가 십자가 모양으로 펼쳐짐
```

### 예제 2: 실린더 (캐릭터 팔)

```
1. Cylinder 생성
   Shift + A > Mesh > Cylinder

2. Edit Mode

3. 심 마킹:
   Edge Select (2)
   Alt + Click: 옆면 세로 엣지 루프
   Ctrl + E > Mark Seam

   상단, 하단 원형 엣지도 마킹

4. 언래핑:
   A: 전체 선택
   U > Unwrap

5. UV Editor:
   - 옆면이 직사각형으로
   - 상/하단이 원으로 펼쳐짐
```

### 예제 3: UV 구 (캐릭터 머리)

```
1. UV Sphere 생성

2. Edit Mode

3. 심 마킹:
   - 정면에서 뒤로 가는 세로 엣지 루프
   - Alt + Click으로 선택
   - Ctrl + E > Mark Seam

4. 언래핑:
   U > Unwrap

5. 결과:
   지구본처럼 펼쳐짐
```

## UV 편집 도구

### 선택 & 이동

```
G: 이동 (Grab)
S: 크기 조절 (Scale)
R: 회전 (Rotate)

G > X/Y: 축 고정 이동
```

### 정렬

```
Ctrl + A: Align
  - Align X
  - Align Y
  - Straighten
  - Distribute
```

### 웰드(Weld)

```
V: Stitch (바느질 - UV 병합)
Alt + V: Unweld (분리)
```

### 패킹

```
A: 전체 선택
UV > Pack Islands

옵션:
- Rotate: 회전 허용
- Margin: 간격
```

### 펼치기 & 최적화

```
Ctrl + V: Pin (고정)
Alt + P: Unpin

UV > Minimize Stretch
  늘어남 최소화

UV > Average Island Scale
  아일랜드 크기 균일화
```

## 게임 에셋 UV 최적화

### 1. 텍스처 공간 활용

#### 균일한 텍스처 밀도
```
중요한 부분: 큰 UV 공간
덜 중요한 부분: 작은 UV 공간

예: 캐릭터
- 얼굴: 30%
- 몸: 40%
- 팔다리: 30%
```

#### UV 패킹
```
UV > Pack Islands
- Rotate: On
- Margin: 0.01 (최소)

UV 공간을 빈틈없이 채우기
```

### 2. 아틀라스(Atlas) 생성

여러 오브젝트를 하나의 텍스처에

```
1. 모든 오브젝트 선택
2. Ctrl + J: Join
3. 각 오브젝트 영역 언래핑
4. UV > Pack Islands
5. 하나의 텍스처로 베이킹
```

### 3. 타일 텍스처

반복 패턴 사용

```
1. UV Scale 조정:
   S > 10: 10배 타일링

2. Texture 설정:
   Repeat: Enabled

용도:
- 벽
- 바닥
- 천장
```

### 4. 대칭 UV

메모리 절약

```
1. 모델링 시 Mirror 사용
2. UV도 미러:
   - 한쪽만 언래핑
   - U > Unwrap
   - UV Editor에서 S > X > -1 (반전)
   - 같은 텍스처 영역 공유
```

### 5. 트림 시트(Trim Sheet)

모듈러 에셋

```
하나의 텍스처에 여러 부품:
┌────────────┐
│ 목재 │ 금속 │
├────────────┤
│ 돌  │ 벽돌 │
└────────────┘

각 부품이 해당 영역에 UV 배치
```

## 실전 프로젝트

### 프로젝트 1: 나무 상자

```
1. Cube 생성

2. 심 마킹:
   - 수직 4개 엣지 (모서리)
   - Ctrl + E > Mark Seam

3. 언래핑:
   U > Unwrap

4. UV 정리:
   - UV Editor에서 십자 배치
   - 각 면 정렬
   - Pack Islands

5. 텍스처 적용:
   - Wood 텍스처
   - 방향 확인
```

### 프로젝트 2: 캐릭터 머리

```
1. UV Sphere로 시작

2. 얼굴 모델링

3. 심 마킹:
   - 뒷머리 중앙 세로선
   - 목 아래 가로선
   - Mark Seam

4. 언래핑:
   U > Unwrap

5. UV 최적화:
   - 얼굴 부분 크게
   - 뒷머리 작게
   - Pack Islands

6. 텍스처 페인팅:
   - Texture Paint 작업공간
   - 직접 그리기
```

### 프로젝트 3: 무기 (검)

```
1. 검 모델링 완성

2. 부분별 심:
   칼날:
   - 칼날 측면 엣지

   손잡이:
   - 뒷면 세로선

   가드:
   - 숨은 부분

3. 언래핑:
   - 각 부분 선택
   - U > Unwrap

4. UV 배치:
   - 칼날: 50%
   - 손잡이: 30%
   - 가드: 20%
   - Pack Islands

5. 텍스처:
   - Metal 텍스처
   - Leather 텍스처 (손잡이)
```

### 프로젝트 4: 건물

```
1. 건물 모델링

2. 타일 텍스처 사용:
   - 벽: Brick 텍스처
   - 바닥: Wood 텍스처

3. UV 설정:
   - Smart UV Project
   또는
   - Cube Projection

4. UV Scale:
   - S > 5: 5x5 타일링
   - 실제 크기 고려

5. Trim Sheet:
   - 창문, 문 등은 고유 UV
   - 별도 영역 배치
```

## UV 체크리스트

### 품질 확인

```
✓ Stretch 확인:
  UV Editor > Overlay > Stretch
  파란색: 좋음
  빨간색: 늘어남 (수정 필요)

✓ Overlap 확인:
  겹치는 UV 없는지
  (대칭 UV는 예외)

✓ UV 경계 확인:
  0~1 범위 내 (기본)
  타일링은 예외

✓ 텍스처 밀도:
  중요 부분이 충분한 공간 차지

✓ 심 위치:
  잘 안 보이는 곳에 배치
```

## 고급 기법

### Live Unwrap
```
UV > Live Unwrap
심 수정 시 실시간 업데이트
```

### Follow Active Quads
```
하나의 면 기준으로 펼치기
U > Follow Active Quads
```

### Unwrap + Smart UV
```
복잡한 부분: Smart UV
중요한 부분: Manual Unwrap
혼합 사용
```

## 문제 해결

### UV가 이상하게 펼쳐짐
- 심 추가
- Clear Seam 후 재배치

### 텍스처가 늘어남
- Minimize Stretch
- 심 재배치
- 더 많은 심

### UV가 겹침
- Overlapping UV 찾기
- Unweld 후 재배치

### 텍스처 방향 틀림
- UV Editor에서 R: 회전
- S > X > -1: 좌우 반전
- S > Y > -1: 상하 반전

## 다음 단계

- 텍스처 페인팅
- 베이킹 (AO, Normal 등)
- Substance Painter 연동
- 게임 엔진 임포트

## 요약

- ✅ UV 언래핑 개념 이해
- ✅ 다양한 언래핑 방법
- ✅ 심 배치 전략
- ✅ UV 편집 도구
- ✅ 게임 에셋 최적화
- ✅ 실전 프로젝트

UV 언래핑을 마스터했습니다!
