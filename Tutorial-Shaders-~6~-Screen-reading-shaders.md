Tutorial Shaders ~6~ Screen-reading shaders
# 링크 
 - https://docs.godotengine.org/en/3.5/tutorials/shaders/screen-reading_shaders.html

# 소개
 - 작성 중인 동일한 화면에서 읽는 셰이더를 만드는 것이 종종 바람직합니다.
   OpenGL 또는 DirectX와 같은 3D API는 내부 하드웨어 제한으로 인해 이를 매우 어렵게 만듭니다.
   GPU는 매우 병렬적이므로 읽기 및 쓰기는 모든 종류의 캐시 및 일관성 문제를 일으킵니다. 결과적으로 최신 하드웨어조차도 이를 제대로 지원하지 않습니다.
 - 해결 방법은 화면 또는 화면의 일부를 백 버퍼에 복사한 다음 그리는 동안 읽는 것입니다. Godot는 이 과정을 쉽게 해주는 몇 가지 도구를 제공합니다.

# SCREEN_TEXTURE built-in texture
 - Godot 셰이딩 언어에는 SCREEN_TEXTURE(및 3D의 경우 깊이에 대한 DEPTH_TEXTURE)라는 특수 텍스처가 있습니다.
  screen의 UV를 인수로 취하고 색상값인 vec3 RGB를 반환합니다. 특수 내장된 varying: SCREEN_UV를 사용하여 현재 프래그먼트를 위한 UV를 얻을 수 있습니다. 
  결과적으로 이 간단한 canvas_item 조각 셰이더는 다음과 같습니다.
  ~~~
  void fragment() {
       COLOR = textureLod(SCREEN_TEXTURE, SCREEN_UV, 0.0);
   }
  ~~~
 
 - 결과적으로는 눈에 보이지 않는 물체가 됩니다. 왜냐하면 그것은 단지 뒤에 있는 것을 보여주기 때문입니다.
 - textureLod를 사용해야 하는 이유는 Godot가 화면 청크를 다시 복사할 때 밉맵에 효율적으로 분리 가능한 가우시안 블러를 수행하기 때문입니다
 - 이를 통해 화면에서 읽을 수 있을 뿐만 아니라 비용없이 다른 양의 블러로 읽을 수 있습니다.
 - 참고 : 성능 저하 및 이전 장치와의 호환성으로 인해 GLES2에서 밉맵이 생성되지 않습니다.

# SCREEN_TEXTURE 예제
 - SCREEN_TEXTURE는 많은 용도로 사용할 수 있습니다. 다운로드하여 보고 배울 수 있는 Screen Space Shaders에 대한 특별 데모가 있습니다. 한 가지 예는 밝기, 대비 및 채도를 조정하는 간단한 셰이더입니다.
   ~~~
   shader_type canvas_item;

   uniform float brightness = 1.0;
   uniform float contrast = 1.0;
   uniform float saturation = 1.0;

   void fragment() {
       vec3 c = textureLod(SCREEN_TEXTURE, SCREEN_UV, 0.0).rgb;

       c.rgb = mix(vec3(0.0), c.rgb, brightness);
       c.rgb = mix(vec3(0.5), c.rgb, contrast);
       c.rgb = mix(vec3(dot(vec3(1.0), c.rgb) * 0.33333), c.rgb, saturation);

       COLOR.rgb = c;
   }

   ~~~
