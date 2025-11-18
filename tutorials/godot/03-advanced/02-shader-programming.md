# 쉐이더 프로그래밍 완벽 가이드

## 목차
1. [쉐이더란?](#쉐이더란)
2. [Godot 쉐이더 언어 기초](#godot-쉐이더-언어-기초)
3. [2D 쉐이더](#2d-쉐이더)
4. [3D 쉐이더](#3d-쉐이더)
5. [파티클 쉐이더](#파티클-쉐이더)
6. [실전 쉐이더 예제](#실전-쉐이더-예제)

## 쉐이더란?

### 개념

**쉐이더(Shader)**는 GPU에서 실행되는 프로그램으로, 화면에 표시되는 픽셀의 색상과 모양을 결정합니다.

```
CPU (게임 로직)
  ↓
GPU (쉐이더)
  ↓
화면 (렌더링 결과)
```

### 쉐이더의 종류

**Godot에서 지원하는 쉐이더:**

```
1. Spatial Shader (3D)
   - 3D 오브젝트 표면

2. Canvas Item Shader (2D)
   - 2D 스프라이트, UI

3. Particle Shader
   - GPU 파티클

4. Sky Shader
   - 스카이박스, 배경
```

### 렌더링 파이프라인

```
정점 데이터
  ↓
Vertex Shader (정점 처리)
  ↓
Rasterization (픽셀 변환)
  ↓
Fragment Shader (픽셀 색상)
  ↓
최종 이미지
```

## Godot 쉐이더 언어 기초

### 쉐이더 생성

#### 방법 1: 새 ShaderMaterial

```
단계별:
1. 오브젝트 선택 (Sprite2D, MeshInstance3D 등)
2. Inspector > CanvasItem/Material 섹션
3. Material > New ShaderMaterial 클릭
4. ShaderMaterial 클릭 확장
5. Shader > New Shader 클릭
6. Shader 클릭하여 편집
```

#### 방법 2: 외부 파일

```
1. FileSystem에서 우클릭
2. New > Shader
3. 파일명: my_shader.gdshader
4. 더블클릭하여 편집
```

### 기본 구조

#### Canvas Item Shader (2D)

```glsl
shader_type canvas_item;

// 정점 쉐이더 (옵션)
void vertex() {
    // 정점 위치 변경
}

// 프래그먼트 쉐이더 (필수)
void fragment() {
    // 픽셀 색상 설정
    COLOR = vec4(1.0, 0.0, 0.0, 1.0); // 빨간색
}

// 라이트 쉐이더 (옵션)
void light() {
    // 조명 계산
}
```

#### Spatial Shader (3D)

```glsl
shader_type spatial;

void vertex() {
    // 정점 변환
}

void fragment() {
    // 표면 색상 및 속성
    ALBEDO = vec3(1.0, 1.0, 1.0);
}

void light() {
    // 커스텀 조명
}
```

### 데이터 타입

#### 스칼라

```glsl
bool is_active = true;
int count = 10;
float value = 0.5;
```

#### 벡터

```glsl
vec2 position = vec2(0.5, 0.5);      // 2D 위치
vec3 color = vec3(1.0, 0.0, 0.0);    // RGB 색상
vec4 rgba = vec4(1.0, 0.0, 0.0, 1.0); // RGBA
```

#### 행렬

```glsl
mat2 rotation2d;
mat3 transform2d;
mat4 transform3d;
```

#### 텍스처

```glsl
sampler2D texture_name;
samplerCube cubemap;
```

### 벡터 연산

#### Swizzling

```glsl
vec4 color = vec4(1.0, 0.5, 0.0, 1.0);

vec3 rgb = color.rgb;        // (1.0, 0.5, 0.0)
vec2 rg = color.rg;          // (1.0, 0.5)
float r = color.r;           // 1.0

// 재배열
vec3 bgr = color.bgr;        // (0.0, 0.5, 1.0)
vec2 yx = position.yx;       // 순서 바꾸기
```

#### 기본 연산

```glsl
vec3 a = vec3(1.0, 2.0, 3.0);
vec3 b = vec3(0.5, 0.5, 0.5);

vec3 sum = a + b;            // (1.5, 2.5, 3.5)
vec3 diff = a - b;           // (0.5, 1.5, 2.5)
vec3 prod = a * b;           // (0.5, 1.0, 1.5)
vec3 div = a / b;            // (2.0, 4.0, 6.0)
```

### 내장 함수

#### 수학 함수

```glsl
// 삼각함수
float s = sin(angle);
float c = cos(angle);
float t = tan(angle);

// 거듭제곱
float p = pow(base, exponent);
float sq = sqrt(value);

// 범위 제한
float clamped = clamp(value, 0.0, 1.0);
float mixed = mix(a, b, t);  // 선형 보간
float stepped = step(edge, x);
float smoothed = smoothstep(edge0, edge1, x);

// 절댓값, 부호
float absolute = abs(value);
float sign_val = sign(value);
float floored = floor(value);
float ceiled = ceil(value);
float rounded = round(value);
float fract_val = fract(value); // 소수 부분
```

#### 벡터 함수

```glsl
vec3 a = vec3(1.0, 2.0, 3.0);
vec3 b = vec3(4.0, 5.0, 6.0);

// 길이
float len = length(a);

// 거리
float dist = distance(a, b);

// 내적
float dot_product = dot(a, b);

// 외적 (vec3만)
vec3 cross_product = cross(a, b);

// 정규화 (길이 1로)
vec3 normalized = normalize(a);

// 반사
vec3 reflected = reflect(incident, normal);

// 굴절
vec3 refracted = refract(incident, normal, eta);
```

### Uniform 변수

외부(GDScript)에서 쉐이더로 값 전달

```glsl
shader_type canvas_item;

// Uniform 선언
uniform float speed = 1.0;
uniform vec4 tint_color : source_color = vec4(1.0);
uniform sampler2D noise_texture;
uniform bool enabled = false;

void fragment() {
    vec4 tex = texture(TEXTURE, UV);
    COLOR = tex * tint_color;
}
```

#### Uniform Hints

```glsl
// 색상 선택기
uniform vec4 color : source_color;

// 범위 슬라이더
uniform float value : hint_range(0.0, 1.0) = 0.5;
uniform float angle : hint_range(0.0, 360.0, 0.1) = 0.0;

// 텍스처
uniform sampler2D texture : hint_default_white;
uniform sampler2D normal_map : hint_normal;

// 필터 모드
uniform sampler2D tex : filter_nearest;
uniform sampler2D tex2 : filter_linear;

// 반복 모드
uniform sampler2D tex3 : repeat_enable;
uniform sampler2D tex4 : repeat_disable;
```

### GDScript에서 Uniform 설정

```gdscript
extends Sprite2D

func _ready():
    # ShaderMaterial 가져오기
    var mat = material as ShaderMaterial

    # Uniform 설정
    mat.set_shader_parameter("speed", 2.0)
    mat.set_shader_parameter("tint_color", Color.RED)

    # 텍스처 설정
    var noise = NoiseTexture2D.new()
    noise.noise = FastNoiseLite.new()
    mat.set_shader_parameter("noise_texture", noise)

func _process(delta):
    var mat = material as ShaderMaterial

    # 시간에 따라 변경
    var time = Time.get_ticks_msec() / 1000.0
    mat.set_shader_parameter("time_offset", time)
```

## 2D 쉐이더

### 기본 2D 쉐이더 변수

```glsl
shader_type canvas_item;

void fragment() {
    // 내장 변수들

    // UV: 텍스처 좌표 (0.0 ~ 1.0)
    vec2 uv = UV;

    // TEXTURE: 오브젝트의 텍스처
    vec4 tex_color = texture(TEXTURE, UV);

    // COLOR: 최종 픽셀 색상 (출력)
    COLOR = tex_color;

    // SCREEN_UV: 스크린 좌표
    vec2 screen_pos = SCREEN_UV;

    // TIME: 경과 시간 (초)
    float time = TIME;

    // VERTEX: 정점 위치 (vertex 함수에서)
}
```

### 실습 1: 색상 변경

```glsl
shader_type canvas_item;

uniform vec4 tint : source_color = vec4(1.0);

void fragment() {
    vec4 tex = texture(TEXTURE, UV);
    COLOR = tex * tint;
}
```

**사용법:**
```
1. Sprite2D에 이미지 설정
2. Material > New ShaderMaterial
3. Shader > New Shader
4. 위 코드 붙여넣기
5. Inspector에서 Tint 색상 조정
```

### 실습 2: 흑백 효과

```glsl
shader_type canvas_item;

void fragment() {
    vec4 tex = texture(TEXTURE, UV);

    // 그레이스케일 변환
    float gray = dot(tex.rgb, vec3(0.299, 0.587, 0.114));

    COLOR = vec4(vec3(gray), tex.a);
}
```

### 실습 3: 픽셀화 효과

```glsl
shader_type canvas_item;

uniform float pixel_size : hint_range(1.0, 100.0) = 4.0;

void fragment() {
    // UV를 픽셀 그리드로 스냅
    vec2 uv = UV;
    uv = floor(uv * pixel_size) / pixel_size;

    vec4 tex = texture(TEXTURE, uv);
    COLOR = tex;
}
```

### 실습 4: 물결 효과

```glsl
shader_type canvas_item;

uniform float wave_speed : hint_range(0.0, 10.0) = 2.0;
uniform float wave_amplitude : hint_range(0.0, 0.5) = 0.05;
uniform float wave_frequency : hint_range(0.0, 50.0) = 10.0;

void fragment() {
    vec2 uv = UV;

    // 사인파로 UV 왜곡
    uv.x += sin(uv.y * wave_frequency + TIME * wave_speed) * wave_amplitude;

    vec4 tex = texture(TEXTURE, uv);
    COLOR = tex;
}
```

### 실습 5: 빛나는 아웃라인

```glsl
shader_type canvas_item;

uniform vec4 outline_color : source_color = vec4(1.0, 1.0, 0.0, 1.0);
uniform float outline_width : hint_range(0.0, 10.0) = 2.0;

void fragment() {
    vec4 tex = texture(TEXTURE, UV);

    // 주변 픽셀 샘플링
    float outline = 0.0;
    vec2 pixel_size = 1.0 / vec2(textureSize(TEXTURE, 0));

    for (float x = -outline_width; x <= outline_width; x += 1.0) {
        for (float y = -outline_width; y <= outline_width; y += 1.0) {
            vec2 offset = vec2(x, y) * pixel_size;
            float alpha = texture(TEXTURE, UV + offset).a;
            outline = max(outline, alpha);
        }
    }

    // 원본이 투명한 곳에 아웃라인
    if (tex.a < 0.1 && outline > 0.1) {
        COLOR = outline_color;
    } else {
        COLOR = tex;
    }
}
```

### 실습 6: 용해(Dissolve) 효과

```glsl
shader_type canvas_item;

uniform float dissolve_amount : hint_range(0.0, 1.0) = 0.5;
uniform sampler2D noise_texture;
uniform vec4 edge_color : source_color = vec4(1.0, 0.5, 0.0, 1.0);
uniform float edge_width : hint_range(0.0, 0.1) = 0.05;

void fragment() {
    vec4 tex = texture(TEXTURE, UV);
    float noise = texture(noise_texture, UV).r;

    // 노이즈가 dissolve_amount보다 작으면 버림
    if (noise < dissolve_amount) {
        discard;
    }

    // 가장자리 색상
    if (noise < dissolve_amount + edge_width) {
        float edge_factor = (noise - dissolve_amount) / edge_width;
        COLOR = mix(edge_color, tex, edge_factor);
    } else {
        COLOR = tex;
    }
}
```

**GDScript로 용해 애니메이션:**

```gdscript
extends Sprite2D

func dissolve(duration: float):
    var tween = create_tween()
    tween.tween_method(
        set_dissolve,
        0.0,
        1.0,
        duration
    )

func set_dissolve(value: float):
    (material as ShaderMaterial).set_shader_parameter("dissolve_amount", value)
```

### 실습 7: 2D 라이트 효과

```glsl
shader_type canvas_item;

uniform vec2 light_position = vec2(0.5, 0.5);
uniform vec4 light_color : source_color = vec4(1.0, 1.0, 0.8, 1.0);
uniform float light_radius : hint_range(0.0, 2.0) = 0.5;
uniform float light_intensity : hint_range(0.0, 5.0) = 2.0;

void fragment() {
    vec4 tex = texture(TEXTURE, UV);

    // 빛까지의 거리
    float dist = distance(UV, light_position);

    // 감쇠 계산
    float attenuation = 1.0 - clamp(dist / light_radius, 0.0, 1.0);
    attenuation = pow(attenuation, 2.0);

    // 조명 적용
    vec3 lit = tex.rgb + light_color.rgb * attenuation * light_intensity;

    COLOR = vec4(lit, tex.a);
}
```

### 실습 8: 스크린 왜곡 효과

```glsl
shader_type canvas_item;

uniform float distortion_strength : hint_range(0.0, 0.1) = 0.02;

void fragment() {
    // 중심으로부터의 거리
    vec2 center = vec2(0.5, 0.5);
    vec2 offset = UV - center;
    float dist = length(offset);

    // 배럴 왜곡
    vec2 distorted_uv = center + offset * (1.0 + dist * dist * distortion_strength);

    vec4 tex = texture(TEXTURE, distorted_uv);
    COLOR = tex;
}
```

## 3D 쉐이더

### 기본 3D 쉐이더 변수

```glsl
shader_type spatial;

void vertex() {
    // VERTEX: 정점 위치 (로컬 공간)
    // NORMAL: 법선 벡터
    // TANGENT: 탄젠트 벡터
    // BINORMAL: 바이노말 벡터
    // UV, UV2: 텍스처 좌표
    // COLOR: 정점 색상
    // MODEL_MATRIX: 모델 변환 행렬
    // VIEW_MATRIX: 뷰 변환 행렬
    // PROJECTION_MATRIX: 프로젝션 행렬
}

void fragment() {
    // ALBEDO: 기본 색상 (vec3)
    // ALPHA: 투명도 (float)
    // METALLIC: 금속성 (0.0 ~ 1.0)
    // ROUGHNESS: 거칠기 (0.0 ~ 1.0)
    // EMISSION: 발광 (vec3)
    // NORMAL: 표면 법선
    // NORMAL_MAP: 노멀맵
    // SPECULAR: 반사광 강도
    // RIM: 림 라이팅
    // UV: 텍스처 좌표
    // SCREEN_UV: 스크린 좌표
    // FRAGCOORD: 픽셀 좌표
    // TIME: 경과 시간
}
```

### 실습 1: 기본 PBR 쉐이더

```glsl
shader_type spatial;

uniform vec4 albedo_color : source_color = vec4(1.0);
uniform sampler2D albedo_texture : source_color;
uniform float metallic : hint_range(0.0, 1.0) = 0.0;
uniform float roughness : hint_range(0.0, 1.0) = 0.5;

void fragment() {
    vec4 tex = texture(albedo_texture, UV);
    ALBEDO = albedo_color.rgb * tex.rgb;
    METALLIC = metallic;
    ROUGHNESS = roughness;
}
```

### 실습 2: 정점 변형 (흔들림)

```glsl
shader_type spatial;

uniform float wave_speed : hint_range(0.0, 10.0) = 2.0;
uniform float wave_amplitude : hint_range(0.0, 1.0) = 0.2;

void vertex() {
    // 정점을 사인파로 흔들기
    VERTEX.y += sin(TIME * wave_speed + VERTEX.x * 5.0) * wave_amplitude;
}

void fragment() {
    ALBEDO = vec3(0.5, 0.8, 0.3);
}
```

### 실습 3: 홀로그램 효과

```glsl
shader_type spatial;
render_mode blend_add, depth_draw_opaque, cull_back, unshaded;

uniform vec4 base_color : source_color = vec4(0.0, 1.0, 1.0, 1.0);
uniform float scan_speed : hint_range(0.0, 10.0) = 2.0;
uniform float scan_frequency : hint_range(0.0, 100.0) = 20.0;
uniform float flicker_speed : hint_range(0.0, 20.0) = 5.0;

void vertex() {
    // 가장자리로 갈수록 투명하게
    COLOR.a = 1.0 - abs(dot(NORMAL, vec3(0.0, 0.0, 1.0)));
}

void fragment() {
    // 스캔 라인
    float scan = sin(UV.y * scan_frequency + TIME * scan_speed);
    scan = smoothstep(0.3, 0.7, scan);

    // 깜빡임
    float flicker = sin(TIME * flicker_speed) * 0.1 + 0.9;

    // 최종 색상
    vec3 color = base_color.rgb * (scan + 0.5) * flicker;
    ALBEDO = color;
    ALPHA = COLOR.a * base_color.a * flicker;
    EMISSION = color * 2.0;
}
```

### 실습 4: 물 쉐이더

```glsl
shader_type spatial;
render_mode specular_schlick_ggx;

uniform vec4 water_color : source_color = vec4(0.0, 0.3, 0.5, 0.7);
uniform float wave_speed : hint_range(0.0, 5.0) = 1.0;
uniform float wave_scale : hint_range(0.0, 10.0) = 4.0;
uniform float wave_height : hint_range(0.0, 1.0) = 0.1;
uniform sampler2D wave_noise;

void vertex() {
    // 노이즈로 물결 만들기
    vec2 wave_uv = UV * wave_scale + TIME * wave_speed * 0.1;
    float wave = texture(wave_noise, wave_uv).r;

    VERTEX.y += wave * wave_height;
}

void fragment() {
    ALBEDO = water_color.rgb;
    METALLIC = 0.0;
    ROUGHNESS = 0.1;
    ALPHA = water_color.a;

    // 반사 추가
    SPECULAR = 0.8;
}
```

### 실습 5: 프레넬(Fresnel) 효과

```glsl
shader_type spatial;

uniform vec4 base_color : source_color = vec4(0.2, 0.2, 0.8, 1.0);
uniform vec4 fresnel_color : source_color = vec4(0.5, 0.8, 1.0, 1.0);
uniform float fresnel_power : hint_range(0.0, 10.0) = 3.0;

void fragment() {
    // 카메라 방향
    vec3 view_dir = normalize(VIEW);

    // 프레넬 계산
    float fresnel = 1.0 - abs(dot(NORMAL, view_dir));
    fresnel = pow(fresnel, fresnel_power);

    // 색상 믹스
    vec3 color = mix(base_color.rgb, fresnel_color.rgb, fresnel);

    ALBEDO = color;
    EMISSION = fresnel_color.rgb * fresnel;
}
```

### 실습 6: 디졸브 3D

```glsl
shader_type spatial;

uniform float dissolve_amount : hint_range(0.0, 1.0) = 0.0;
uniform sampler2D dissolve_texture;
uniform vec4 edge_color : source_color = vec4(1.0, 0.5, 0.0, 1.0);
uniform float edge_width : hint_range(0.0, 0.2) = 0.1;

void fragment() {
    // 디졸브 노이즈
    float noise = texture(dissolve_texture, UV).r;

    // 디졸브 체크
    if (noise < dissolve_amount) {
        discard;
    }

    // 가장자리 발광
    if (noise < dissolve_amount + edge_width) {
        float edge = (noise - dissolve_amount) / edge_width;
        ALBEDO = mix(edge_color.rgb, vec3(1.0), edge);
        EMISSION = edge_color.rgb * (1.0 - edge) * 3.0;
    } else {
        ALBEDO = vec3(0.8);
    }
}
```

### 실습 7: 트라이플래너 매핑

지형 등에서 UV 왜곡 없이 텍스처 매핑

```glsl
shader_type spatial;

uniform sampler2D texture_map : source_color;
uniform float texture_scale : hint_range(0.1, 10.0) = 1.0;
uniform float blend_sharpness : hint_range(0.0, 10.0) = 3.0;

vec4 triplanar_texture(sampler2D tex, vec3 pos, vec3 normal) {
    // 각 축에서의 가중치
    vec3 blend = abs(normal);
    blend = normalize(max(blend, vec3(0.00001)));
    blend = pow(blend, vec3(blend_sharpness));
    blend /= dot(blend, vec3(1.0));

    // 3개 평면에서 샘플링
    vec4 x_proj = texture(tex, pos.yz * texture_scale);
    vec4 y_proj = texture(tex, pos.xz * texture_scale);
    vec4 z_proj = texture(tex, pos.xy * texture_scale);

    // 블렌딩
    return x_proj * blend.x + y_proj * blend.y + z_proj * blend.z;
}

void fragment() {
    vec4 color = triplanar_texture(texture_map, VERTEX, NORMAL);
    ALBEDO = color.rgb;
}
```

### 실습 8: 포스필드 쉐이더

```glsl
shader_type spatial;
render_mode blend_add, depth_draw_never, cull_disabled, unshaded;

uniform vec4 field_color : source_color = vec4(0.0, 0.5, 1.0, 1.0);
uniform float grid_scale : hint_range(0.1, 10.0) = 2.0;
uniform float line_width : hint_range(0.0, 0.1) = 0.05;
uniform float pulse_speed : hint_range(0.0, 10.0) = 2.0;

void fragment() {
    // 그리드 패턴
    vec2 grid = fract(UV * grid_scale);
    float grid_x = step(1.0 - line_width, grid.x) + step(grid.x, line_width);
    float grid_y = step(1.0 - line_width, grid.y) + step(grid.y, line_width);
    float grid_pattern = max(grid_x, grid_y);

    // 펄스 효과
    float pulse = sin(TIME * pulse_speed) * 0.3 + 0.7;

    // 프레넬
    vec3 view_dir = normalize(VIEW);
    float fresnel = 1.0 - abs(dot(NORMAL, view_dir));
    fresnel = pow(fresnel, 2.0);

    // 최종 색상
    vec3 color = field_color.rgb * grid_pattern * pulse;
    ALBEDO = color;
    ALPHA = fresnel * grid_pattern * pulse * field_color.a;
    EMISSION = color * 2.0;
}
```

## 파티클 쉐이더

### 기본 구조

```glsl
shader_type particles;

void start() {
    // 파티클 생성 시 1회 실행
}

void process() {
    // 매 프레임 실행
}
```

### 파티클 변수

```glsl
void process() {
    // TRANSFORM: 파티클 변환 행렬
    // VELOCITY: 속도
    // CUSTOM: 커스텀 데이터 (vec4)
    // LIFETIME: 총 수명
    // DELTA: 프레임 시간
    // NUMBER: 파티클 번호
    // INDEX: 파티클 인덱스
    // EMISSION_TRANSFORM: 이미터 변환
    // RANDOM_SEED: 랜덤 시드
}
```

### 실습: 폭발 파티클

```glsl
shader_type particles;

uniform float explosion_force : hint_range(0.0, 50.0) = 10.0;
uniform float gravity : hint_range(-20.0, 20.0) = -9.8;

void start() {
    // 랜덤 방향
    float angle_xz = rand_from_seed(RANDOM_SEED) * TAU;
    float angle_y = (rand_from_seed(RANDOM_SEED) - 0.5) * PI;

    vec3 direction = vec3(
        cos(angle_xz) * cos(angle_y),
        sin(angle_y),
        sin(angle_xz) * cos(angle_y)
    );

    // 초기 속도
    VELOCITY = direction * explosion_force * rand_from_seed(RANDOM_SEED);

    // 초기 위치
    TRANSFORM = EMISSION_TRANSFORM;
}

void process() {
    // 중력 적용
    VELOCITY.y += gravity * DELTA;

    // 위치 업데이트
    TRANSFORM[3].xyz += VELOCITY * DELTA;

    // 페이드 아웃
    float life_ratio = float(INDEX) / float(NUMBER);
    CUSTOM.w = 1.0 - life_ratio;
}
```

## 실전 쉐이더 예제

### 1. 체력바 쉐이더

```glsl
shader_type canvas_item;

uniform float health : hint_range(0.0, 1.0) = 1.0;
uniform vec4 full_color : source_color = vec4(0.0, 1.0, 0.0, 1.0);
uniform vec4 empty_color : source_color = vec4(1.0, 0.0, 0.0, 1.0);
uniform vec4 bg_color : source_color = vec4(0.2, 0.2, 0.2, 1.0);

void fragment() {
    if (UV.x <= health) {
        COLOR = full_color;
    } else {
        COLOR = bg_color;
    }

    // 테두리
    if (UV.x < 0.02 || UV.x > 0.98 || UV.y < 0.1 || UV.y > 0.9) {
        COLOR = vec4(0.0, 0.0, 0.0, 1.0);
    }
}
```

### 2. 미니맵 쉐이더 (포그 오브 워)

```glsl
shader_type canvas_item;

uniform sampler2D fog_texture;
uniform float reveal_radius : hint_range(0.0, 1.0) = 0.2;
uniform vec2 player_position = vec2(0.5, 0.5);

void fragment() {
    vec4 tex = texture(TEXTURE, UV);
    float fog = texture(fog_texture, UV).r;

    // 플레이어 주변 밝히기
    float dist = distance(UV, player_position);
    float reveal = smoothstep(reveal_radius, reveal_radius * 0.8, dist);

    fog = min(fog, 1.0 - reveal);

    // 탐험하지 않은 영역은 어둡게
    vec3 color = tex.rgb * (1.0 - fog * 0.8);
    COLOR = vec4(color, tex.a);
}
```

### 3. 피격 효과

```glsl
shader_type canvas_item;

uniform float hit_intensity : hint_range(0.0, 1.0) = 0.0;
uniform vec4 hit_color : source_color = vec4(1.0, 0.0, 0.0, 1.0);

void fragment() {
    vec4 tex = texture(TEXTURE, UV);

    // 빨간색으로 플래시
    vec3 color = mix(tex.rgb, hit_color.rgb, hit_intensity);

    COLOR = vec4(color, tex.a);
}
```

**GDScript:**
```gdscript
func take_damage():
    var tween = create_tween()
    tween.tween_method(set_hit_intensity, 1.0, 0.0, 0.3)

func set_hit_intensity(value: float):
    (material as ShaderMaterial).set_shader_parameter("hit_intensity", value)
```

### 4. 대시 잔상 효과

```glsl
shader_type canvas_item;

uniform float trail_alpha : hint_range(0.0, 1.0) = 0.5;
uniform vec4 trail_color : source_color = vec4(0.5, 0.8, 1.0, 1.0);

void fragment() {
    vec4 tex = texture(TEXTURE, UV);

    // 잔상 색상
    vec3 color = mix(tex.rgb, trail_color.rgb, 0.3);

    COLOR = vec4(color, tex.a * trail_alpha);
}
```

### 5. 포털 효과

```glsl
shader_type canvas_item;

uniform float rotation_speed : hint_range(0.0, 10.0) = 2.0;
uniform float swirl_strength : hint_range(0.0, 1.0) = 0.3;
uniform vec4 portal_color : source_color = vec4(0.5, 0.0, 1.0, 1.0);

void fragment() {
    vec2 center = vec2(0.5, 0.5);
    vec2 offset = UV - center;
    float dist = length(offset);

    // 회전 각도 (중심에서 멀수록 덜 회전)
    float angle = TIME * rotation_speed - dist * swirl_strength * 10.0;

    // 회전 행렬
    mat2 rotation = mat2(
        vec2(cos(angle), -sin(angle)),
        vec2(sin(angle), cos(angle))
    );

    // UV 회전
    vec2 rotated_uv = center + rotation * offset;

    vec4 tex = texture(TEXTURE, rotated_uv);

    // 중심부 밝게
    float glow = 1.0 - smoothstep(0.0, 0.5, dist);
    vec3 color = mix(tex.rgb, portal_color.rgb, glow * 0.5);

    COLOR = vec4(color, tex.a);
}
```

### 6. 글리치 효과

```glsl
shader_type canvas_item;

uniform float glitch_strength : hint_range(0.0, 1.0) = 0.5;
uniform float glitch_speed : hint_range(0.0, 20.0) = 5.0;

// 랜덤 함수
float rand(vec2 co) {
    return fract(sin(dot(co.xy, vec2(12.9898, 78.233))) * 43758.5453);
}

void fragment() {
    vec2 uv = UV;

    // 랜덤 시간 기반 글리치
    float glitch_time = floor(TIME * glitch_speed);
    float glitch_line = rand(vec2(glitch_time, floor(uv.y * 20.0)));

    if (glitch_line > 1.0 - glitch_strength) {
        // 수평 오프셋
        uv.x += (rand(vec2(glitch_time, uv.y)) - 0.5) * glitch_strength * 0.1;
    }

    // RGB 분리
    float offset = glitch_strength * 0.02;
    float r = texture(TEXTURE, uv + vec2(offset, 0.0)).r;
    float g = texture(TEXTURE, uv).g;
    float b = texture(TEXTURE, uv - vec2(offset, 0.0)).b;
    float a = texture(TEXTURE, uv).a;

    COLOR = vec4(r, g, b, a);
}
```

## 성능 최적화

### 1. 조건문 최소화

```glsl
// 나쁜 예
if (value > 0.5) {
    color = vec3(1.0);
} else {
    color = vec3(0.0);
}

// 좋은 예
color = vec3(step(0.5, value));
```

### 2. 반복문 피하기

```glsl
// 나쁜 예 (느림)
for (int i = 0; i < 100; i++) {
    // ...
}

// 좋은 예 (고정 반복)
for (int i = 0; i < 4; i++) {
    // ...
}
```

### 3. 텍스처 샘플링 줄이기

```glsl
// 나쁜 예
vec4 tex1 = texture(TEXTURE, UV);
vec4 tex2 = texture(TEXTURE, UV); // 중복!

// 좋은 예
vec4 tex = texture(TEXTURE, UV);
```

### 4. 정점 쉐이더 활용

```glsl
// 정점마다 한 번만 계산
void vertex() {
    // 복잡한 계산
    COLOR = expensive_calculation();
}

void fragment() {
    // 정점 색상 사용
    ALBEDO = COLOR.rgb;
}
```

## 디버깅 팁

### 1. 값 시각화

```glsl
void fragment() {
    // UV 확인
    COLOR = vec4(UV.x, UV.y, 0.0, 1.0);

    // 노멀 확인
    COLOR = vec4(NORMAL * 0.5 + 0.5, 1.0);

    // 거리 확인
    float dist = distance(UV, vec2(0.5));
    COLOR = vec4(vec3(dist), 1.0);
}
```

### 2. 단계별 테스트

```glsl
// 1단계: 기본 색상
COLOR = vec4(1.0, 0.0, 0.0, 1.0);

// 2단계: 텍스처 로드
COLOR = texture(TEXTURE, UV);

// 3단계: 효과 추가
// ...
```

## 요약

- ✅ 쉐이더 기본 개념과 구조
- ✅ Godot 쉐이더 언어 (유니폼, 내장 함수)
- ✅ 2D 쉐이더 (색상, 왜곡, 효과)
- ✅ 3D 쉐이더 (PBR, 정점 변형)
- ✅ 파티클 쉐이더
- ✅ 실전 예제 (UI, 이펙트)
- ✅ 최적화 및 디버깅

쉐이더 프로그래밍 완전 마스터!
