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