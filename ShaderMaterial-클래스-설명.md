ShaderMaterial 클래스 설명
# 링크
 - https://docs.godotengine.org/en/3.5/classes/class_shadermaterial.html#class-shadermaterial
# 상속
 - Resource < Reference < Object
# 설명
 - 커스텀 셰이더 프로그램을 사용하는 머티리얼.
 - 커스텀 셰이더 프로그램을 사용하여 항목을 화면에 렌더링하거나 파티클을 처리하는 머티리얼입니다.
   동일한 셰이더에 대해 여러 머티리얼을 생성할 수 있지만 셰이더에 정의된 유니폼에 대해 서로 다른 값을 구성할 수 있습니다.
 - 참고 : 렌더러 제한으로 인해 emissive(자체발광) ShaderMaterials는 GIProbe에서 사용할 때 빛을 방출할 수 없습니다. emissive(자체발광) SpatialMaterials만 GIProbe에서 빛을 방사할 수 있습니다.

# Tutorial 
 - Shaders  : https://docs.godotengine.org/en/3.5/tutorials/shaders/index.html

# 프라퍼티
 - Shader shader : 이 재질을 렌더링하는 데 사용되는 셰이더 프로그램입니다.

# 메서드
 - Variant get_shader_param ( String param ) const : 셰이더에서 이 유니폼 재질에 설정된 현재 값을 반환합니다.
 - bool property_can_revert ( String name ) : 이름으로 식별된 속성을 기본값으로 되돌릴 수 있으면 true를 반환합니다.
 - Variant property_get_revert ( String name ) : 주어진 이름으로 재질 속성의 기본값을 반환합니다.
 - void set_shader_param ( String param, Variant value ) : 셰이더에서 유니폼의 이 재질에 대해 설정된 값을 변경합니다.
   참고: param은 코드의 유니폼 이름과 정확히 일치해야 합니다.
