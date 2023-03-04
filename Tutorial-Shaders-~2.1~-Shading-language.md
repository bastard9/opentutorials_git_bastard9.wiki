Tutorial Shaders ~2~ shading reference Shading language
# 링크 
 - https://docs.godotengine.org/en/3.5/tutorials/shaders/shader_reference/index.html

# Shading language

## 소개 
 - Godot는 GLSL ES 3.0과 유사한 셰이딩 언어를 사용합니다. 대부분의 데이터 유형과 함수가 지원되며 나머지 몇 개는 시간이 지남에 따라 추가될 것입니다.
 - 이미 GLSL에 익숙하다면 튜토리얼 7 Godot 셰이더 마이그레이션 가이드는 일반 GLSL에서 Godot의 셰이딩 언어로 전환하는 데 도움이 되는 리소스입니다.

## 데이터
 대부분의 GLSL ES 3.0 데이터 유형이 지원됩니다.
 - void : 아무것도 반환하지 않는 함수에만 유용한 Void 데이터 유형입니다.
 - bool : 부울 데이터 유형은 true 또는 false만 포함할 수 있습니다.
 - bvec2 : 부울의 2성분 벡터.
 - bvec3 : 부울의 3성분 벡터.
 - bvec4 : 부울의 4성분 벡터.
 - int : 부호 있는 스칼라 정수
 - ivec2 : 부호 있는 정수로 구성된 2성분 벡터입니다.
 - ivec3 : 부호 있는 정수로 구성된 3성분 벡터입니다.
 - ivec4 : 부호 있는 정수로 구성된 4성분 벡터입니다.
 - uint : 부호 없는 정수. 음수를 포함할 수 없습니다. 
 - uvec2 : 부호 없는 정수의 2성분 벡터.
 - uvec3 : 부호 없는 정수의 3성분 벡터.
 - uvec4 : 부호 없는 정수의 4성분 벡터.
 - float : 부동소수점 스칼라
 - vec2 : 부동소수점값의 2성분 벡터.
 - vec3 : 부동소수점값의 3성분 벡터.
 - vec4 : 부동소수점값의 4성분 벡터.
 - mat2 : 열 주요 순서의 2x2 행렬
 - mat3 : 열 주요 순서의 3x3 행렬
 - mat4 : 열 주요 순서의 4x4 행렬
 - sampler2D : float으로 읽는 2D텍스쳐 바인딩을 위한 샘플러타입
 - isampler2D : 부호있는 정수로 읽는 2D텍스쳐 바인딩을 위한 샘플러타입
 - usampler2D : 부호없는 정수로 읽는 2D텍스쳐 바인딩을 위한 샘플러타입
 - sampler2DArray : float으로 읽는 2D텍스쳐 배열 바인딩을 위한 샘플러타입
 - isampler2DArray : 부호있는 정수로 읽는 2D텍스쳐 배열 바인딩을 위한 샘플러타입
 - usampler2DArray : 부호없는 정수로 읽는 2D텍스쳐 배열 바인딩을 위한 샘플러타입
 - sampler3D : float으로 읽는 3D텍스쳐 바인딩을 위한 샘플러타입
 - isampler3D : 부호있는 정수로 읽는 3D텍스쳐 바인딩을 위한 샘플러타입
 - usampler3D : 부호없는 정수로 읽는 3D텍스쳐 바인딩을 위한 샘플러타입
 - samplerCube : float으로 읽는 큐브맵 바인딩을 위한 샘플러타입

### Casting
 - GLSL ES 3.0과 마찬가지로 스칼라와 크기는 같지만 유형이 다른 벡터 간의 암시적 캐스팅은 허용되지 않습니다. 
   크기가 다른 유형의 캐스팅도 허용되지 않습니다. 변환은 생성자를 통해 명시적으로 수행되어야 합니다
 - 예제
   ~~~
   float a = 2; // invalid
   float a = 2.0; // valid
   float a = float(2); // valid
   ~~~
 - 기본 정수 상수는 부호가 있으므로 무부호로 변환하려면 항상 캐스팅이 필요합니다.
   ~~~
   int a = 2; // valid
   uint a = 2; // invalid
   uint a = uint(2); // valid
   ~~~

