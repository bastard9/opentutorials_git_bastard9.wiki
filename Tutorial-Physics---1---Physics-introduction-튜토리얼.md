# Physics introduction
## 링크 
 - https://docs.godotengine.org/en/stable/tutorials/physics/physics_introduction.html
## 설명
 - 게임 개발에서는 게임의 두 오브젝트가 교차하거나 접촉하는 시점을 알아야 하는 경우가 많습니다. 이를 collision detection 이라고 합니다. 
   컬리전이 감지되면 일반적으로 어떤일이 일어나기를 원합니다. 이를 collision response 라고 합니다. 
 - Godot는 2D 및 3D에서 collision detection 과 response를 모두 제공하는 여러 컬리전 오브젝트를 제공합니다. 프로젝트에 사용할 것을 결정하는 것은 혼란스러울 수 있습니다. 
   각각의 작동 방식과 장단점이 무엇인지 이해하면 문제를 피하고 개발을 단순화할 수 있습니다. 
 - 이 가이드에서는 다음을 배우게 됩니다. 
   1 Godot의 4가지 collision object 유형
   2 각 collision object의 작동방식
   3 한 가지 유형을 선택하는 시기와 이유
 - 참고 : 이 문서의 예제에서는 2D 오브젝트를 사용합니다. 모든 2D 피직스(물리) 오브젝트와 collision shape(충돌모양)은 3D에서 직접적으로 동일하며, 대부분의 경우 거의 동일한 방식으로 작동합니다.
 
## Collision objects
 - Godot는 CollisionObject2D를 확장하여 4종류의 피직스 바디를 제공합니다. 
 - Area2D외에 다른 3개의 바디는 PhysicsBody2D로부터 확장됩니다.

**Area2D**

Area2D 노드는 dection과 influence(감지 및 영향)을 제공합니다. 오브젝트가 겹치는 시기를 감지하고 바디가 들어오거나 나갈 때 signal을 보낼 수 있습니다. 
Area2D는 정의된 영역에서 gravity(중력)이나 damping(감쇠)와 같은 물리적 속성을 오버라이드 하는데 사용할 수도 있습니다.

**StaticBody2D**

스태틱바디는 물리엔진에 의해 움직이지 않는 바디입니다. collision detection(충돌감지)에 참여하지만, 충돌에 response(응답)하여 움직이지는 않습니다. 
환경의 일부이거나 동적 동작이 필요하지 않은 오브젝트에 가장 자주 사용됩니다. 

**RigidBody2D**

시뮬레이션된 2D 피직스를 구현하는 노드입니다. RigidBody2D를 직접 제어하지 않고 대신 forces(중력, 임펄스 등)을가하고 물리엔진이 결과 움직임을 계산합니다. 
아래에 나오는 Using RigidBody 문서를 읽으세요

**KinematicBody2D**
collision dection(충돌감지)를 제공하지만 물리학은 제공하지 않는 바디입니다. 모든 이동 및 collision response(충돌응답)은 코드로 구현되어야 합니다. 

### Physics material
 - 스태틱바디 및 리지드바디는 physics material(물리재질)을 사용하도록 구성할 수 있습니다. 이를 통해 오브젝트의 마찰과 탄성을 조정할 수 있으며, 흡수성 또는 거칠기의 여부를 설정할 수 있습니다. 
 
