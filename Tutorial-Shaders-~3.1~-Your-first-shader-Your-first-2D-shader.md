Tutorial Shaders ~3.1~ Your first shader Your first 2D shader
# 링크 
 - https://docs.godotengine.org/en/3.5/tutorials/shaders/your_first_shader/your_first_2d_shader.html

# Your first 2D shader
## 소개
 - 셰이더는 GPU에서 실행되고 그래픽 렌더링에 사용되는 특수 프로그램입니다. 모든 최신 렌더링은 셰이더로 수행됩니다. 셰이더가 무엇인지에 대한 자세한 설명은 tutorial 1 Introduction to shaders를 참조하십시오.
 - 이 튜토리얼은 정점 및 프래그먼트 기능을 모두 사용하여 셰이더를 작성하는 과정을 안내하여 셰이더 프로그램 작성의 실용적인 측면에 초점을 맞춥니다. 이 튜토리얼은 셰이더에 대한 절대 초보자를 대상으로 합니다
 - 참고 : 셰이더 작성 경험이 있고 셰이더가 Godot에서 작동하는 방식에 대한 개요를 찾고 있다면 Tutorial 2 Shading Reference를 참조하십시오.

## Setup
 - CanvasItem 쉐이더는 모든 2D를 그리는데 사용된다. 
 - 셰이더를 사용하려면 오브젝트에에 어태치해야하는 Material 내부에 셰이더를 어태치해야 합니다.
   Material은 Resource의 한 유형입니다. 동일한 Mateiral로 여러 객체를 그리려면 각 객체에 Material을 attach(부착)해야 합니다.
 - CanvasItem에서 파생된 모든 개체에는 Material(재질) 속성이 있습니다.
   여기에는 모든 GUI 요소, Sprites, TileMaps, MeshInstance2Ds 등이 포함됩니다. 또한 부모의 재질을 상속하는 옵션도 있습니다.
   부모의 머티리얼을 물려받는 옵션도 있습니다. 이는 동일한 머티리얼을 사용하려는 노드가 많은 경우에 유용할 수 있습니다.
 - 시작하려면 Sprite 노드를 만듭니다. 모든 CanvasItem을 사용할 수 있지만 이 자습서에서는 Sprite를 사용합니다.
 - Inspector에서 "[empty]"라고 표시된 "Texture" 옆을 클릭하고 "Load"를 선택한 다음 "Icon.png"를 선택합니다.
   새 프로젝트의 경우 Godot 아이콘입니다. 이제 뷰포트에 아이콘이 표시되어야 합니다
 - 그런 다음 Inspector에서 CanvasItem 섹션 아래를 내려다보고 "Material" 옆을 클릭하고 "New ShaderMaterial"을 선택합니다.
   이렇게 하면 새 재료 리소스가 생성됩니다. 나타나는 구를 클릭하십시오.
   현재 Godot는 사용자가 CanvasItem 셰이더를 작성하는지 Spatial Shader를 작성하는지 알지 못하고 Spatial shader의 출력을 미리보여줍니다. 지금 보고 계신 것은 기본 Spatial Shader의 출력입니다.
 - "Shader" 옆을 클릭하고 "New Shader"를 선택합니다. 마지막으로 새 셰이더 리소스를 클릭하면 셰이더 편집기가 열립니다. 이제 첫 번째 셰이더 작성을 시작할 준비가 되었습니다.

## 첫 번째 CanvasItem 셰이더
 - Godot에서 모든 셰이더는 셰이더 유형을 지정하는 줄로 시작합니다. 다음 형식을 사용합니다.
   ~~~
   shader_type canvas_item;
   ~~~
 - CanvasItem 셰이더를 작성하고 있기 때문에 첫 번째 줄에 canvas_item을 지정합니다. 모든 코드는 이 선언 아래에 있습니다.
 - 이 라인은 어떤 내장 변수와 함수를 제공할지 엔진에 알려줍니다.
 - Godot에서는 세 가지 함수을 재정의하여 셰이더 작동 방식을 제어할 수 있습니다. vertex, fragment, light
   이 튜토리얼에서는 정점 및 프래그먼트 함수를 모두 사용하여 셰이더를 작성하는 과정을 안내합니다.
   light 함수는 vertex 및 fragement 보다 훨씬 더 복잡하므로 여기서는 다루지 않습니다.