### Members
 - 벡터 유형의 개별 스칼라 멤버는 "x", "y", "z" 및 "w" 멤버를 통해 액세스됩니다.
   또는 "r", "g", "b" 및 "a"를 사용하는 것도 작동하며 동일합니다. 귀하의 필요에 가장 적합한 것을 사용하십시오.
 - 행렬의 경우 m[column][row] 인덱싱 구문을 사용하여 각 스칼라에 액세스하거나 m[idx]를 사용하여 행 인덱스로 벡터에 액세스합니다.
   예를 들어 mat4에서 객체의 y 위치에 액세스하려면 m[3][1]을 사용합니다.

### Constructing
 - 벡터 유형의 생성은 항상 다음을 통과해야 합니다.
   ~~~
   // The required amount of scalars
   vec4 a = vec4(0.0, 1.0, 2.0, 3.0);
   // Complementary vectors and/or scalars
   vec4 a = vec4(vec2(0.0, 1.0), vec2(2.0, 3.0));
   vec4 a = vec4(vec3(0.0, 1.0, 2.0), 3.0);
   // A single scalar for the whole vector
   vec4 a = vec4(0.0);
   ~~~
 - 행렬 유형을 구성하려면 행렬과 동일한 차원의 벡터가 필요합니다. matx(float) 구문을 사용하여 대각 행렬을 만들 수도 있습니다. 따라서 mat4(1.0)은 identity 행렬입니다.  
   ~~~
   mat2 m2 = mat2(vec2(1.0, 0.0), vec2(0.0, 1.0));
   mat3 m3 = mat3(vec3(1.0, 0.0, 0.0), vec3(0.0, 1.0, 0.0), vec3(0.0, 0.0, 1.0));
   mat4 identity = mat4(1.0);
   ~~~
 - 행렬은 다른 차원의 행렬에서 만들 수도 있습니다.두 가지 규칙이 있습니다 
   더 큰 행렬이 더 작은 행렬에서 구성되는 경우 추가 행과 열은 항등 행렬에 있는 값으로 설정됩니다.
   더 큰 행렬에서 더 작은 행렬이 구성되는 경우 더 큰 행렬의 맨 위 왼쪽 부분 행렬이 사용됩니다.
   ~~~
   mat3 basis = mat3(WORLD_MATRIX);
   mat4 m4 = mat4(basis);
   mat2 m2 = mat2(m4);
   ~~~
### Swizzling
 - 결과가 다른 벡터 유형(또는 스칼라)인 한 구성 요소의 모든 조합을 임의 순서로 얻을 수 있습니다. 이것은 설명된 것보다 보여지는 것이 더 쉽습니다.
   ~~~
   vec4 a = vec4(0.0, 1.0, 2.0, 3.0);
   vec3 b = a.rgb; // Creates a vec3 with vec4 components.
   vec3 b = a.ggg; // Also valid; creates a vec3 and fills it with a single vec4 component.
   vec3 b = a.bgr; // "b" will be vec3(2.0, 1.0, 0.0).
   vec3 b = a.xyz; // Also rgba, xyzw are equivalent.
   vec3 b = a.stp; // And stpq (for texture coordinates).
   float c = b.w; // Invalid, because "w" is not present in vec3 b.
   vec3 c = b.xrt; // Invalid, mixing different styles is forbidden.
   b.rrr = a.rgb; // Invalid, assignment with duplication.
   b.bgr = a.rgb; // Valid assignment. "b"'s "blue" component will be "a"'s "red" and vice versa.
   ~~~
### Precision
 - 데이터 유형에 정밀도 수정자를 추가할 수 있습니다. uniform(유니폼), variable(변수), argument(인자)및 varying가변에 사용하십시오
   ~~~
   lowp vec4 a = vec4(0.0, 1.0, 2.0, 3.0); // low precision, usually 8 bits per component mapped to 0-1
   mediump vec4 a = vec4(0.0, 1.0, 2.0, 3.0); // medium precision, usually 16 bits or half float
   highp vec4 a = vec4(0.0, 1.0, 2.0, 3.0); // high precision, uses full float or integer range (default)
   ~~~
 - 일부 작업에 대해 낮은 정밀도를 사용하면 관련된 수학 속도를 높일 수 있습니다(정밀도가 떨어지는 대가로). 이는 정점 프로세서 기능(대부분의 경우 전체 정밀도가 필요한 경우)에서는 거의 필요하지 않지만 fragment(조각) 프로세서에서는 종종 유용합니다.
 - 일부 아키텍처(주로 모바일)는 이로부터 상당한 이점을 얻을 수 있지만 정밀도 간 변환의 추가 오버헤드와 같은 단점이 있습니다
   자세한 내용은 대상 아키텍처의 설명서를 참조하십시오. 대부분의 경우 모바일 드라이버는 일관되지 않거나 예기치 않은 동작을 유발하므로 필요한 경우가 아니면 정밀도를 지정하지 않는 것이 가장 좋습니다.

