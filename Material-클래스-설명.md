Material 클래스 설명
# 링크
 - https://docs.godotengine.org/en/3.5/classes/class_material.html#class-material
# 상속
 - Resource < Reference < Object
# 자식들
 - CanvasItemMaterial, ParticleMaterial, ShaderMaterial, SpatialMaterial

# 설명
 - Geometry(기하도형)를 색칠하고 음영(shading)처리 하기 위한 추상 기본 Resource 입니다. 
   모든 Material은 여기에서 상속되며, 거의 모든 VisualInstance 상속 노드는 Material을 전달합니다. 
   몇 가지 플래그와 파라미터는 모든 머티리얼 타입간에 공유되며, 여기에서 구성됩니다. 

# 튜토리얼
 - 3D Material Testers Demo : https://godotengine.org/asset-library/asset/123
 - Third Person Shooter Demo : https://godotengine.org/asset-library/asset/678

# 프라퍼티
 - Material next_pass : 다음 패스에 사용할 Material을 설정합니다. 이렇게 하면 다른 머티리얼을 사용하여 오브젝트가 다시 렌더링됩니다.
   참고: 이것은 SpatialMaterials 및 "Spatial" 유형의 ShaderMaterials에만 적용됩니다.
 - int render_priority : 3D 장면에서 투명한 개체의 렌더링 우선 순위를 설정합니다. 우선순위가 높은 개체는 우선순위가 낮은 개체보다 먼저 정렬됩니다(기본값 0)
   참고 : 참고: 이는 투명 개체 정렬에만 적용됩니다. 불투명 개체를 기준으로 투명 개체가 정렬되는 방식에는 영향을 미치지 않습니다. 불투명 개체는 정렬되지 않고 투명 개체는 뒤에서 앞으로 정렬되기 때문입니다(우선 순위 적용).

# 상수
 - RENDER_PRIORITY_MAX = 127 : render_priority 매개변수의 최대값
 - RENDER_PRIORITY_MIN = -128 : render_priority 매개변수의 최소값