### Collision shapes
 - 물리바디는 Shape2D 오브젝트를 자식으로 포함할 수 있습니다. 이러한 shpae(모양)은 오브젝트의 컬리전(충돌) 범위를 정의하고 다른 오브젝트와의 접촉을 감지하느데 사용됩니다. 
 - 참고 : 컬리전을 감지하려면 하나이상의 Shape2D가 오브젝트에 할당되어야 합니다. 
 - shape(모양)를 할당하는 가장 일반적인 방법은 CollisionShape2D 또는 CollisionPolygon2D를 오브젝트의 자식으로 추가하는 것입니다. 이러한 노드를 사용하면 에디터 작업공간에서 직접 shape를 그릴 수 있습니다. 
 - **중요** 
   에디터에서 collision shape(충돌 모양)의 scale을 조정하지 않도록 주의하십시오. inspector의 "scale"속성은 (1,1)로 유지되어야 합니다. 
   충돌 모양의 크기를 변경할 때 항상 Node2D 스케일 핸들이 아닌 size 핸들을 사용해야 합니다. 
   Shape의 스케일링을 하면 예기치 않은 충돌행동이 발생할 수 있습니다. 
   ![](https://docs.godotengine.org/en/stable/_images/player_coll_shape.png)   

 
### Physics process callback
 - 물리엔진은 성능을 향상시키기 위해 여러 스레드를 생성할 수 있으므로 최대 전체 프레임을 사용하여 물리를 처리할 수 있습니다. 이로 인해 position 또는 linear velocity와 같은 바디의 상태변수 값이 현재 프레임에 대해 정확하지 않을 수 있습니다. 
 - 이러한 부정확성을 방지하기 위해 바디의 프로퍼티에 액세스해야하는 모든 코드는 Node._physics_process() 콜백에서 실행되어야 합니다. 이 콜백은 각 물리단계전에 일정한 프레임속도(기본적으로 초당 60회)로 호출됩니다. 
   이 메서드는 마지막 단계 이후 경과된 시간(초)과 동일한 부동소수점 숫자인 delta 파라미터를 전달합니다. 
   기본 60Hz 물리 업데이트 속도를 사용하는 경우 일반적으로 0.01666...과 같습니다(항상 그런것은 아님. 아래 참조)
 - 참고 : 물리계산과 관련된 경우 항상 delta 파라미터를 사용하여 물리 업데이트 속도를 변경하는것을 추천합니다. 그래서 플레이어의 장치가 따라갈 수 없는 경우 게임이 올바르게 작동하도록 하는 것이 좋습니다. 
 
### Collision layers and masks
 - 가장 강력하지만, 자주 오해되는 컬리전(충돌) 기능중 하나는 collision layer system 입니다. 이 시스템을 사용하면 다양한 오브젝트 간의 복잡한 상호작용을 구축할 수 있습니다. 
 - 핵심개념은 layer와 mask입니다. 각 CollisionObject2D에는 상호 작용할 수 있는 20개의 서로 다른 물리레이어가 있습니다. 
 - 각 속성을 차례로 살펴보겠습니다. 
**collision_layer**

이것은 오브젝트가 나타나는 레이어를 설명합니다. 기본적으로 모든 바디는 레이어 1에 있습니다. 

**collision_mask**

이것은 바디가 충돌에 대해 스캔할 레이어를 설명합니다. 오브젝트가 마스크 레이어중 하나에 없으면 바디는 해당 레이어를 무시합니다. 기본적으로 모든 바디는 레이어1을 스캔합니다. 

 - 이러한 프로퍼티는 코드를 통해 구성하거나 Inspector에서 편집하여 구성할 수 있습니다. 
 - 각 레이어을 사용하는 대상을 추적하는 것은 어려울 수 있으므로 사용중인 레이어에 이름을 지정하는 것이 유용할 수 있습ㅂ니다. Proejct -> Project Settings -> General -> Layer Names 에서 이름을 지정할 수 있습니다. 
 
   ![](https://docs.godotengine.org/en/stable/_images/physics_layer_names.png)   
 
### GUI example
 - 게임에는 Walls, Player, Enemy 및 Coin의 네 가지 노드 유형이 있습니다. Player와 Enemy 모두 Walls와 충돌해야 합니다. Player 노드는 Enemy와 Coin 모두와 충돌을 감지해야 하지만, Enemy와 Coin은 서로를 무시해야 합니다. 
 - 레이어 1~4를 "walls", "player", "enemies", "coins"로 이름을 지정하고 "Layer" 프라퍼티를 사용하여 해당 레이어에 각 노드 유형을 배치합니다. 
   그런 다음 상호 작용해야 하는 레이어를 선택하여 각 노드의 "Mask" 프라퍼티를 설정합니다. 예를 들어 Player 설정은 다음과 같습니다.
   ![](https://docs.godotengine.org/en/stable/_images/player_collision_layers.png)   
   ![](https://docs.godotengine.org/en/stable/_images/player_collision_mask.png)   

### Code example
 - 함수 호출에서 레이어는 비트마스크로 지정됩니다. 기능이 기본적으로 모든 레이어을 활성화하는경우 레이어 마스크는 0x7fffffff 로 지정됩니다.  
   코드는 기본설정에 따라 레이어 마스크에 대해 2진수, 16진수 또는 10진수 표기법을 사용할 수 있습니다. 
 - 레이어 1,3,4가 활성화된 위의 예에 해당하는 코드는 다음과 같습니다. 
   ~~~
   # 예제 : 1,3,4 레이어를 활성화하도록 마스크값을 설정. Example: Setting mask value for enabling layers 1, 3 and 4

   # 바이너리 - 1,3,4 레이어에 대응하느 비트를 설정하고 나머지는 0으로 설정. Binary - set the bit corresponding to the layers you want to enable (1, 3, and 4) to 1, set all other bits to 0.
   # 참고 : 레이어 20은 첫비트이고, 1은 마지막이다. 그래서4,3,1에 대응하는 마스크는 0b00000000000000001101 이다. Note: Layer 20 is the first bit, layer 1 is the last. The mask for layers 4,3 and 1 is therefore 0b00000000000000001101
   # 축약해서 0b1101 이다.  (This can be shortened to 0b1101)

   # 16진수도 동일하다(1101 이진수를 16진수로 변환했다. )Hexadecimal equivalent (1101 binary converted to hexadecimal)
   0x000d
   # 이것을 축약하면 0xd이다. (This value can be shortened to 0xd)

   # 10진수 - 2에다가 (활성화하는 layer-1)의 승수의 결과를 더한다.  Decimal - Add the results of 2 to the power of (layer to be enabled - 1).
   # (2^(1-1)) + (2^(3-1)) + (2^(4-1)) = 1 + 4 + 8 = 13
   pow(2, 1) + pow(2, 3) + pow(2, 4)
   ~~~
## Area2D
 - Area(영역) 노드는 dection(감지) 및 influence(영향)을 제공합니다. 오브젝트가 겹치는 시기를 감지하고, 바디가 들어오거나 나갈때 signal을 보낼 수 있습ㅂ니다. 
   영역은 정의된 영역에서 gravity(중력)이나 damping(감쇠)와 같은 물리적 프로퍼티를 오버라이드 하는데 사용할 수도 있습ㅂ니다.
 - Area2D에는 세 가지 주요 용도가 있습니다. 
   1. 지정된 지역에서 물리 파라미터(예 중력)들을 재정의 합니다. 
   2. 다른 바디가 들어오거나 나갈때 또는 현재 영역에 어떤 바디가 있는지 감지합니다. 
   3. 바른 영역이 오버랩(겹침)되는지 확인합니다. 
 - 기본적으로 Area는 마우스 및 터치스크린 input(입력) 도 수신합ㅂ니다. 

## StaticBody2D
 - 스태틱바디는 물리엔진에 의해 움직이지 않는 몸체입니다. collision detection(충돌감지)에 참여하지만 충돌에 대응하여 움직이지는 않습니다. 
   그러나 constant_linear_velocity 및 constant_angular_velociy 프라퍼티를 사용하여 마치 움직이는 것처럼 충돌하는 바디에 움직임 또는 회전을 전달할 수 있습니다. 
 - StaticBody2D 노드는 환경의 일부이거나 동적 동적이 필요하지 않은 오브젝트에 가장 자주 사용됩ㅂ니다. 
 - StaticBody2D의 사용 예
   1. 플랫폼(움직이는 플랫폼 포함)
   2. 컨베이어 벨트
   3. 벽 및 기타 장애물
   
## RigidBody2D
 - 시뮬레이션된 2D물리를 구현하는 노드입니다. RigidBody2D는 직접 제어하지 않습니다. 대신 그것에 힘을 가하면 물리 엔진이 다른 물체와의 바운싱(팅김), 회전 등과 같은 collision respose(충돌반응)을 포함하여 이동결과를 계산합니다. 
 - Inspector에서 설정할 수 있는 "Mass", "Friction", "Bounce"와 같은 프라퍼티를 통해 리지드바디의 동작을 수정할 수 있습ㅂ니다. 
 - 바디의 동작은 Project Settings -> Physics에서 설정한 월드 프라퍼티의 영향을 받거나, 또는 Area2D에 들어갔다면 월드 피직스 프로퍼티를 재정의한 영향을 받을 수 있습니다. 
 - 리지드바디가 휴식상태에 있고 한동한 움직이지 않으면 잠이 듭니다. 잠자는 바디는 스태틱바디처럼 작동하며 그 힘은 피직스엔진에 의해 계산되지 않습니다.  충돌이나 코드를 통해 힘이 가해지면 바디가 깨어압니다. 

### Rigid body modes
리지드바디는 다음 네 가지 모드 중 하나로 설정할 수 있습니다.
 - **Rigid** : 바디는 물리 오브젝트처럼 행동하니다. 다른 바디와 충돌하고 적용된 힘에 반응하니다. 이것이 기본 모드입니다.
 - **Static** : 바디는 StaticBody2D처럼 동작하며 움직이지 않습니다.
 - **Character** : Rigid 모드와 비슷하지만 본체가 회전할 수 없습니다.
 - **Kinematic** : 바디는 KinematicBody2D 처럼 동작하며 코드로 이동해야 하니다. 

### Using RigidBody2D
 - 리지드바디 사용의 이점  중 하나는 코드를 작성하지 않고도 무료로 많은 동작을 수행할 수 있다는 것 입니다. 
   예를 들어 떨어지는 블록을 가진 앵그리ㅓ트 스타일의 게임을 만드는 경우 RigidBody2D를 만들고 프라퍼티를 조정하기만 하면 됩니다.
   쌓이고, 떨어지고, 튕기는 것은 물리 엔진에 의해 자동으로 계산될 것입니다.
 - 그러나 바디를 어느정도 제어하고 싶다면 주의해야합니다. position, linear_velocity 또는 기타 물리적 프라퍼티를 변경하면 예기치 않은 동작이 발생할 수 있습니다. 
   물리관련 프라퍼티를 변경해야 하는 경우 _physics_process() 대신 _integrate_forces()콜백을 사용해야 합니다. 
   이 콜백에서는 프라퍼티를 안전하게 변경하고 물리엔진과 동기화할 수 있는 바디의 Physics2DDirectBodyState에 접근할 수 있습니다. 
   예를 들어 Asteroids 스타일 우주선에 대한 코드는 다음과 같습니다. 
   ~~~
   extends RigidBody2D

   var thrust = Vector2(0, 250)
   var torque = 20000

   func _integrate_forces(state):
       if Input.is_action_pressed("ui_up"):
           applied_force = thrust.rotated(rotation)
       else:
           applied_force = Vector2()
       var rotation_dir = 0
       if Input.is_action_pressed("ui_right"):
           rotation_dir += 1
       if Input.is_action_pressed("ui_left"):
           rotation_dir -= 1
       applied_torque = rotation_dir * torque
   ~~~
 - linear_velociy 또는 angular_velocity 프라퍼티를 직접 설정하는 것이 아니라 바디에 힘(thrust and torque 추력 및 토크)를 적용하고 물리 엔진이 결과 움직임을 계산하도록 합니다.
 - 참고 : 리지드바디가 잠자기 상태가 되면 _integrate_forces() 함수가 호출되지 않습니다. 이 동작을 재정의하려면 충돌을 생성하거나, 바디에 force(힘)을 가하거나 can_sleep 프라퍼티를 비활성화하여 바디를 깨어있게 해야 합니다. 이는 성능에 부정적인 영향을 미칠 수 있습니다.

### Contact reporting
 - 기본적으로 리지드바디는 접촉을 추적하지 않습니다. 장면에 많은 바디가 있는 경우 엄청난 양의 메모리가 필요할 수 있기 때문입니다. 
   접촉보고(contact reporting)를 활성화하려면 contacts_reported 프라퍼티를 0이 아닌 값으로 설정하십시오. 접촉은 Physics2DDirectBodyState.get_contact_count() 및 관련 함수를 통해 얻을 수 있습니다. 
 - signal을 통한 접촉 모니터링은 contact_monitor 프라퍼티를 통해 활성화할 수 있습니다. 사용가능한 singal 목록은 RigidBody2D를 참고하세요. 
 
## KinematicBody2D
 - KinematicBody2D 바디는 다른 바디와의 충돌을 감지하지만, 마찰과 같은 물리적 속성의 영향을 받지 않습니다. 대신 사용자가 코드를 통해 제어해야합니다. 물리엔진은 키네마틱 바디를 움직이지 않습니다. 
 - 키네마틱 바디를 움직일 때 그 위치를 직접 설정하면 안됩니다. 대신 move_and_collide() 또는 move_and_slide() 메서드를 사용합니다. 
   이러한 방법은 주어진 벡터를 따라 바디를 움직이며 다른 바디와 충돌이 감지되면 즉시 멈춥니다. 바디가 충돌한 후 모든 충돌 응답을 수동으로 코딩해야 합니다. 

### Kinematic collision respose
 - 충돌 후 바디가 튕기거나 벽을 따라 미끄러지거나 충돌한 오브젝트의 프라퍼티를 변경하기를 원할 수 있습니다. 충돌반응을 처리하는 방법은 MKinematicBody2D를 이동하는데에 사용한 방법에 따라 다릅니다. 

** move_and_collide**

move_and_collide()를 사용할 때 이 함수는 충돌 및 충돌체에 대한 정보가 포함된 KinematicCollision2D 오브젝트를 반환합니다. 이 정보를 사용하여 응답을 결정할 수 있습니다. 
예를 들어 충돌이 발생한  공간의 지점을 찾으려면 다음을 수행하십시오. 
~~~
extends KinematicBody2D

var velocity = Vector2(250, 250)

func _physics_process(delta):
    var collision_info = move_and_collide(velocity * delta)
    if collision_info:
        var collision_point = collision_info.position
~~~

또는 충돌하는 물체에서 튕겨 나오려면
~~~
extends KinematicBody2D

var velocity = Vector2(250, 250)

func _physics_process(delta):
    var collision_info = move_and_collide(velocity * delta)
    if collision_info:
        velocity = velocity.bounce(collision_info.normal)
~~~

**move_and_slide**

슬라이딩은 일반적인 충돌 반응입니다. 탑다운 게임에서 벽을 따라 이동하거나, 플랫포머에서 경사면을 오르내리는 플레이어를 상상해 보십시오. 
move_and_slide()는 많은 코드를 작성하지 않고도 슬라이딩 이동을 구현하는 편리한 방법ㅂ을 제공합니다.
- 경고 : move_and_slide()는 계산에 시간단계를 자동으로 포함하므로 속돕ㅂ벱ㄱ터에 delta를 곱하면 안 됩니다.
- 예를 들어 다음코드를 사용하여 지면(경사 포함)을 따라 걸을 수 있고, 지면에 서 있을 때 점프할 수 있는 캐릭터를 만듭니다.
   ~~~
   extends KinematicBody2D

   var run_speed = 350
   var jump_speed = -1000
   var gravity = 2500

   var velocity = Vector2()

   func get_input():
       velocity.x = 0
       var right = Input.is_action_pressed('ui_right')
       var left = Input.is_action_pressed('ui_left')
       var jump = Input.is_action_just_pressed('ui_select')

       if is_on_floor() and jump:
           velocity.y = jump_speed
       if right:
           velocity.x += run_speed
       if left:
           velocity.x -= run_speed

   func _physics_process(delta):
       velocity.y += gravity * delta
       get_input()
       velocity = move_and_slide(velocity, Vector2(0, -1))
   ~~~
자세한 코드가 포함된 데모 프로젝트를 포함하여 move_and_slide() 사용에 대한 자세한 내용은 Kinematic Charcter(2D)(https://docs.godotengine.org/en/stable/tutorials/physics/kinematic_character_2d.html#doc-kinematic-character-2d)를 참조하십시오.

# Using RigidBody
## 링크 
 - https://docs.godotengine.org/en/stable/tutorials/physics/rigid_body.html
## 리지드바디란 무엇인가?
 - Rigidbody(강체)는 물리적 오브젝트의 동작을 시뮬레이션하기 위해 물리엔진에 의해 직접 제어되는 바디입니다. 
 - 바디의 모양을 정의하려면 하나 이상의 Shape 오브젝트가 할당되어 있어야 합니ㅏ다. 이러한 모양의 위치를 설정하면 바디의 질량중심에 영향을 미칩니다. 
## 리지드바디를 제어하는 방법
 - 리지드 바디의 동작은 질량 및 무게와 같은 프라퍼티를 설정하여 변경할 수 있습니다. 리지드바디에 physics material를 추가하여 friction(마찰)과 bounce(탄성)를 조정하고 흡수성(absorbeant) 및 또는 거칠기(rough)를 설정해야 합니다. 
   이러한 프라퍼티는 Inspector 또는 코드를 통해 설정할 수 있습니다. 프라퍼티 및 해당 효과의 전체 목록은 RigidBoyd(https://docs.godotengine.org/en/stable/classes/class_rigidbody.html#class-rigidbody)와 PhysicsMaterial(https://docs.godotengine.org/en/stable/classes/class_physicsmaterial.html#class-physicsmaterial) 문서를 참고하세요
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

# Using Area2D
## 링크 
 - https://docs.godotengine.org/en/stable/tutorials/physics/using_area_2d.html
## 소개
 - Godot는 collision detection(충돌감지) 및 collision response(충돌응답)을 모두 제공하기 위해 다양한 컬리전 오브젝트를 제공합니다. 프로젝트에서 사용할 것을 결정하는 것은 혼란스러울 수 있습니다. 
   각각의 작동 방식과 장단점이 무엇인지 이해하면 문제를 피하고 개발을 단순화할 수 있습니다. 이 튜토리얼에서는 Area2D 노드를 살펴보고 사용방법에 대한 몇 가지 예를 보여줍니다. 
 - 참고 : 이 문서는 당신이 Godot의 다양한 물리바디에 익숙하다고 가정합니다. Physics introduction을 먼저 읽어보세요
 
## 영역(area)란 무엇인가?
 - Area2D는 2D 공간의 영역을 정의합니다. 이 공간에서 다른 CollisionObject2D 노드가 겹치고 들어오고 나가는 것을 감지할 수 있습니다. 
    영역은 또한 로컬 물리 프라퍼티를 오버라이드(재정의) 할 수 있습니다. 아래에서 이러한 각 기능을 살펴보겠습니다. 

## Area properties
 - 영역에는 동작을 커스터마이즈 하는데 사용할 수 있는 많은 프라퍼티가 있습니다. 
![](https://docs.godotengine.org/en/stable/_images/area2d_properties.png)   
 - 처음 8개의 프라퍼티는 영역의 물리 재정의 동작을 구성하는데 사용됩니다. 아래 섹션에서 사용방법을 살펴보겠습니다. 
 - Monitoring 과 Monitorable(모니터링 및 모니터링 가능)은 영역을 활성화 및 비활성화 하는데 사용됩니다. 
 - collision 섹션은 영역의 collision layer와 mask를 구성하는 곳입니다.
 - Audio Bus 섹션에서는 예를 들어 플레이어가 이동할 때 오디오효과를 적용하기 위해 영역의 오디오를 재정의 할 수 있습니다.
 - Area2D는 CollisionObject2D를 확장하므로 input_pickable과 같이 해당 클래스에서 상속된 프라퍼티도 제공합니다. 

## Overlap detection
 - 아마도 Area2D 노드의 가장 일반적인 용도는 contact(접촉) 및 overlap(겹침) 감지일 것입니다. 두 개체가 접촉했을을 알아야 하지만, 물리적 충돌이 필요하지 않은 경우 영역을 사용하여 접촉 사실을 알릴 수 있습니다. 
 - 예를 들어 플레이어가 주울 동전을 만든다고 가정해 보겠습니다. 동전은 속이 꽉찬(solid) 오브젝트가 아닙니다. 플레이어는 그 위에 서거나 밀 수 없습니다. 우리는 단지 플레이어가 접촉했을때 동전이 사라지기를 원할 뿐입니다. 
   코인에 대한 노드 설정은 다음과 같습니다. 
   ![](https://docs.godotengine.org/en/stable/_images/area2d_coin_nodes.png)   
 - 겹침을 감지하기 위해 Area2D에 적절한 signal을 연결합니다. 사용할 signal은 플레이어의 노드 유형에 따라 다릅니다. 
   만약 플레이어가 다른 Area2D라면 area_entered()를 사용합니다. 
   그러나 플레이어가 KinematicBody2D(따라서 CollisionObject2D 유형)라고 가정한다면 body_entered signal을 연결합니다. 
   ~~~
   extends Area2D

   func _on_Coin_body_entered(body):
       queue_free()
   ~~~
   
   - 이제 플레이어 동전을 모을 수 있습니다. 
   - 다른 사용예
   1. 영역이 총알이나 다른 발사체들이 명중하여 손상을 입히기엔 좋으나, 튕기는 것과 같은 다른 물리학은 필요하지 않은 경우
   2. 적 주변의 넓은 원형영역을 사용하여 감지 반경을 정의합니다. 플레이어가 감지반경 밖에 있을 때는 적이 볼수 없는 것을 설정하는 경우
   3. 보안카메라 - 여러대의 카메라가 있는 대규모 레벨에서 각 카메라에 영역을 연결하고 플레이어가 들어올 때 활성화합니다. 
   
 - first 2D game 예제에서 게엠에서 Area2D를 사용하는 예를 참조하세요

## Area influence
 - 영역노드의 두 번째 주요한 용도는 물리를 변경하는 것입니다. 기본적으로 영역은 이 작업을 수행하지 않지만, Space Override 프라퍼티를 사용하여 이를 활성화할 수 있습니다. 
   영역이 겹치는 경우 Priortiy 순서에 따라 처리됩니다(priority가 높은 영역이 먼저 처리됨). 재정의에는 4가지 옵션이 있습니다.
   1. Combine - 영역은 지금까지 계산된 값에 해당값을 더합니다.
   2. Replace - 해당 영역이 물리적 프라퍼티를 대체하고, 우선순위가 낮은 영역은 무시됩니다. 
   3. Combine-Replace - 이 영역은 우선순위가 낮은 영역은 무시하고, 지금까지 계산된 값에 gravity/damping(중력, 감쇠)를 추가합니다. 
   4. Replace-Combine - 이 영역은 지금까지 계산된 모든 gravity/damping을 대체하지만 나머지 영역은 게속 계산합니다. 
 
 - 이러한 프라퍼티를 사용하여, 여러 영역이 겹치는 매우 복잡한 동작을 생성할 수 있습니다
 - override(재정의) 할 수 있는 물리적 프라퍼티는 다음과 같습니다. 
   1. Gravity : 영역 내부의 중력강도입니다.
   2. Gravity Vec : 중력의 방향. 이 벡터는 정규화할 필요가 없습니다.
   3. Linear Damp : 물체의 움직임이 얼마나 빨리 멈추는가 - 초당 선형속도 손실
   4. Angular Damp : 물체가 회전을 멈추는 속도 - 초당 각속도 손실
### Point garvity 
 - Gravity Point 프라퍼티를 사용하면 "attractor"를 만들 수 있습니다. 해당 영역의 중력은 Gravity Vec 프라퍼티에 의해 지정된 점을 향해 계산됩니다. 
   값은 Area2D에 상대적이므로 예를 들어 (0,0)을 사용하면 오브젝트를 영역 중앙으로 끌어당깁니다. 
### 예제
 - 아래에 첨부된 예제 프로젝트에는 물리 오버라이드를 보여주는 세 가지 영역이 있습니다.
 ![](https://docs.godotengine.org/en/stable/_images/area2d_override.gif)   
 
 이 프로젝트는 여기에서 다운로드할 수 있습니다. using_area_2d.zip (https://docs.godotengine.org/en/stable/_downloads/e127de157181dc9d0805f16f36a924d9/using_area_2d.zip)


# Using KinematicBody2D
## 키네마틱 바디(운동학 몸체)란 무엇인가?
 - KinematicBody2D 는 코드를 통해 제어되는 바디를 구현하기 위한 것입니다. 키네마틱 바디는 움직일 때 다른 바디와의 충돌을 감지하지만, 중력이나 마찰과 같은 엔지 물리 속성의 영향을 받지 않습니다. 
   이는 동작을 생성하기 위해 일부 코드를 작성해야 함을 의미하지만 이동 및 반응 방식을 보다 정확하게 제어할 수 있음을 의미합니다. 
 - 팁 : KinematicBody2D는 중력 및 기타 힘(force)의 영향을 받을 수 있지만 코드에서 움직임을 계산해야 합니다. 물리 엔진은 KinematicBody2D를 움직이지 않습니다. 

## Movement and Collision(움직임과 충돌)
 - KinematicBody2D 를 움직일 때 position 프라퍼티를 직접 설정하면 안 됩니다. 대신 move_and_collide() 또는 move_and_slidE() 메서드를 사용합니다. 
   이러한 방법은 주어진 벡터를 따라 몸체를 이동하고 다른 몸체와 충돌이 감지되면 즉시 멈춥니다. KinematicBody2D가 충돌한 후에는 모든 collision respoonse를 수동으로 코딩해야 합니다. 
 - 경고 : _physics_process() 콜백에서 키네마틱 바디 움직임을 수행해야 합니다. 
 - 두 가지 이동메서드는 서로 다른 용도로 사용되며, 이 튜토리얼의 뒷부분에서 작동방식에 대한 예를 볼 수 있습니다.
### move_and_collide
 - 이 메서드는 바디의 상대적인 움직임을 나타내는 Vector2D 라는 하나의 파라미터를 사용합니다. 일반적으로 이것은 속도벡터에 프레임시간단계(delta)를 곱한 것입니다. 
   엔진이 이 벡터를 따라 어데이서나 충돌을 감지하면 바디는 즉시 움직임을 멈춥니다. 이 경우 메서드는 KinematicCollision2D 오브젝트를 반환합니다. 
 - KinematicCollision2D 는 충돌 및 충돌 오브젝트에 대한 데이터를 포함하는 오브젝트입니다. 이 데이터를 사용하여 collision response(충돌반응)을 계산할 수 있습니다. 

### move_and_slide
 - move_and_slide() 메서드는 한 바디가 다른 바디를 따라 미끄러지길 원하는 일반적인 경우의 충돌응답을 단순화하기 위한 것입니다. 예를 들어 플랫포머나 탑다운 게임에서 특히 유용합니다. 
 - 팁 : move_and_slide()는 delta를 사용하여 프레임 기반 움직임을 자동으로 계산합니다. move_and_slide에 전달하기 전에 속도벡터에 delta를 곱하지 마십시오. 
 - 속도벡터 외에도 move_and_slide()는 슬라이드 동작을 사용자 정의할 수 있도록 하는 여러 다른 파라미터를 가집니다. 
   1. up_direction(기본값 vector2(0,0) :
       이 파라미터를 사용하면 엔진이 바닥으로 간주해야 하는 표면을 정의할 수 있습니다. 이를 설정하면 is_on_floor(), is_on_wall(), is_on_ceiling() 메서드를 사용하여 바디가 접촉하는 표면유형을 감지할 수 있습니다. 
	   기본값은 모든 표면이 벽으로 간주됨을 의미합니다.
   2. stop_on_slope(기본값 false) :
      이 파라미터는 몸이 가만시 허 있을 때 경사면 아래로 미끄러지는 것을 방지합니다. 
   3. max_slides(기본값 4) :
      이 파라미터는 바디가 움직이지 않는 최대 충돌횟수입니다. 너무 낮게 설정하면 움직임이 완전히 차단될 수 있습니다.
   4. floor_max_angle(기본값 0.785398라디안, 45도와 동일) : 
      이 파라미터는 표면이 더 이상 바닥으로 간주되지 않는 최대각도입니다.
   5. infinite_inertia(기본값 true)
      이 파라미터가 true이면 바디는 노드의 질량을 무시하고 RigidBody2D 노드를 밀순 있지만, 노드와의 충돌을 감지하진 않습니다. false이면 리지드바디와 충돌하여 멈춥니다. 

### move_and_slide_with_snap 
 - 이 메서드는 snap 파라미터를 추가하여 move_and_slide() 에 몇가지 기능을 추가합니다. 이 벡터가 지면과 접촉하는 동안, 바디는 표면에 부탁된 상태로 유지됩니다. 
   이는 예를 들어 점프할 때 스냅을 비활성화해야 함을 의미합니다. 예를 들어 snap을 Vector2.ZERO 로 설정하거나 대신 move_and_slidE(0를 사용하여 이 작업을 수행할 수 있습니다.

## Detecting collisions
 - move_and_collide()를 사용할 때 이 함수는 KinematicCollision2D를 직접 반환하며 이를 코드에서 사용할 수 있습니다.
 - move_and_slide()를 사용할 때 슬라이드 응답이 계산되므로 여러번의 충돌이 발생할 수 있습니다. 이러한 충돌을 처리하려면 get_slide_count() 및 get_slide_collision()을 사용합니다.
   ~~~
   # Using move_and_collide.
   var collision = move_and_collide(velocity * delta)
   if collision:
       print("I collided with ", collision.collider.name)

   # Using move_and_slide.
   velocity = move_and_slide(velocity)
   for i in get_slide_count():
       var collision = get_slide_collision(i)
       print("I collided with ", collision.collider.name)
   ~~~
 - 참고 : get_slide_count()는 바디가 충돌하여 방향을 바꾼 횟수만 계산합니다.   
 - 리턴되는 충돌데이터에 대한 자세한 내용은 KinematicCollision2D를 참고하십시오. (https://docs.godotengine.org/en/stable/classes/class_kinematiccollision2d.html#class-kinematiccollision2d)

## 어떤 이동메서드를 사용할 것인가? Which movement method to use?
 - 새로운 godot 사용자의 일반적인 질문은 어떤 이동 메서드를 사용할지 어떻게 결정합니까? 입니다. 대부분은 더 간단하기 때문에 move_and_slide()를 사용하지만 반드시 그런것은 아닙니다. 
   그것을 생각하는 한 가지 방법은 move_and_slide()가 특별한 경우이고, move_and_collide()가 더 일반적이라는 것입니다. 
   예를 들어 다음 두 코드 스니펫은 동일한 충돌 응답을 생성합니다. 
   
   ![](https://docs.godotengine.org/en/stable/_images/k2d_compare.gif)
   ~~~
   # using move_and_collide
   var collision = move_and_collide(velocity * delta)
   if collision:
       velocity = velocity.slide(collision.normal)

   # using move_and_slide
   velocity = move_and_slide(velocity)
   ~~~
 - move_and_slide()로 수행하는 모든 작업은 move_and_collide()로도 수행할 수 있지만 코드가 조금 더 필요할 수 있습니다.  그러나 아래 예제에서 볼 수 있듯이 move_and_slide()가 원하는 응답을 제공하지 않는 경우가 있습니다. 
 - 위의 예에서 우리는 move_and_slide()가 반환하는 속도를 다시 velocity 변수에 할당합니다. 캐릭터가 환경과 충돌할 때 함수가 내부적으로 속도를 다시 계산하여 감속을 반영하기 때문입니다. 
 - 예를 들어 캐릭터가 바닥에 떨어질때, 중력의 영향으로 수직 속도가 누적되는 것을 원하진 않습니다. 대신 수직 속도를 0으로 리셋하려고 합니다. 
 - move_and_slide()는 부드러운 동작을 생성하기 위해 기본적으로 5번까지 캐릭터를 움직이고 충돌하기 때문에, 루프에서 키네마틱바디의 속도를 여러번 재계산할 수 있습니다. 
   프로세스가 끝나면,이 함수는 캐릭터의 새로운 속도를 리턴하고, 우리는 그 값을 velocity 변수에 저장하고 다음프레임에서 그것을 사용합니다.

## 예제
 - 이러한 예제를 실제로 보려면 샘플 르로젝트 using_kinematic2d.zip을 다운로드 하십시오. (https://docs.godotengine.org/en/stable/_downloads/827a2c53e46c16f8b4c3abd1a0df4380/using_kinematic2d.zip)

### Movement and walls
 - 샘플 프로젝트를 다운로드 했다면 "BasicMovement.tscn"에 예제가 있습니다. 
 - 이 예제에서는 KinematicBody2D에 2개의 자식 (Sprite 및 CollisionShpae2D)을 추가합니다.
   Sprite의 텍스쳐로 "icon.png"를 사용합니다. (FileSystem 독에서 Sprite의 Texture 프라퍼티로 드래그)
   CollisionShpae2D 의 Shpae 프라퍼티에서 "New RectangleShape2D" 를 선택하고 스프라이트 이미지에 맞도록 사각형 크기를 조정합ㅂ니다. 
 - 참고 : 2D이동 스키마 구현의 예는 2D movement overview 를 참고하십시오. (https://docs.godotengine.org/en/stable/tutorials/2d/2d_movement.html#doc-2d-movement)
 - KinematicBody2D 에 스크립트를 추가하고 다음 코드를 추가합니다. 
   ~~~
   extends KinematicBody2D

   var speed = 250
   var velocity = Vector2()

   func get_input():
       # Detect up/down/left/right keystate and only move when pressed.
       velocity = Vector2()
       if Input.is_action_pressed('ui_right'):
           velocity.x += 1
       if Input.is_action_pressed('ui_left'):
           velocity.x -= 1
       if Input.is_action_pressed('ui_down'):
           velocity.y += 1
       if Input.is_action_pressed('ui_up'):
           velocity.y -= 1
       velocity = velocity.normalized() * speed

   func _physics_process(delta):
       get_input()
       move_and_collide(velocity * delta)
   ~~~
 - 이 Scene을 실행하면 move_and_collide() 가 예상대로 작동하여 속도벡터를 따라 몸을 움직이는것을 볼 수 있습니다. 
   이제 장애물을 추가하면 어떻게 되는지 살펴보겠습니다. 직사각형 collision shpae을 가진 StaticBody2D를 추가합니다. 
   보이게 하기 위해 위해 sprtie, Polygon2D를 사용하거나, "Debug" 메뉴에서 "Visible Collision Shapes"를 켤 수 있습니다. 
 - Scene을 다시 실행하고 장애물 속으로 이동해 보십시오. KinematicBody2D가 장애물을 통과할 수 없을을 알 수 있습니다. 
   그러나 비스듬히 장애물 속으로 이동하면 장애물이 접착제(풀)처럼 작용한다는 것을 알게 될 것입니다. 바디가 끼인것처럼 느껴집니다. 
 - 이것은 collision shpae가 없기 때문에 발생합니다. move_and_collide()는 충돌이 발생하면 신체의 움직임을 멈추니다.  우리는 충돌에서 원하는 응답을 코딩해야 합니다. 
 - move_and_slide(velocity)로 변경하고 다시 실행헤 보세요. 참고로 delta를 곱하는 부분은 제거해야 합니다. 
 - move_and_slide() 는 충돌 오브젝트를 따라 바디를 슬라이딩하는 기본 충돌응답(collision response)을 제공합니다. 이는 많은 게임 유형에 유용하며 원하는 동작을 얻는 데 필요한 모든 것일 수 있습니다. 

### Bouncing/reflecting
 - 미끄러지는(slide) 충돌반응을 원하지 않는다며ㅑ? 이 예제 (샘플 프로젝트의 "BounceandCollide.tscn) 에서는 총알을 쏘는 캐릭터가 있고 총알이 벽에서 튕겨 나오기를 원합니다. 
 - 이 예에서는 세 개의 Scene을 사용합니다. main Scene 에서는 Player와 Walls를 포함합니다. Bullet과 Wall은 별도의 Scene 이므로 인스턴스화할 수 있습니다. 
 - Player는 앞뒤로 w키와 s키로 제어됩니다. 조준은 마우스 포인터를 사용합니다. 다음은 move_and_slide()를 사용하는 Plyaer 코드입니다. 
   ~~~
   extends KinematicBody2D

   var Bullet = preload("res://Bullet.tscn")
   var speed = 200
   var velocity = Vector2()

   func get_input():
       # Add these actions in Project Settings -> Input Map.
       velocity = Vector2()
       if Input.is_action_pressed('backward'):
           velocity = Vector2(-speed/3, 0).rotated(rotation)
       if Input.is_action_pressed('forward'):
           velocity = Vector2(speed, 0).rotated(rotation)
       if Input.is_action_just_pressed('mouse_click'):
           shoot()

   func shoot():
       # "Muzzle" is a Position2D placed at the barrel of the gun.
       var b = Bullet.instance()
       b.start($Muzzle.global_position, rotation)
       get_parent().add_child(b)

   func _physics_process(delta):
       get_input()
       var dir = get_global_mouse_position() - global_position
       # Don't move if too close to the mouse pointer.
       if dir.length() > 5:
           rotation = dir.angle()
           velocity = move_and_slide(velocity)
   ~~~
 - 다음은 Bullet 코드입니다. 
   ~~~
   extends KinematicBody2D

   var speed = 750
   var velocity = Vector2()

   func start(pos, dir):
       rotation = dir
       position = pos
       velocity = Vector2(speed, 0).rotated(rotation)

   func _physics_process(delta):
       var collision = move_and_collide(velocity * delta)
       if collision:
           velocity = velocity.bounce(collision.normal)
           if collision.collider.has_method("hit"):
               collision.collider.hit()

   func _on_VisibilityNotifier2D_screen_exited():
       queue_free()
   ~~~
 - 작업은 _physics_process() 에서 발생합니다. move_and_collide()를 사용한 후 충돌이 발생하면 KinematicCollision2D 오브젝트가 반환됩니다. 그렇지 않으면 반환값은 nil입니다. 
 - 반환된 충돌이 있는 경위 충돌의 법선(normal)을 사용하여 Vector2.bounce() 메서드로 총알의 속도를 반영합니다. 
 - 충돌된 객체(collideR) 에 hit 메서드가 있으면 이를 호출하기도 합니다. 예제 프로젝트에서는 이를 보여주기 위해 벽에 깜박이는 색상 효과를 추가했습니다. 
   ![](https://docs.godotengine.org/en/stable/_images/k2d_bullet_bounce.gif)
   
### Platformer movement
 - 인기 있는 예를 하나 더 살펴보겠습니다. 바로 2D 플랫포머입니다. move_and_slide()는 기증적인  캐릭터 컨트롤러를 빠르게 시작하고 실행하는데 이상적입니다. 
   샘플 프로젝트를 다운로드했다면 "Platformer.tscn" 에서 찾을 수 있습니다. 
 - 이 예제에서는 StaticBody2D 오브젝트로 구성된 레벨이 있다고 가정합니다. 모든 모양과 크기가 될수 있습니다. 샘플 프로젝트에서는 Polygon2D를 사용하여 플랫폼 모양을 만듭니다. 
 - Player 바디에 대한 코드는 다음과 같습니다.
   ~~~
   extends KinematicBody2D

   export (int) var run_speed = 100
   export (int) var jump_speed = -400
   export (int) var gravity = 1200

   var velocity = Vector2()
   var jumping = false

   func get_input():
       velocity.x = 0
       var right = Input.is_action_pressed('ui_right')
       var left = Input.is_action_pressed('ui_left')
       var jump = Input.is_action_just_pressed('ui_select')

       if jump and is_on_floor():
           jumping = true
           velocity.y = jump_speed
       if right:
           velocity.x += run_speed
       if left:
           velocity.x -= run_speed

   func _physics_process(delta):
       get_input()
       velocity.y += gravity * delta
       if jumping and is_on_floor():
           jumping = false
       velocity = move_and_slide(velocity, Vector2(0, -1))
   ~~~
   ![](https://docs.godotengine.org/en/stable/_images/k2d_platform.gif)

 - move_and_slide()를 사용할 때 함수는 슬라이드 충돌이 발생한 후 남은 움직임을 나타내는 벡터를 리턴합니다. 이 값을 다시 캐릭터의 속도로 설정하면 경사를 부드럽게 오르내일수 있습니다.
   velocity = 을 제거해 보고 이렇게 하지 않으면 어떻게 되는지 확인하십시오. 
 - 또한 바닥 노말로  Vector2(0,-1)을 추가했습니다. 이 벡터는 똑바로 위쪽을 가리킵니다. 결과적으로 캐릭터가 이 노말을 가진 오브젝트와 충돌하면 바닥으로 간주합니다. 
 - 바닥 노말을 사용하면 is_on_floor()를 사용하여 점프 작업을 할 수 있습니다. 이 함수는 충돌한 바디의 주어진 바닥벡터의 45도 이내에 있는 move_and_slide() 충돌 후에만 true를 반환합니다.  floor_max_angle을 설정하여 최대 각도를 제어할 수 있습니다. 
 - 이 각도를 사용하면 예를 들어 is_on_wall()을 사용하여 벽 점프와 같은 다른 기능을 구현할 수도 있습니다. 