## Arrays
 - 배열은 유사한 유형의 여러 변수에 대한 컨테이너입니다. 참고: Godot 3.2부터는  local로컬 및 varying가변 배열만 구현되었습니다.
### Local arrays
 - 로컬 배열은 함수에서 선언됩니다. sampler를 제외하고 허용된 모든 데이터 타입을 사용할 수 있습니다. 
   배열 선언은 [const] + [precision] + typename + identifier + [array size] 와 같은 C스타일 구문을 따릅니다. 
   ~~~
   void fragment() {
       float arr[3];
   }
   ~~~
 - 다음과 같이 처음에 초기화할 수 있습니다. 
   ~~~
   float float_arr[3] = float[3] (1.0, 0.5, 0.0); // first constructor

   int int_arr[3] = int[] (2, 1, 0); // second constructor

   vec2 vec2_arr[3] = { vec2(1.0, 1.0), vec2(0.5, 0.5), vec2(0.0, 0.0) }; // third constructor

   bool bool_arr[] = { true, true, false }; // fourth constructor - size is defined automatically from the element count
   ~~~
 - 하나의 표현식에서 여러 배열(크기가 다른 경우에도)을 선언할 수 있습니다. 
   ~~~
   float a[3] = float[3] (1.0, 0.5, 0.0),
   b[2] = { 1.0, 0.5 },
   c[] = { 0.7 },
   d = 0.0,
   e[5];
   ~~~
 - 배열 요소에 액세스하려면, 인덱스구문을 사용합니다. 
   ~~~
   float arr[3];

   arr[0] = 1.0; // setter

   COLOR.r = arr[0]; // getter
   ~~~
 - 배열에는 또한 내장 함수 .length() 가 있습니다. (내장 length() 함수와 혼동하지 마십시오.) 어떤 파라미터도 허용하지 않으면 배열의 크기를 반환합니다. 
   ~~~
   float arr[] = { 0.0, 1.0, 0.5, -1.0 };
   for (int i = 0; i < arr.length(); i++) {
       // ...
   }
   ~~~
 - 참고 : 0보다 작거나 배열 크기보다 큰 인덱스를 사용하면 셰이더가 충돌하고 렌더링이 중단됩니다. 이를 방지하려면 length(), if 또는 clamp() 함수를 사용하여 인덱스가 0과 배열 길이 사이에 있도록 합니다.
         항상 신중하게 코드를 테스트하고 확인하십시오. 상수 표현식이나 간단한 숫자를 전달하면 편집기는 이 충돌을 방지하기 위해 경계를 확인합니다.

## Constants
 - 변수 선언 전에 const 키워드를 사용하여 해당 변수를 변경할 수 없게 만듭니다. 즉, 수정할 수 없습니다. 
   샘플러를 제외한 모든 기본 유형은 상수로 선언할 수 있습니다. 상수 값에 액세스하고 사용하는 것이 uniform을 사용하는 것보다 약간 더 빠릅니다. 상수는 선언 시 초기화해야 합니다.
   ~~~
   const vec2 a = vec2(0.0, 1.0);
   vec2 b;

   a = b; // invalid
   b = a; // valid
   ~~~
 - 상수는 수정할 수 없으며 추가로 힌트를 가질 수 없지만 여러 상수(동일한 유형인 경우)를 단일 표현식으로 선언할 수 있습니다.
   ~~~
   const vec2 V1 = vec2(1, 1), V2 = vec2(2, 2);
   ~~~
 - 변수와 마찬가지로 배열도 const로 선언할 수 있습니다.
   ~~~
   const float arr[] = { 1.0, 0.5, 0.0 };

   arr[0] = 1.0; // invalid

   COLOR.r = arr[0]; // valid
   ~~~
 - 상수는 전역적으로(함수 외부) 또는 로컬로(함수 내부) 선언할 수 있습니다.
   전역 상수는 수정할 필요가 없는 셰이더 전체의 값에 액세스하려는 경우에 유용합니다.
   유니폼과 마찬가지로 전역 상수는 모든 셰이더 단계 간에 공유되지만 셰이더 외부에서는 액세스할 수 없습니다.
   ~~~
   shader_type spatial;

   const float PI = 3.14159265358979323846;
   ~~~

