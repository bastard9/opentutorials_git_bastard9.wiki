# Ray-casting
## 링크 
 - https://docs.godotengine.org/en/stable/tutorials/physics/ray-casting.html
## 소개
 - 게임 개발에서 가장 일반적인 작업 중 하나는 ray(반직선) 또는 커스텀 형태 오브젝트를 캐스팅해서 그것이 무엇과 적중하는지 확인하는 것입니다. 
   이를 통해 복잡한 동작, AI 등이 발생할 수 있습니다.  이 튜토리얼에서는 2D 및 3D에서 이 작업을 수행하는 방법을 설명합니다. 
 - Godot는 모든 낮은 수준의 게임정보를 서버에 저장하는 반면 Scene은 단지 프런트엔드에 불과합니다. 이와 같이 ray casting(레이캐스팅)은 일반적으로 하위 수준 작업입니다.
   간단한 레이캐스트의 경우 RayCast 및 RayCast2D 와 같은 노드는 레이캐스트의 결과가 무엇인지 매프레임마다 반환함으로서 작동합니다. 
   링크 RayCast(https://docs.godotengine.org/en/stable/classes/class_raycast.html#class-raycast)
   링크 RayCast2D (https://docs.godotengine.org/en/stable/classes/class_raycast2d.html#class-raycast2d)
 - 그러나 많은 경우 레이캐스팅은 보다 상호작용적인 프로세스가 되어야 하므로 코드로 이를 수행하는 방법이 있어야 합니다. 

## Space
 - 물리 월드에서 Godot는 모든 낮은 수준의 컬리전 및 물리 정보를 space에 저장합니다. 
   현재 2d space(2D물리용)은 CanvasItem.get_world(2d().space 에 액세스하여 얻을 수 있습니다. 
   3D의 경우 Spatial.get_world().space 입니다. 
 - 결과 space RID는 각각 2D 및 3D에 대해 PhysicsServer 및 Physics2DServer 에서 사용할 수 있습니다. 
 
## Accessing space
 - godot 물리학은 기본적으로 게임로직과 동일한 스레드에서 실행되지만 보다 효율적으로 작동하기 위해 별도의 스레드에서 실행되도록 설정할 수 있습니다. 
   이로 인해 space 에 접근하는 것이 안전한 유일한 시간은 Node._physics_process() 콜백 동안입니다. 
   이 함수 외부에서 접근하면 space의 잠금으로 인해 에러가 발생할 수 있습니다. 
   
 - 물리 space에 쿼리를 수행하려면 Physics2DDirectSpaceState 및 PhysicDirectSpaceState를 사용해야 합니다. 
   링크 Physics2DDirectSpaceState (https://docs.godotengine.org/en/stable/classes/class_raycast2d.html#class-raycast2d)
   링크 PhysicDirectSpaceState ( https://docs.godotengine.org/en/stable/classes/class_physicsdirectspacestate.html#class-physicsdirectspacestate )
 - 2D 에서 다음 코드를 사용합니다. 
   ~~~
   func _physics_process(delta):
       var space_rid = get_world_2d().space
       var space_state = Physics2DServer.space_get_direct_state(space_rid)
   ~~~
   
   또는 더 직접적으로
   ~~~
   func _physics_process(delta):
       var space_state = get_world_2d().direct_space_state
   ~~~
   
   그리고 3D에서는
   ~~~
   func _physics_process(delta):
       var space_state = get_world().direct_space_state
   ~~~
   
## Raycast query
 - 2D  레이캐스트 쿼리를 수행하기 위해 Physics2DDirectSpaceState.intersect_ray() 메서드를 사용할 수 있습니다. 예를 들어
   ~~~
   func _physics_process(delta):
       var space_state = get_world_2d().direct_space_state
       # use global coordinates, not local to node
       var result = space_state.intersect_ray(Vector2(0, 0), Vector2(50, 100))
   ~~~
 - 결과는 dictionary입니다. ray가 아무것도 건드리지 않으면 dictionary는 비어있게 됩니다. 충돌한 경우 충돌정보가 포함됩니다. 
   ~~~
   if result:
       print("Hit at point: ", result.position)
   ~~~
 - 충돌발생시 result 딕셔너리에는 다음 데이터가 포함됩니다. 
   ~~~
   {
      position: Vector2 # 충돌의 월드공간 위치. point in world space for collision
      normal: Vector2 # 충돌의 월드공간 노말. normal in world space for collision
      collider: Object # 충돌된 오브젝트 또는 (없다면) null. Object collided or null (if unassociated)
      collider_id: ObjectID # 충돌된 오브젝트의 ID. Object it collided against
      rid: RID # 충돌된 RID. RID it collided against
      shape: int # 춫돌된 shpae의 인덱스. shape index of collider
      metadata: Variant() # 충돌된 오브젝트의 메타데이터. metadata of collider
   }
   ~~~
   3D공간에서의 데이터도 유사하나 좌표가 Vector3를 사용합니다. 

## Collision exceptions
 - 레이 캐스팅의 일반적인 사용사례는 캐릭터가 주변세계에 대한 데이터를 수집할 수 있도록 하는 것입니다. 이에 대한 한 가지 문제는 동일한 캐릭터에 collider(충돌체)가 있으므로, 
   레이는 다음이미지와 같이 부모의 collider만 감지한다는 것입니다. 
   ![](https://docs.godotengine.org/en/stable/_images/raycast_falsepositive.png)
 - 자기 교차를 피하기 위해 intersect_ray()함수는 옵션으로 예외 배열인 3번째 파라미터를 사용할 수 있습니다. 이것은 KinematicBody2D 또는 다른 컬리전 오브젝트 노드에서 사용하는 방법의 예입니다. 
   ~~~
   extends KinematicBody2D

   func _physics_process(delta):
       var space_state = get_world_2d().direct_space_state
       var result = space_state.intersect_ray(global_position, enemy_position, [self])
   ~~~
 - 예외 배열에는 오브젝트 또는 RID가 포함될 수 있습니다.
 
## Collision Mask
 - 부모바디를 제외하는데는 예외 메서드가 잘 작동하지만, 대규모 또는 동적예외 목록이 필요한 경우 매우 불편해집니다. 이 경우 collision layer/mask 시스템을 사용하는 것이 훨씬 더 효율적입니다. 
 - intersect_ray()의 옵션 4번째 파라미터는 collision mask입니다. 예를 들어 부모바디와 동일한 마스크를 사용하려면 collision_mask 멤버변수를 사용하세요
   ~~~
   extends KinematicBody2D

   func _physics_process(delta):
       var space_state = get_world().direct_space_state
       var result = space_state.intersect_ray(global_position, enemy_position,
                               [self], collision_mask)
   ~~~
 - collision maks를 설정하는 방법에 대한 자세한 내용은 예제코드를 참고하세요. (https://docs.godotengine.org/en/stable/tutorials/physics/physics_introduction.html#doc-physics-introduction-collision-layer-code-example)

## 3D ray casting from screen
 - 스크린으로부터 3D 물리공간으로 레이를 캐스팅 하는 것은 오브젝트 선택에 유용합니다. CollisionObject에는 클릭했을때를 알려주는 "input_event" 시그널이 있기 때문에 이 작업을 수행할 필요가 많지 않지만, 
   수동으로 수행하려는 경우 방법은 다음과 같습니다. 
 - screen에서 레이를 캐스팅하려면, 카메라 노드가 필요합니다. Camera는 perspective(원근) 과 orthogonal(직교)의 두가 proection(투영) 모드일 수 있습니다. 
   이 때문에 레이의 원점과 방향을 모두 얻어야 합니다. ortho 모드에서는 원점이 변경되고, perpective 모드에서는 normal이 변경되기 때문입니다. 
   ![](https://docs.godotengine.org/en/stable/_images/raycast_projection.png)
 - 카메라를 사용하여 얻으려면 다음 코드를 사용할 수 있습니다. 
   ~~~
   const ray_length = 1000

   func _input(event):
       if event is InputEventMouseButton and event.pressed and event.button_index == 1:
             var camera = $Camera
             var from = camera.project_ray_origin(event.position)
             var to = from + camera.project_ray_normal(event.position) * ray_length
   ~~~
 - _input() 함수도중에 space가 잠길 수 있으므로 실제로 이 쿼리는 _physics_process()에서 실행해야 합니다. 