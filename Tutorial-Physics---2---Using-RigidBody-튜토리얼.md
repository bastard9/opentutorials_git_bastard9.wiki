# Using RigidBody
## 링크 
 - https://docs.godotengine.org/en/stable/tutorials/physics/rigid_body.html
## 리지드바디란 무엇인가?
 - Rigidbody(강체)는 물리적 오브젝트의 동작을 시뮬레이션하기 위해 물리엔진에 의해 직접 제어되는 바디입니다. 
 - 바디의 모양을 정의하려면 하나 이상의 Shape 오브젝트가 할당되어 있어야 합니ㅏ다. 이러한 모양의 위치를 설정하면 바디의 질량중심에 영향을 미칩니다. 
## 리지드바디를 제어하는 방법
 - 리지드 바디의 동작은 질량 및 무게와 같은 프라퍼티를 설정하여 변경할 수 있습니다. 리지드바디에 physics material를 추가하여 friction(마찰)과 bounce(탄성)를 조정하고 흡수성(absorbeant) 및 또는 거칠기(rough)를 설정해야 합니다. 
   이러한 프라퍼티는 Inspector 또는 코드를 통해 설정할 수 있습니다. 프라퍼티 및 해당 효과의 전체 목록은 RigidBody(https://docs.godotengine.org/en/stable/classes/class_rigidbody.html#class-rigidbody)와 PhysicsMaterial(https://docs.godotengine.org/en/stable/classes/class_physicsmaterial.html#class-physicsmaterial) 문서를 참고하세요
 - 원하는 애플리케이션에 따라 리지드바디의 움직임을 제어하는 여러가지 방법이 있습니다. 
 - 예를 들어 초기위치를 설정하기 위해 리지드바디를 한번만 배치해야 하는 경우, set_global_transform() 또는 look_at()과 같이 Spatial 노드에서 제공하는 메서드를 사용할 수 있습니다. \
   그러나 이러한 메서드는 매 프레임마다 호출할 수 없으며, 그렇지 않으면 물리엔진이 바디의 상태를 올바르게 시뮬레이션 할 수 없습니다. 예를 들어 다른 오브젝트를 향하도록 회전하려는 리지드바디를 고려하십시오. 
   이러한 종류의 동작을 구현할때 흔히 저지르는 실수는 매 프레임마다 look_at()를 사용하여 물리 시뮬레이션을 중단시키는 것입니다. 아래에서 이를 올바르게 구현하는 방법을 보여 드리겠습니다. 
 - set_global_transform() 또는 look_at() 메서드를 사용할 수 없다는 사실이 리지드바디를 완전히 제어할 수 없다는 의미는 아닙니다. 
   대신 _integrate_forces()콜백을 사용하여 제어할 수 있습니다. 이 메서드에서는 원하는 움직임을 달성하기 위해 force를 추가하거나, impulse를 적용하거나, velocity를 설정할 수 있습니다. 
## "look at" 메서드
 - 위에서 설명한것처럼 매 프레임마다 Spatial 노드의 look_at() 메서드를 사용하여 대상을 따라가도록 할수 없습니다. 다음은 리지드바디와 안정적으로 작동하는 커스텀 look_at() 메서드입니다. 
 ~~~
 extends RigidBody

 func look_follow(state, current_transform, target_position):
     var up_dir = Vector3(0, 1, 0)
     var cur_dir = current_transform.basis.xform(Vector3(0, 0, 1))
     var target_dir = (target_position - current_transform.origin).normalized()
     var rotation_angle = acos(cur_dir.x) - acos(target_dir.x)

     state.set_angular_velocity(up_dir * (rotation_angle / state.get_step()))

 func _integrate_forces(state):
     var target_position = $my_target_spatial_node.get_global_transform().origin
     look_follow(state, get_global_transform(), target_position)
 ~~~
 - 이 메서드는 리지드바디의 set_angular_velocity() 메서드를 사용하여 바디를 회전시킵니다. 먼저 현재 각도와 원하는 각도 사이의 차이를 계산한 다음, 
    한 프레임시간에 해당 양만큼 회전하는데 필요한 속도를 추가합니다.
 - 참고 : 이 스크립트는 리지드바디가 character mode인 상태에서는 작동하지 않습니다. 그 이유는 바디의 회전이 잠겨있기 때문입니다. 
         이 경우 표준 Spatital 메서드를 사용하는 대신 부작된 매시 노드를 회전해야 합니다. 