Tutorial Shaders ~2.3~ shading reference CanvasItem shaders
# 링크 
 - https://docs.godotengine.org/en/3.5/tutorials/shaders/shader_reference/canvas_item_shader.html

# CanvasItem shaders
 - CanvasItem 셰이더는 Godot에서 모든 2D 요소를 그리는 데 사용됩니다. 여기에는 CanvasItems 및 모든 GUI 요소에서 상속되는 모든 노드가 포함됩니다.
 - CanvasItem 셰이더에는 Spatial 셰이더보다 적은 내장 변수와 기능이 포함되어 있지만 버텍스, 프래그먼트 및 라이트 프로세서 기능과 동일한 기본 구조를 유지합니다.

## Render modes
 - blend_mix : Mix 블렌드 모드(알파는 투명도임) 기본값입니다.
 - blend_add : Additive 블렌드 모드
 - blend_sub : Substractive 블렌드 모드
 - blend_mul : Multiplicatiive 블렌드 모드
 - blend_premul_alpha : 미리곱한 알파 블렌드 모드
 - blend_disabled : 블렌딩을 비활성화, 값(알파포함)이 있는 그대로 기록됨
 - unshaded : 결과는 albedo입니다. 머티리얼에 lighting/shading이 발생하지 않습니다. 
 - light_only : 라이트 패스만 그립니다. 
 - skip_vertex_transform : VERTEX/NORMAL/등 은 버텍스함수에서 수동으로 transform되어야 합니다.
 
## Built-ins
 - "in"으로 표시된 값은 읽기 전용입니다. "out"으로 표시된 값은 선택적 쓰기를 위한 것이며 반드시 합리적인 값을 포함하지는 않습니다. "inout"으로 표시된 값은 합리적인 기본값을 제공하며 선택적으로 쓸 수 있습니다.
   Sampler는 쓰기대상이 아니며 표시되지 않습니다.

## Global built-ins
 - 전역 내장함수는 커스텀 함수를 포함하여 모든곳에서 쓸 수 있습니다. 
 > - in float TIME : 엔진이 시작된 이후의 전역 시간(초)(항상 양수).롤오버 설정이 적용됩니다(기본값은 3,600초). time_scale 또는 일시 중지의 영향을 받지 않지만 원하는 시간 척도 인수를 매개 변수로 사용하여 VisualServer.set_shader_time_scale()을 호출하여 TIME 변수의 시간 척도를 재정의할 수 있습니다(기본값 1.0).

## Vertex built-ins
 - 정점 데이터(VERTEX)는 로컬 공간(카메라에 상대적인 픽셀 좌표)에 표시됩니다. 기록되지 않은 경우 이러한 값은 수정되지 않고 그대로 전달됩니다.
 - 사용자는 내장된 modelview transform을 비활성화하고(프로젝션은 나중에 계속 발생함) 다음 코드를 사용하여 수동으로 수행할 수 있습니다.
   ~~~
   shader_type canvas_item;
   render_mode skip_vertex_transform;

   void vertex() {

       VERTEX = (WORLD_MATRIX * (EXTRA_MATRIX * vec4(VERTEX, 0.0, 1.0))).xy;
   }
   ~~~
 - 참고 : WORLD_MATRIX는 실제로 모델뷰 행렬입니다. 로컬 공간에서 입력을 받아 보기 공간으로 변환합니다.
 - 정점의 세계 공간 좌표를 얻으려면 다음과 같이 사용자 정의 유니폼을 전달해야 합니다
   ~~~
   material.set_shader_param("global_transform", get_global_transform())
   ~~~
 - 그런 다음 버텍스 셰이더에서 다음을 수행합니다.
   ~~~
   uniform mat4 global_transform;
   varying vec2 world_position;

   void vertex(){
       world_position = (global_transform * vec4(VERTEX, 0.0, 1.0)).xy;
   }
   ~~~
 - 그러면 world_position을 Vertex 또는 Fragment 함수에서 사용할 수 있습니다.
 - UV 및 COLOR와 같은 다른 내장 변수들도 수정되지 않은경우 바로 fragement 함수로 넘어갑니다. 
 - 인스턴스화를 위해 INSTANCE_CUSTOM 변수에는 인스턴스 사용자 정의 데이터가 포함됩니다. 파티클을 사용할 때 이 정보는 일반적으로 다음과 같습니다.
 > - x : 라디안 단위 회전각도
 > - y : 수명동안의 단계(0~1)
 > - z : 애니메이션 프레임
 
 - 내장변수들
 > - in mat4 WORLD_MATRIX : view 공간 변환을 하기 위한 이지미 공간
 > - in mat4 EXTRA_MATRIX : 추가 변환(transform)
 > - in mat4 PROJECTION_MATRIX : view 공간에서 clip공간으로 변환
 > - in vec4 INSTANCE_CUSTOM : 인ㅅ턴스 커스텀 데이타
 > - in bool AT_LIGHT_PASS : 이것이 라이트 패스인 경우 true입니다.
 > - inout vec2 VERTEX : 이미지공간에서 Vertex
 > - in vec2 TEXTURE_PIXEL_SIZE : 기본 2D텍스쳐의 정규화된 픽셀사이즈입니다. 64x32픽셀 크기의 텍스쳐를 가진 스프라이트는 TEXTURE_PIXEL_SIZE = vec2(1/64, 1/32)
 > - inout vec2 UV : 텍스쳐 좌표
 > - inout vec4 COLOR : 버텍스 프리미티브의 칼라
 > - in vec4 MODULATE : 최종 변조 색상. 사용하는 경우 fragment() 함수 후 COLOR에 자동으로 변조가 곱해지지 않습니다.
 > - inout float POINT_SIZE : 포인트 그리기를 위한 포인트사이즈
 