## Operators
 - Godot 셰이딩 언어는 GLSL ES 3.0과 동일한 연산자 세트를 지원합니다. 다음은 우선 순위에 따른 목록입니다.
 > 순위 1 : 괄호그룹화 : ()
 > 순위 2 : 단항연산자  :  +,-,!,~
 > 순위 3 : 곱셈연산자  : /,*,%
 > 순위 4 : 덧셈연산자  : +,-
 > 순위 5 : 비트쉬프트  : <<, >>
 > 순위 6 : 관계연산자  : <,>, <=, >=
 > 순위 7 : 동등연산자  : ==, !=
 > 순위 8 : 비트 AND  : &
 > 순위 9 : 비트 XOR  : ^
 > 순위 10: 비트 OR   : |
 > 순위 11: 로직 AND  : &&
 > 순위 12: 로직 OR   : ||
 
## Flow control
 - Godot Shading 언어는 가장 일반적인 타입의 흐름제어를 지원합니다. 
   ~~~
   // if and else
   if (cond) {
   
   } else {
   
   }

   // switch
   switch(i) { // signed integer expression
       case -1:
           break;
       case 0:
           return; // break or return
       case 1: // pass-through
       case 2:
           break;
       //...
       default: // optional
           break;
   }

   // for loops
   for (int i = 0; i < 10; i++) {
   
   }

   // while
   while (true) {
   
   }

   // do while
   do {
   
   } while(true);
   ~~~
 - 최신 GPU 에서는 무한 루프가 존재할 수 있으며, 애플리케이션(에디터 포함)을 정지시킬 수 있습니다. godot는 이것으로부터 당신을 보호할 수 없습니다. 실수하지 않도록 조심하세요
 - 경고 : GLES2 프로젝트를 HTML5로 내보낼 때 WebGL 1.0이 사용됩니다. WebGL 1.0은 동적 루프를 지원하지 않으므로 이를 사용하는 셰이더는 작동하지 않습니다.

## Discarding
 - Fragment 및 Light 함수는 discard 키워드를 사용할 수 있습니다. 사용하는 경우 조각이 삭제되고 아무 것도 기록되지 않습니다.

## Functions
 - Godot 셰이더에서 함수를 정의하는 것이 가능합니다. 다음 구문을 사용합니다.
   ~~~
   ret_type func_name(args) {
       return ret_type; // if returning a value
   }

   // a more specific example:

   int sum2(int a, int b) {
       return a + b;
   }
   ~~~
 - 호출하는 함수는 상위에 정의된(에디터에서 더 높은위치) 함수만 호출할 수 있습니다. 
 - 함수 인수는 특수 한정자를 가질 수 있습니다
 > - in : 인수가 읽기 전용임을 의미합니다(기본값).
 > - out : 인수가 쓰기 전용임을 의미합니다.
 > - inout : 인수가 참조를 통해 완전히 전달되었음을 의미합니다.
 - 아래 예제
   ~~~
   void sum2(int a, int b, inout int result) {
       result = a + b;
   }
   ~~~