# Behind the Scene
 - 이것은 마술처럼 보이지만 그렇지 않습니다. 2D에서 SCREEN_TEXTURE 내장 기능은 그리려는 노드에서 처음 발견될 때 백 버퍼에 전체 화면 복사를 수행합니다.
   셰이더에서 이를 사용하는 후속 노드는 비효율적이기 때문에 화면을 복사하지 않습니다.
   3D에서 화면은 불투명한 geometry pass후에 투명 geometry pass 전에 복사되므로 투명한 개체는 SCREEN_TEXTURE에서 캡처되지 않습니다.
 - 결과적으로 2D에서 SCREEN_TEXTURE를 사용하는 셰이더가 겹치면 두 번째 셰이더가 첫 번째 셰이더의 결과를 사용하지 않아 예기치 않은 시각적 효과가 발생합니다.
   ![](https://docs.godotengine.org/en/3.5/_images/texscreen_demo1.png)
 
 - 위의 이미지에서 두 번째 구체(오른쪽 위)는 SCREEN_TEXTURE에 대해 아래의 첫 번째 것과 동일한 소스를 사용하므로 첫 번째 구체가 "사라지거나" 보이지 않습니다.
 - 2D에서는 BackBufferCopy(https://docs.godotengine.org/en/3.5/classes/class_backbuffercopy.html#class-backbuffercopy) 노드를 통해 이 문제를 수정할 수 있으며 두 영역 사이에서 인스턴스화할 수 있습니다. BackBufferCopy는 화면 영역 또는 전체 화면을 지정하여 작동할 수 있습니다.
   ![](https://docs.godotengine.org/en/3.5/_images/texscreen_bbc.png)
 
 - 올바른 백 버퍼 복사를 사용하면 두 구가 올바르게 혼합됩니다.
   ![] (https://docs.godotengine.org/en/3.5/_images/texscreen_demo2.png)
 
 - 3D에서는 SCREEN_TEXTURE가 한 번만 캡처되기 때문에 이 특정 문제를 해결하기 위한 유연성이 떨어집니다.
   에서 SCREEN_TEXTURE를 사용할 때는 투명한 개체를 캡처하지 않고 개체 앞에 있는 일부 불투명한 개체를 캡처할 수 있으므로 주의하십시오.
 
 - 객체와 동일한 위치에 카메라가 있는 뷰포트를 생성한 다음 SCREEN_TEXTURE 대신 뷰포트의 텍스처를 사용하여 3D에서 백 버퍼 논리를 재현할 수 있습니다.

# Back-buffer logic
 - 따라서 명확하게 하기 위해 Godot에서 백버퍼 복사 논리가 작동하는 방식은 다음과 같습니다.
 > - 노드가 SCREEN_TEXTURE를 사용하는 경우 해당 노드를 그리기 전에 전체 화면이 백 버퍼에 복사됩니다. 이것은 처음에만 발생합니다. 후속 노드는 이를 트리거하지 않습니다.
 > - 위 시점의 상황 이전에 BackBufferCopy 노드가 처리된 경우(SCREEN_TEXTURE가 사용되지 않았더라도) 위 시점에서 설명한 동작이 발생하지 않습니다.즉, 전체 화면의 자동 복사는 노드에서 SCREEN_TEXTURE가 처음으로 사용되고 이전에 트리 순서에서 BackBufferCopy 노드(비활성화되지 않음)가 발견되지 않은 경우에만 발생합니다.
 > - BackBufferCopy는 전체 화면 또는 영역을 복사할 수 있습니다. 특정 영역(전체 화면 아님)으로 설정하고 셰이더가 복사된 영역에 없는 픽셀을 사용하는 경우 해당 읽기 결과는 정의되지 않습니다(대부분 이전 프레임의 가비지). 즉, BackBufferCopy를 사용하여 화면 영역을 다시 복사한 다음 다른 영역에서 SCREEN_TEXTURE를 사용할 수 있습니다. 이 행동을 피하십시오!

# DEPTH_TEXTURE
 - 3D 셰이더의 경우 화면 깊이 버퍼에 액세스하는 것도 가능합니다. 이를 위해 DEPTH_TEXTURE 내장이 사용됩니다. 이 텍스처는 선형이 아닙니다. 역 투영 행렬을 통해 변환해야 합니다.
 - 다음 코드는 그려지는 픽셀 아래의 3D 위치를 검색합니다.
   ~~~
   void fragment() {
       float depth = textureLod(DEPTH_TEXTURE, SCREEN_UV, 0.0).r;
       vec4 upos = INV_PROJECTION_MATRIX * vec4(SCREEN_UV * 2.0 - 1.0, depth * 2.0 - 1.0, 1.0);
       vec3 pixel_position = upos.xyz / upos.w;
   }
   ~~~