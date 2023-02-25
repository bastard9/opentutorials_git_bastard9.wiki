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