## Varyings
 - 버텍스에서 프래그먼트(또는 라이트) 프로세서 함수로 데이터를 보내려면 varying가변이 사용됩니다.
   그것들은 버텍스 프로세서의 모든 프리미티브 버텍스에 대해 설정되며 값은 프래그먼트 프로세서의 모든 픽셀에 대해 보간됩니다.
   ~~~
   shader_type spatial;

   varying vec3 some_color;

   void vertex() {
       some_color = NORMAL; // Make the normal the color.
   }

   void fragment() {
       ALBEDO = some_color;
   }

   void light() {
       DIFFUSE_LIGHT = some_color * 100; // optionally
   }
   ~~~
 - Varying은 배열이 될 수도 있습니다. 
   ~~~
   shader_type spatial;

   varying float var_arr[3];

   void vertex() {
       var_arr[0] = 1.0;
       var_arr[1] = 0.0;
   }

   void fragment() {
       ALBEDO = vec3(var_arr[0], var_arr[1], var_arr[2]); // red color
   }
   ~~~
 - varying 키워드를 사용하여 fragment 에서 light 프로세서로 데이터를 보낼 수도 있습니다. 이렇게 하려면 fragment에서 할당하고 나중에 light 함수에서 사용할 수 있습니다. 
   ~~~
   shader_type spatial;

   varying vec3 some_light;

   void fragment() {
       some_light = ALBEDO * 100.0; // Make a shining light.
   }

   void light() {
       DIFFUSE_LIGHT = some_light;
   }
   ~~~
 - 커스텀 함수 또는 다음과 같은 light 프로세서 함수에는 varying이 지정되지 않을 수 있습니다. 
   ~~~
   shader_type spatial;

   varying float test;

   void foo() {
       test = 0.0; // Error.
   }

   void vertex() {
       test = 0.0;
   }

   void light() {
       test = 0.0; // Error too.
   }
   ~~~
 - 이 제한은 초기화 전에 잘못된 사용을 방지하기 위해 도입되었습니다.

## 보간 한정자
 - shading(음영) 파이프라인 중에 특정 값이 보간됩니다. 보간 한정자를 사용하여 이러한 보간이 수행되는 방식을 수정할 수 있습니다.
   ~~~
   shader_type spatial;

   varying flat vec3 our_color;

   void vertex() {
       our_color = COLOR.rgb;
   }

   void fragment() {
       ALBEDO = our_color;
   }
   ~~~
 - 두 가지 가능한 보간 한정자가 있습니다.
 > - flat : 값은 보간되지 않습니다.
 > - smooth : 값은 원근법에 맞게 보간됩니다. 이것이 기본값입니다.

## Uniforms 
 - 셰이더에 값을 전달할 수 있습니다
   이들은 전체 셰이더에 대해 전역적이며 유니폼이라고 합니다.
   셰이더가 나중에 머티리얼(material)에 할당되면 유니폼이 편집 가능한 매개변수로 나타납니다. 셰이더 내에서 유니폼을 덮어씌워질 수 없습니다.
   ~~~
   shader_type spatial;

   uniform float some_value;
   ~~~
 - 머티리얼의 에디터에서 유니폼을 설정할 수 있습니다. 또는 GDScript를 통해 설정할 수 있습니다.
   ~~~
   material.set_shader_param("some_value", some_value)
   ~~~
 - 참고 : set_shader_param의 첫 번째 인수는 셰이더의 유니폼 이름입니다. 셰이더파앨내의 유니폼 이름과 정확히 일치해야 합니다. 그렇지 않으면 인식되지 않습니다.
 - void를 제외한 모든 GLSL 유형은 uniform이 될 수 있습니다. 
   또한 Godot는 컴파일러가 유니폼이 사용되는 것과 편집기가 사용자가 유니폼을 수정할 수 있도록 허용하는 방법을 이해할 수 있도록 옵션으로 셰이더 힌트를 제공합니다.
   ~~~
   shader_type spatial;

   uniform vec4 color : hint_color;
   uniform float amount : hint_range(0, 1);
   uniform vec4 other_color : hint_color = vec4(1.0);
   ~~~
 - Godot의 3D 엔진이 선형 색상 공간에서 렌더링하기 때문에 색상으로 제공되는 텍스처에는 적절한 sRGB->선형 변환(즉, hint_albedo)을 위한 힌트가 필요하다는 점을 이해하는 것이 중요합니다.
 - 아래는 힌트의 전체목록입니다. 
 > - 타입(vec4)     : 힌트(hint_color) 	: 칼라로 사용됩니다. 
 > - 타입(int,float): 힌트(hint_range(min,max[,step])) : 범위(최소/최대,단계)의 값으로 제한됩니다
 > - 타입(sampler2D): 힌트(hint_albedo)	: albedo 칼라로 사용되며, 기본 흰색입니다. 
 > - 타입(sampler2D): 힌트(hint_black_albedo):albedo 칼라로 사용되며, 기본 검은색입니다. 
 > - 타입(sampler2D): 힌트(hint_normal)	: 노멀맵으로 사용
 > - 타입(sampler2D): 힌트(hint_white)		: 값으로 사용. 기본 흰색입니다.
 > - 타입(sampler2D): 힌트(hint_black)		: 값으로 사용. 기본 검은색입니다.
 > - 타입(sampler2D): 힌트(hint_aniso)		: 흐름도로서 기본값은 오른쪽입니다.
 
 - GDScript는 GLSL과는 다른 변수 유형을 사용하므로 GDScript에서 셰이더로 변수를 전달할 때 Godot는 유형을 자동으로 변환합니다. 아래는 해당 유형의 표입니다.(좌GDScript, 우 GLSL)
 > - bool		: bool
 > - int		: int
 > - float		: float
 > - Vector2	: vec2
 > - Vector3 	: vec3
 > - Color		: vec4
 > - Transform	: mat4
 > - Transform2D: mat4
 
 - 참고 : GDScript에서 셰이더 유니폼을 설정할 때 주의하십시오. 유형이 일치하지 않아도 오류가 발생하지 않습니다. 쉐이더는 정의되지 않은 동작을 보일 뿐입니다.
 - 유니폼에는 기본값을 할당할 수도 있습니다.
   ~~~
   shader_type spatial;

   uniform vec4 some_vector = vec4(0.0);
   uniform vec4 some_color : hint_color = vec4(1.0);
   ~~~

