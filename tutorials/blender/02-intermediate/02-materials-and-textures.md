# 재질과 텍스처 마스터하기

## 목차
1. [재질 시스템 개요](#재질-시스템-개요)
2. [셰이더 에디터](#셰이더-에디터)
3. [기본 재질 만들기](#기본-재질-만들기)
4. [텍스처 사용하기](#텍스처-사용하기)
5. [PBR 워크플로우](#pbr-워크플로우)
6. [게임 에셋용 재질](#게임-에셋용-재질)

## 재질 시스템 개요

### 재질(Material)이란?
오브젝트의 표면 속성을 정의하는 시스템

```
재질 = 색상 + 광택 + 거칠기 + 투명도 + 텍스처 + ...
```

### Blender 렌더 엔진

#### Eevee (실시간)
- **속도**: 매우 빠름
- **용도**: 게임 미리보기, 실시간 렌더
- **품질**: 준수

#### Cycles (레이트레이싱)
- **속도**: 느림
- **용도**: 최종 렌더, 사실적 이미지
- **품질**: 최고

#### Workbench
- **속도**: 초고속
- **용도**: 모델링 작업

## 셰이더 에디터

### Shading 작업공간으로 전환
**Topbar > Shading** 클릭

```
┌──────────────────────────────────────┐
│   3D Viewport (Material Preview)    │
├──────────────────────────────────────┤
│   Shader Editor (노드 편집)          │
└──────────────────────────────────────┘
```

### 셰이더 에디터 인터페이스

#### 노드(Node) 추가
```
Shift + A: 노드 추가 메뉴
```

주요 카테고리:
- **Input**: 입력 (텍스처, UV 등)
- **Output**: 출력 (Material Output)
- **Shader**: 셰이더 (Principled BSDF 등)
- **Texture**: 텍스처
- **Color**: 색상 조정
- **Vector**: 벡터 연산
- **Converter**: 변환

#### 노드 연결
1. 출력 소켓(우측) 클릭
2. 입력 소켓(좌측)으로 드래그
3. 연결선 생성

#### 노드 정리
```
Ctrl + X: 노드 삭제 (연결 유지)
X: 노드 삭제
Ctrl + Shift + Click: 노드 미리보기
```

## 기본 재질 만들기

### 1. 재질 추가

**Properties > Material Properties (구 아이콘)**

```
1. New 버튼 클릭
2. 기본 Principled BSDF 생성됨
```

### 2. Principled BSDF 완벽 가이드

가장 중요한 올인원 셰이더

#### Base Color (기본 색상)
```
RGB 색상 선택
또는 이미지 텍스처 연결
```

#### Metallic (금속성)
```
0.0: 비금속 (플라스틱, 나무, 피부)
1.0: 금속 (철, 금, 은)
```

#### Roughness (거칠기)
```
0.0: 완전 반사 (거울)
0.5: 약간 반사 (플라스틱)
1.0: 무광 (천, 종이)
```

#### Specular (반사)
```
0.5: 기본값
조정으로 반사 강도 변경
```

#### Transmission (투과)
```
0.0: 불투명
1.0: 완전 투명 (유리)
```

#### Alpha (알파)
```
1.0: 불투명
0.0: 완전 투명
Settings > Blend Mode를 Alpha Blend로 변경 필요
```

### 3. 기본 재질 예제

#### 플라스틱
```
Base Color: 원하는 색
Metallic: 0.0
Roughness: 0.3
Specular: 0.5
```

#### 금속
```
Base Color: 어두운 회색
Metallic: 1.0
Roughness: 0.2
Specular: 0.5
```

#### 나무
```
Base Color: 갈색
Metallic: 0.0
Roughness: 0.8
Specular: 0.3
```

#### 유리
```
Base Color: 흰색
Metallic: 0.0
Roughness: 0.0
Transmission: 1.0
IOR: 1.45
Blend Mode: Alpha Blend
```

## 텍스처 사용하기

### 이미지 텍스처 추가

#### 1. 이미지 준비
```
권장 포맷: PNG, JPG
권장 크기: 1024x1024, 2048x2048, 4096x4096
2의 제곱수 (게임용 필수)
```

#### 2. 텍스처 노드 추가
```
Shader Editor에서:
Shift + A > Texture > Image Texture
```

#### 3. 이미지 로드
```
Image Texture 노드 > Open
이미지 파일 선택
```

#### 4. 연결
```
Image Texture [Color] → Principled BSDF [Base Color]
```

### 텍스처 좌표

#### UV Map
```
Shift + A > Input > UV Map
UV Map [UV] → Image Texture [Vector]
```

#### Texture Coordinate
```
Shift + A > Input > Texture Coordinate
  - UV: UV 맵
  - Object: 오브젝트 좌표
  - Generated: 자동 생성
  - Normal: 노멀 방향
```

#### Mapping 노드
텍스처 위치, 회전, 크기 조절

```
Shift + A > Vector > Mapping
Texture Coordinate → Mapping → Image Texture

Location: 위치
Rotation: 회전
Scale: 크기
```

### 텍스처 타입

#### Diffuse (Color) Map
```
기본 색상
Image Texture → Base Color
```

#### Normal Map
```
표면 디테일 (요철)
Image Texture [Color Space: Non-Color]
→ Normal Map 노드
→ Principled BSDF [Normal]
```

#### Roughness Map
```
표면 거칠기 맵
Image Texture [Color Space: Non-Color]
→ Principled BSDF [Roughness]
```

#### Metallic Map
```
금속성 맵
Image Texture [Color Space: Non-Color]
→ Principled BSDF [Metallic]
```

#### Ambient Occlusion (AO)
```
그림자 맵
Image Texture [Color Space: Non-Color]
→ MixRGB 노드
→ Base Color
```

## PBR 워크플로우

### PBR이란?
Physically Based Rendering (물리 기반 렌더링)

### PBR 텍스처 세트

게임 엔진용 표준 텍스처:
```
1. BaseColor (Albedo)    : 기본 색상
2. Normal               : 노멀 맵
3. Roughness            : 거칠기
4. Metallic             : 금속성
5. AO (Ambient Occlusion): 주변광 차폐
6. Height (선택)         : 높이 맵
```

### PBR 재질 설정 (완전한 노드 구성)

```
Texture Coordinate
    ↓ [UV]
Mapping
    ↓ [Vector]
┌─────────────────────────────────────┐
│ Image Texture (BaseColor)           │ → [Base Color]
│ Image Texture (Normal - Non-Color)  │ → Normal Map → [Normal]
│ Image Texture (Roughness - Non-Color)│ → [Roughness]
│ Image Texture (Metallic - Non-Color) │ → [Metallic]
│ Image Texture (AO - Non-Color)      │ → MixRGB → [Base Color]
└─────────────────────────────────────┘
                ↓
       Principled BSDF
                ↓
        Material Output
```

### 단계별 PBR 설정

#### 1. 기본 구조
```
Shift + A > Input > Texture Coordinate
Shift + A > Vector > Mapping
연결: Texture Coordinate [UV] → Mapping [Vector]
```

#### 2. BaseColor 추가
```
Shift + A > Texture > Image Texture
이름: BaseColor
이미지 로드
Mapping → Image Texture → Principled BSDF [Base Color]
```

#### 3. Normal Map 추가
```
Shift + A > Texture > Image Texture
이름: Normal
Color Space: Non-Color
이미지 로드

Shift + A > Vector > Normal Map
Image Texture → Normal Map → Principled BSDF [Normal]
```

#### 4. Roughness 추가
```
Shift + A > Texture > Image Texture
이름: Roughness
Color Space: Non-Color
Image Texture → Principled BSDF [Roughness]
```

#### 5. Metallic 추가
```
Shift + A > Texture > Image Texture
이름: Metallic
Color Space: Non-Color
Image Texture → Principled BSDF [Metallic]
```

#### 6. AO 추가 (선택)
```
Shift + A > Texture > Image Texture
이름: AO
Color Space: Non-Color

Shift + A > Color > MixRGB
Mode: Multiply

BaseColor [Color] → MixRGB [Color1]
AO [Color] → MixRGB [Color2]
MixRGB → Principled BSDF [Base Color]
```

## 게임 에셋용 재질

### 텍스처 최적화

#### 텍스처 크기
```
근경 오브젝트: 2048x2048
중경 오브젝트: 1024x1024
원경 오브젝트: 512x512
```

#### 포맷 선택
```
BaseColor: JPG (압축)
Normal, Roughness, Metallic: PNG (품질)
```

#### 텍스처 베이킹
복잡한 재질을 단일 텍스처로 구움

```
1. 재질 설정 완료
2. UV 언래핑 완료
3. Render Properties > Bake
4. Bake Type 선택:
   - Combined: 전체
   - Diffuse: 디퓨즈만
   - Normal: 노멀만
5. Bake 버튼
6. Image Editor에서 결과 확인
7. Image > Save As로 저장
```

### Godot용 재질 준비

#### 1. 재질 단순화
```
- Principled BSDF 사용
- 노드 트리 단순하게
- 게임 엔진 지원 기능만
```

#### 2. 텍스처 임베드 vs 외부
```
외부 파일 사용 권장:
- 텍스처를 별도 폴더에 저장
- Blender 파일과 함께 관리
```

#### 3. 익스포트 설정
```
File > Export > glTF 2.0
Format: glTF Binary (.glb)
Include > Materials: Export
Textures > Folder: 텍스처 폴더 지정
```

### 실시간 라이팅 고려사항

#### Eevee 설정
```
Render Properties:
- Ambient Occlusion: On
- Bloom: On (발광 효과)
- Screen Space Reflections: On
- Shadows: On

Material Settings:
- Backface Culling: On (성능)
- Blend Mode: 적절히 설정
```

## 실전 예제

### 예제 1: 나무 상자

```
1. Cube 생성 (Shift + A > Mesh > Cube)

2. 재질 추가
   - Shading 작업공간
   - Material Properties > New

3. 텍스처 다운로드
   - polyhaven.com에서 Wood 텍스처 다운
   - 또는 CC0 Textures

4. 노드 설정:
   Texture Coordinate [UV]
   → Mapping
   → Image Texture (BaseColor)
   → Principled BSDF

5. 추가 맵:
   - Normal Map 추가
   - Roughness Map 추가

6. 파라미터 조정:
   - Roughness: 0.7
   - Specular: 0.3
```

### 예제 2: 금속 무기

```
1. 무기 모델 준비 (검, 총 등)

2. UV 언래핑 (다음 챕터)

3. 재질 설정:
   Base Color: 어두운 회색
   Metallic: 1.0
   Roughness: 0.3

4. 디테일 추가:
   - Roughness Map으로 낡은 효과
   - Normal Map으로 긁힌 자국

5. 엣지 하이라이트:
   Shader to RGB + ColorRamp
   경계면만 밝게
```

### 예제 3: 발광 오브젝트

```
1. 오브젝트 생성

2. Emission 추가:
   Principled BSDF 대신
   Emission Shader 사용

   또는 Principled BSDF의:
   Emission: 원하는 색
   Emission Strength: 5.0~10.0

3. Bloom 효과:
   Render Properties > Bloom On
   게임 엔진에서도 Bloom 활성화
```

### 예제 4: 반투명 크리스탈

```
1. Crystal 모델 생성

2. 재질 설정:
   Base Color: 밝은 파랑
   Metallic: 0.0
   Roughness: 0.0
   Transmission: 0.9
   IOR: 1.5

3. Settings:
   Blend Mode: Alpha Blend
   Backface Culling: Off

4. 내부 발광:
   Emission: 약한 파랑
   Emission Strength: 1.0
```

## 재질 관리

### 재질 라이브러리

#### 저장
```
1. 재질 생성
2. Material Properties
3. 방패 아이콘 클릭 (Fake User)
4. File > Save
```

#### 재사용
```
1. 다른 파일에서
2. File > Append
3. Material 폴더 선택
4. 재질 선택
```

### Asset Browser (Blender 3.0+)
```
1. 재질 생성
2. 우클릭 > Mark as Asset
3. Asset Browser에서 관리
4. 드래그 앤 드롭으로 사용
```

## 퍼포먼스 팁

### 게임용 최적화

1. **텍스처 크기 최소화**
   - 필요한 만큼만
   - Mipmap 사용

2. **셰이더 복잡도**
   - 노드 수 최소화
   - 실시간 연산 줄이기

3. **투명도 주의**
   - Alpha Blend는 비용 높음
   - Alpha Clip 사용 고려

4. **중복 재질 병합**
   - 같은 재질은 하나로
   - Texture Atlas 사용

## 문제 해결

### 텍스처가 안 보임
- UV 언래핑 확인
- Image Texture 노드 연결 확인
- Viewport Shading: Material Preview

### 색상이 이상함
- Color Space 확인 (Normal은 Non-Color)
- Gamma 설정 확인

### 게임에서 재질 안 보임
- glTF 익스포트 설정 확인
- Godot 임포트 설정 확인
- 재질 이름 특수문자 제거

## 다음 단계

- UV 언래핑 마스터
- 텍스처 페인팅
- 절차적 텍스처
- Substance Painter 연동

## 요약

- ✅ 셰이더 에디터 사용법
- ✅ Principled BSDF 마스터
- ✅ PBR 워크플로우
- ✅ 게임 에셋용 재질 최적화
- ✅ 실전 예제

재질과 텍스처를 마스터했습니다!