## Fragment built-ins
 - 특정 노드(예: Sprite)는 기본적으로 텍스처를 표시합니다.
   그러나 커스텀 fragment()함수가 이러한 노드에 연결되면 텍스처 룩업을 수동으로 수행해야 합니다.
   Godot는 COLOR 내장 변수에 텍스처 색상을 제공하지 않습니다; 이러한 노드의 텍스처 색상을 읽으려면 다음을 사용하십시오
   ~~~
   COLOR = texture(TEXTURE, UV);
   ~~~
 - 이는 내장 노멀 맵의 동작과 다릅니다. 노멀 맵이 첨부되면 Godot는 기본적으로 이를 사용하고 그 값을 내장 NORMAL 변수에 할당합니다.
   3D에서 사용하기 위한 노멀 맵을 사용하는 경우 반전되어 나타납니다. 셰이더에서 사용하려면 NORMALMAP 속성에 할당해야 합니다.
   Godot는 2D에서 사용하기 위해 변환하고 NORMAL을 덮어쓸 것입니다.
   ~~~
   NORMALMAP = texture(NORMAL_TEXTURE, UV).rgb;
   ~~~
 - 내장변수들
 > - in vec4 FRAGCOORD : 픽셀 중심의 좌표. 화면 공간에서. xy는 창에서 위치를 지정하고 z는 DEPTH가 사용되지 않는 경우 조각 깊이를 지정합니다. 원점은 왼쪽 아래입니다.
 > - inout vec3 NORMAL : NORMAL_TEXTURE 에서 읽어들인 노말. 쓰기가능
 > - out vec3 NORMALMAP : 2D에서 사용하기 위해 3D용 노멀 맵을 구성합니다. 사용하면 NORMAL을 덮어씁니다.
 > - inout float NORMALMAP_DEPTH : 스케일링을 위한 노멀맵 깊이
 > - in vec2 UV : 정점 함수의 UV.
 > - inout vec4 COLOR: 정점 함수의 색상 및 출력 fragement 색상. 사용하지 않으면 TEXTURE 색상으로 설정됩니다.
 > - in vec4 MODULATE : 최종 변조 색상. 사용하는 경우 Fragment 함수 이후 COLOR에 자동으로 modulate가 곱해지지 않습니다.
 > - in sampler2D TEXTURE : 기본 2D 텍스처.
 > - in sampler2D NORMAL_TEXTURE :기본 2D 노말 텍스쳐
 > - in vec2 TEXTURE_PIXEL_SIZE : 기본 2D 텍스처의 정규화된 픽셀 크기입니다. 텍스처 크기가 64x32px인 스프라이트의 경우 TEXTURE_PIXEL_SIZE = vec2(1/64, 1/32)
 > - in vec2 SCREEN_UV : SCREEN_TEXTURE와 함께 사용하기 위한 화면 UV입니다.
 > - in vec2 SCREEN_PIXEL_SIZE : 개별 픽셀의 크기. 해상도의 역수와 같습니다.
 > - in vec2 POINT_COORD : 점을 그리기 위한 좌표입니다
 > - in bool AT_LIGHT_PASS : 이것이 라이트 패스인 경우 true 입니다
 > - in sampler2D SCREEN_TEXTURE : 스크린 텍스처, 밉맵에는 가우시안 블러 버전이 포함되어 있습니다.