## 내장 변수들
 - UV, COLOR 및 VERTEX와 같은 많은 내장 변수를 사용할 수 있습니다.
   사용 가능한 변수는 셰이더 유형(spatial, canvas_item, particle)과 사용된 함수(vertex, fragment, lighting)에 따라 다릅니다.
   사용 가능한 내장 변수 목록은 아래에서 해당 쉐이더 유형을 참조하십시오.
 > - Spatial shaders
 > - Canvas item shaders
 > - Particle shaders
 
## 내장 함수들
 - GLSL ES 3.0을 준수하는 많은 내장 함수가 지원됩니다. vec_type(float), vec_int_type, vec_uint_type, vec_bool_type 명명법을 사용하면 스칼라 또는 벡터일 수 있습니다.
 - 참고 : GLES2 백엔드에서 사용할 수 없는 기능 목록은 GLES2와 GLES3 문서의 차이점을 참조하세요. (https://docs.godotengine.org/en/3.5/tutorials/rendering/gles2_gles3_differences.html#doc-gles2-gles3-differences)
 > - vec_type radians (vec_type degrees)	 	: 각도를 라디안 단위로 변환
 > - vec_type degrees (vec_type radians)		: 라이안을 각도 단위로 변환
 > - vec_type sin (vec_type x)					: 사인함수
 > - vec_type cos (vec_type x)					: 코사인함수
 > - vec_type tan (vec_type x)					: 탄젠트함수
 > - vec_type asin (vec_type x)					: 아크사인함수
 > - vec_type acos (vec_type x)					: 아크코사인함수
 > - vec_type atan (vec_type y_over_x)			: 아크탄젠트함수
 > - vec_type atan (vec_type y, vec_type x)		: 벡터를 각도로 변환하는 아크탄젠트
 > - vec_type sinh (vec_type x)					: 하이퍼볼릭 사인
 > - vec_type cosh (vec_type x)					: 하이퍼볼릭 코사인
 > - vec_type tanh (vec_type x)					: 하이퍼볼릭 탄젠트
 > - vec_type asinh (vec_type x)				: 인버스 하이퍼볼릭 사인
 > - vec_type acosh (vec_type x)				: 인버스 하이퍼볼릭 코사인
 > - vec_type atanh (vec_type x)				: 인버스 하이퍼볼릭 탄젠트
 > - vec_type pow (vec_type x, vec_type y)		: 제곱수( x<0 또는 x=0이고y<=0 인 경우 정의되지 않음)
 > - vec_type exp (vec_type x)					: 베이스 e 지수
 > - vec_type exp2 (vec_type x)					: 베이스 2 지수
 > - vec_type log (vec_type x)					: 자연로그
 > - vec_type log2 (vec_type x)					: 기본 2 로그
 > - vec_type sqrt (vec_type x)					: 제곱근
 > - vec_type inversesqrt (vec_type x)			: 역제곱근
 > - vec_type abs (vec_type x)					: 절대값
 > - ivec_type abs (ivec_type x)				: 절대값
 > - vec_type sign (vec_type x)					: 부호
 > - ivec_type sign (ivec_type x)				: 부호
 > - vec_type floor (vec_type x)				: 버림
 > - vec_type round (vec_type x)				: 반올림
 > - vec_type roundEven (vec_type x)			: 가장 가까운 짝수로 반올림
 > - vec_type trunc (vec_type x)				: 잘림(floor와의 차이는 -3.14는 float의 경우 -4 이고, trunc는 -3이다.)
 > - vec_type ceil (vec_type x)					: 올림
 > - vec_type fract (vec_type x)				: 실수중 소수부
 > - vec_type mod (vec_type x, vec_type y)		: x/y의 나머지
 > - vec_type mod (vec_type x , float y)		: x/y의 나머지
 > - vec_type modf (vec_type x, out vec_type i)	: 실수중 소수부를 리턴, 정수는 i로 리턴됨
 > - vec_type min (vec_type a, vec_type b)		: 최소값
 > - vec_type max (vec_type a, vec_type b)		: 최대값
 > - vec_type clamp (vec_type x, vec_type min, vec_type max)	: min, max 사이로 값 제한
 > - float mix (float a, float b, float c)		: 선형 보간
 > - vec_type mix (vec_type a, vec_type b, float c) : 선형보간 (스칼라 계수)
 > - vec_type mix (vec_type a, vec_type b, vec_type c) : 선형보간(벡터 계수)
 > - vec_type mix (vec_type a, vec_type b, bvec_type c): 선형보간(bool벡터 선택)
 > - vec_type step (vec_type a, vec_type b)		: b[i] < a[i] ? 0.0:1.0
 > - vec_type step (float a, vec_type b)		: b[i] <a ? 0.0:1.0
 > - vec_type smoothstep (vec_type a, vec_type b, vec_type c) : 허밋(에르미트) 보간
 > - vec_type smoothstep (float a, float b, vec_type c) : 허밋(에르미트) 보간
 > - bvec_type isnan (vec_type x)				: 스칼라 또는 벡터 구성요소가 Nan이면 true를 반환
 > - bvec_type isinf (vec_type x)				: 스칼라 또는 벡터 구성요소가 INF이면 true를 반환
 > - ivec_type floatBitsToInt (vec_type x)		: Float->Int 비트 복사. 변환은 없음
 > - uvec_type floatBitsToUint (vec_type x)		: Float->UInt 비트복사. 변환은 없음
 > - vec_type intBitsToFloat (ivec_type x)		: Int->Float 비트복사. 변환은 없음
 > - vec_type uintBitsToFloat (uvec_type x)		: UInt->Float 비트복사. 변환은 없음
 > - float length (vec_type x)					: 벡터의 길이
 > - float distance (vec_type a, vec_type b)	: 벡터사이의 거리 즉 길이(a-b)
 > - float dot (vec_type a, vec_type b)			: 내적
 > - vec3 cross (vec3 a, vec3 b)				: 외적
 > - vec_type normalize (vec_type x)			: 단위길이로 정규화
 > - vec3 reflect (vec3 I, vec3 N)				: 반사벡터 함수
 > - vec3 refract (vec3 I, vec3 N, float eta)	: 반사벡터 함수
 > - vec_type faceforward (vec_type N, vec_type I, vec_type Nref) : dot(Nref, I) < 0이면 N을 반환하고 그렇지 않으면 -N을 반환합니다.
 > - mat_type matrixCompMult (mat_type x, mat_type y) : 행렬 성분별 곱셈
 > - mat_type outerProduct (vec_type column, vec_type row) : 행렬 외적
 > - mat_type transpose (mat_type m)			: 전치행렬
 > - float determinant (mat_type m)				: 행렬식
 > - mat_type inverse (mat_type m)				: 역행렬
 > - bvec_type lessThan (vec_type x, vec_type y): int/uint/float 벡터에 대한 < 불벡터 비교
 > - bvec_type greaterThan (vec_type x, vec_type y): int/uint/float 벡터에 대한 > 불벡터 비교
 > - bvec_type lessThanEqual (vec_type x, vec_type y) : int/uint/float 벡터에 대한 <= 불벡터 비교
 > - bvec_type greaterThanEqual (vec_type x, vec_type y) : int/uint/float 벡터에 대한 >= 불벡터 비교
 > - bvec_type equal (vec_type x, vec_type y)	: int/uint/float 벡터에 대한 == 불벡터 비교
 > - bvec_type notEqual (vec_type x, vec_type y): int/uint/float 벡터에 대한 != 불벡터 비교
 > - bool any (bvec_type x)						: 구성요소가 하나라도 true입니다. 
 > - bool all(bvec_type x)						: 모든 구성요소가 true입니다. 
 > - bvec_type not (bvec_type x)				: 불벡터 반전
 > - ivec2 textureSize (sampler2D_type s, int lod) 				: 2D 텍스처의 크기 얻기
 > - ivec3 textureSize (sampler2DArray_type s, int lod)			: 2D 텍스처 배열의 크기 얻기
 > - ivec3 textureSize (sampler3D s, int lod)					: 3D 텍스처의 크기 얻기
 > - ivec2 textureSize (samplerCube s, int lod)					: 큐브맵 텍스처의 크기 얻기
 > - vec4_type texture (sampler2D_type s, vec2 uv [, float bias]) : 2D 텍스쳐 읽기 수행
 > - vec4_type texture (sampler2DArray_type s, vec3 uv [, float bias]) : 2D 텍스처 배열 읽기 수행
 > - vec4_type texture (sampler3D_type s, vec3 uv [, float bias]) : 3D 텍스처 읽기 수행
 > - vec4 texture (samplerCube s, vec3 uv [, float bias])		: 큐브맵 텍스처 읽기 수행
 > - vec4_type textureProj (sampler2D_type s, vec3 uv [, float bias]) : 투영으로 2D 텍스처 읽기 수행
 > - vec4_type textureProj(sampler2D_type s, vec4 uv[, float bias]) : 투영으로 2D 텍스처 읽기 수행
 > - vec4_type textureProj (sampler3D_type s, vec4 uv [, float bias]): 투영으로 3D 텍스처 읽기 수행
 > - vec4_type textureLod(sampler2D_type s, vec2 uv, float lod)	: 커스텀 밉맵에서 2D 텍스처 읽기 수행
 > - vec4_type textureLod (sampler2DArray_type s, vec3 uv, float lod) : 커스텀 밉맵에서 2D 텍스처 배열 읽기 수행
 > - vec4_type textureLod (sampler3D_type s, vec3 uv, float lod) : 커스텀 밉맵에서 3D 텍스처 읽기 수행
 > - vec4 textureLod (samplerCube s, vec3 uv, float lod)		: 커스텀 밉맵에서 3D 텍스처 읽기 수행
 > - vec4_type textureProjLod (sampler2D_type s, vec3 uv, float lod) : 투영/LOD로 2D 텍스처 읽기 수행
 > - vec4_type textureProjLod (sampler2D_type s, vec4 uv, float lod) : 투영/LOD로 2D 텍스처 읽기 수행
 > - vec4_type textureProjLod (sampler3D_type s, vec4 uv, float lod) : 투영/LOD로 3D 텍스처 읽기 수행
 > - vec4_type texelFetch (sampler2D_type s, ivec2 uv, int lod)	: 정수 좌표를 사용하여 단일 텍셀 가져오기
 > - vec4_type texelFetch (sampler2DArray_type s, ivec3 uv, int lod) : 정수 좌표를 사용하여 단일 텍셀 가져오기
 > - vec4_type texelFetch (sampler3D_type s, ivec3 uv, int lod)	: 정수 좌표를 사용하여 단일 텍셀 가져오기
 > - vec_type dFdx (vec_type p) : 로컬 차분을 사용하는 x의 도함수
 > - vec_type dFdy (vec_type p) : 로컬 차분을 사용하는 y의 도함수
 > - vec_type fwidth (vec_type p) : x와 y에서 절대 미분의 합