## 첫 번쨰 fragment 함수
 - fragment 함수는 Sprite의 모든 픽셀에 대해 실행되며 해당 픽셀의 색상을 결정합니다.
 - 그들은 Sprite에 의해 커버되는 픽셀로 제한됩니다. 즉, 예를 들어 Sprite 주위에 윤곽선을 만드는 데 픽셀을 사용할 수 없습니다.
 - 가장 기본적인 프래그먼트 기능은 모든 픽셀에 단일 색상을 할당하는 것 외에는 아무것도 하지 않습니다.
 - 내장 변수 COLOR에 vec4를 작성하여 그렇게 합니다. vec4는 4개의 숫자로 벡터를 구성하는 약어입니다. 
   벡터에 대한 자세한 내용은 벡터 수학 튜토리얼을 참조하세요. COLOR는 (fragement)조각 함수에 대한 입력 변수이자 최종 출력입니다.
   ~~~
   void fragment(){
     COLOR = vec4(0.4, 0.6, 0.9, 1.0);
   }
   ~~~
   
   ![](https://docs.godotengine.org/en/3.5/_images/blue-box.png)
 
 - 축하해요! 끝났습니다. Godot에서 첫 번째 셰이더를 성공적으로 작성했습니다.
 - 이제 일을 더 복잡하게 만들어 봅시다.
 - COLOR 계산에 사용할 수 있는 조각 함수에 대한 많은 입력이 있습니다. UV도 그 중 하나입니다. UV 좌표는 스프라이트에 지정되며(당신도 모르게!) 메쉬의 각 부분에 대한 텍스처에서 읽을 위치를 셰이더에 알려줍니다.
 - 프래그먼트 함수에서는 UV로부터 읽을 수만 있지만 다른 함수에서 사용하거나 값을 COLOR에 직접 할당할 수 있습니다.
 - UV는 왼쪽에서 오른쪽으로 그리고 위에서 아래로 0-1 사이에서 변합니다.
   ![](https://docs.godotengine.org/en/3.5/_images/iconuv.png)
   
   ~~~
   void fragment() {
     COLOR = vec4(UV, 0.5, 1.0);
   }
   ~~~
   
   ![](https://docs.godotengine.org/en/3.5/_images/UV.png)
 
### TEXTURE 내장함수 사용하기
 - Sprite에서 색상을 조정하려는 경우 아래 코드와 같이 텍스처에서 색상을 수동으로 조정할 수 없습니다.
   ~~~
   void fragment(){
     //this shader will result in an all white rectangle
     COLOR.b = 1.0;
   }
   ~~~
 - 기본 (fragment)조각 함수는 텍스처에서 읽어서 표시합니다. 기본 조각 기능을 덮어쓰면 해당 기능이 손실되므로 직접 구현해야 합니다.
   텍스처 함수를 사용하여 텍스처에서 읽습니다. Sprite와 같은 특정 노드에는 TEXTURE를 사용하여 셰이더에서 액세스할 수 있는 전용 텍스처 변수가 있습니다. UV 및 texture와 함께 사용하여 스프라이트를 그립니다.
   ~~~
   void fragment(){
     COLOR = texture(TEXTURE, UV); //read from texture
     COLOR.b = 1.0; //set blue channel to 1.0
   }
   ~~~
   ![](https://docs.godotengine.org/en/3.5/_images/blue-tex.png)

### Uniform 입력
 - 유니폼 입력은 전체 셰이더에 걸쳐 동일한 셰이더로 데이터를 전달하는 데 사용됩니다.
 - 다음과 같이 셰이더 상단에서 유니폼을 정의하여 유니폼을 사용할 수 있습니다.
   ~~~
   uniform float size;
   ~~~
 - 사용법에 대한 자세한 내용은 튜토리얼 2 Shading Reference 문서를 참조하세요.
 - Sprite에서 파란색의 양을 변경하려면 유니폼을 추가하십시오.
   ~~~
   uniform float blue = 1.0; // you can assign a default value to uniforms

   void fragment(){
     COLOR = texture(TEXTURE, UV); //read from texture
     COLOR.b = blue;
   }
   ~~~
   
 - 이제 편집기에서 Sprite의 파란색 양을 변경할 수 있습니다. 셰이더를 생성한 곳 아래의 인스펙터를 다시 살펴보십시오.
   "Shader Param"이라는 섹션이 표시됩니다. 해당 섹션을 펼치면 방금 선언한 유니폼이 표시됩니다. 편집기에서 값을 변경하면 셰이더에서 제공한 기본값을 덮어씁니다.

### 코드에서 셰이더와 상호작용하기
 - 노드의 재료 리소스에서 호출되는 set_shader_param() 함수를 사용하여 코드에서 유니폼을 변경할 수 있습니다. 스프라이트 노드를 사용하면 다음 코드를 사용하여 파란색 유니폼을 설정할 수 있습니다.
   ~~~
   var blue_value = 1.0
   material.set_shader_param("blue", blue_value)
   ~~~
 
 - 유니폼의 이름은 문자열입니다. 문자열은 철자와 대소문자를 포함하여 셰이더에 쓰여진 방식과 정확히 일치해야 합니다.
 
## 첫 번째 vertex 함수
 - 이제 프래그먼트 함수가 있으므로 정점 함수를 작성해 보겠습니다.
 - vertex 함수를 사용하여 화면에서 각 정점이 끝나야 하는 위치를 계산합니다.
 - 정점함수에서 가장 중요한 변수는 VERTEX 입니다. 처음에는 모델의 정점 좌표를 지정하지만 해당 정점을 실제로 그릴 위치를 결정하기 위해 쓰기도 합니다.
   VERTEX는 처음에 로컬 공간에 표시되는 vec2입니다(즉, 카메라, 뷰포트 또는 부모 노드에 상대적이지 않음).
 - VERTEX에 직접 추가하여 정점을 오프셋할 수 있습니다.
   ~~~
   void vertex() {
     VERTEX += vec2(10.0, 0.0);
   }
   ~~~
 - TIME 내장 변수와 결합하여 간단한 애니메이션에 사용할 수 있습니다.
   ~~~
   void vertex() {
     // Animate Sprite moving in big circle around its location
     VERTEX += vec2(cos(TIME)*100.0, sin(TIME)*100.0);
   }
   ~~~

## 결론
 - 셰이더의 핵심은 지금까지 본 것처럼 VERTEX 및 COLOR를 계산합니다. 이러한 변수에 값을 할당하기 위한 보다 복잡한 수학적 전략을 구상하는 것은 귀하에게 달려 있습니다.
 - 영감을 얻으려면 고급 셰이더 자습서를 살펴보고 Shadertoy 및 The Book of Shaders와 같은 다른 사이트를 살펴보십시오.