## Light built-ins
 - 라이트 프로세서 함수는 3D에서와 2D에서 다르게 작동합니다.
   CanvasItem 셰이더에서 셰이더는 그려지는 개체에 대해 한 번 호출된 다음 장면의 해당 개체에 닿는 각 조명에 대해 한 번씩 호출됩니다.
   해당 객체에 대해 라이트 패스가 발생하지 않도록 하려면 render_mode unshaded를 사용하십시오.
   해당 오브젝트에 대해 라이트 패스만 발생시키려면 render_mode light_only를 사용하십시오. 빛으로 가려진 곳에서만 개체를 ​​표시하려는 경우에 유용할 수 있습니다.
 - 셰이더가 라이트 패스에 있으면 AT_LIGHT_PASS 변수가 true가 됩니다.
 - 내장변수들
 > - in vec4 FRAGCOORD : 셀 중심의 좌표. 화면 공간에서. xy는 창에서 위치를 지정하고 z는 DEPTH가 사용되지 않는 경우 fragement 깊이를 지정합니다. 원점은 왼쪽 아래입니다.
 > - in vec3 NORMAL. Normal입력. 이 값이 전달되더라도 노멀계산은 여전히 ​​이 함수 외부에서 발생합니다.
 > - in vec2 UV : 프래그먼트 함수의 UV와 동일한 정점 함수의 UV.
 > - in vec4 COLOR : Color입력. 이것은 조각 함수의 출력입니다(MODULATE가 셰이더의 어떤 함수에서도 사용되지 않는 경우 최종 변조가 적용된 상태).
 > - in vec4 MODULATE : 최종 변조 색상. 사용하는 경우 Fragment 기능 이후 COLOR에 자동으로 modulate가 곱해지지 않습니다.
 > - sampler2D TEXTURE : CanvasItem에 사용 중인 현재 텍스처입니다.
 > - in vec2 TEXTURE_PIXEL_SIZE : 기본 2D 텍스처의 정규화된 픽셀 크기입니다. 텍스처 크기가 64x32px인 스프라이트의 경우 TEXTURE_PIXEL_SIZE = vec2(1/64, 1/32)
 > - in vec2 SCREEN_UV : SCREEN_TEXTURE 좌표(화면 텍스처와 함께 사용).
 > - in vec2 POINT_COORD : UV for Point Sprite.
 > - inout vec2 LIGHT_VEC : 로컬 좌표에서 빛에서 조각까지의 벡터. 노멀 맵을 사용할 때 조명 방향을 변경하도록 수정할 수 있습니다.
 > - inout vec2 SHADOW_VEC : 로컬 좌표에서 빛에서 조각까지의 벡터. 그림자 계산을 변경하도록 수정할 수 있습니다.
 > - inout float LIGHT_HEIGHT : 빛의 높이. normal을 사용할 때만 효과적입니다.
 > - inout vec4 LIGHT_COLOR : Light의 색상
 > - in vec2 LIGHT_UV : Light 텍스쳐를 위한 UV
 > - out vec4 SHADOW_COLOR : Light의 그림자 색상
 > - inout vec4 LIGHT : 라이트 텍스처 및 출력 색상의 값입니다. 수정할 수 있습니다. 사용하지 않으면 조명 기능이 무시됩니다.
  


   
