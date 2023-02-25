Input exampels
# 링크
 - https://docs.godotengine.org/en/stable/tutorials/inputs/input_examples.html
# 소개
 - 이 튜토리얼에서는 godot의 InputEvent  시스템을 사용하여 인풋을 캡처하는 방법을 배웁니다.
   게임에서 사용할 수 있는 다양한 입력 유형(키보드, 게임패드, 마우스 등)과 이러한 입력을 게임에서 액션으로 전환하는 다양한 방법이 있습니다. 
   이 문서에서는 자신의 프로젝트에 대한 시작점으로 사용할 수 있는 가장 일반적인 시나리오 중 일부를 보여줍니다.
 - 참고 : godot의 인풋이벤트 시스템 작동방식에 대한 자세한 개요는 Using InputEvnet 튜토리얼을 참고하세요

# 이벤트 대 폴링
 - 예를 들어 "jump" 버튼을 누르는 것과 같이 게임이 특정 입력 이벤트에 응답하기를 원하는 경우가 있습니다. 
   다른 상황에서는 이동과 같이 키를 누르고 있는동안 무언가가 발생하기를 원할 수 있습니다. 
   첫번째 경우 인풋이벤트가 발생할 때마다 호출되는 _input() 함수를 사용할 수 있습니다. 
   두번째 경우 godot는 인풋상태를 쿼리하는데 사용할 수 있는 Input 싱글톤을 제공합니다. 
   ~~~
   func _input(event):
       if event.is_action_pressed("jump"):
           jump()


   func _physics_process(delta):
       if Input.is_action_pressed("move_right"):
           # Move as long as the key/button is pressed.
           position.x += speed * delta
   ~~~
 - 이렇게 하면 사용자가 수행하는 인풋처리 유형을 혼합하고 일치시킬 수 있습니다. 
 - 이 튜토리얼의 나머지 부분에서는 _input() 에서 개별 이벤트를 캡쳐하는 데 중점을 둘 것입니다. 
 
# Input events
 - 인풋이벤트는 InputEvent 에서 상속되는 오브젝트들입니다. 이벤트 타입에 따라, 오브젝트에는 해당 이벤트와 관련된 특정 프라퍼티가 포함됩니다. 
   이벤트가 실제로 어떻게 보이는지 확인하려면  Node를 추가하고 다음 스크립트를 첨부합니다. 
   ~~~
   extends Node

   func _input(event):
       print(event.as_text())
   ~~~
 - 키를 누르고, 마우스를 움직이고, 다른 인풋을 수행하면, 출력창에서 각 이벤트가 스크롤되는 것을 볼 수 있습니다. 출력의 예는 다음과 같습니다. 
   ~~~
   A
   InputEventMouseMotion : button_mask=0, position=(108, 108), relative=(26, 1), speed=(164.152496, 159.119843), pressure=(0), tilt=(0, 0)
   InputEventMouseButton : button_index=BUTTON_LEFT, pressed=true, position=(108, 107), button_mask=1, doubleclick=false
   InputEventMouseButton : button_index=BUTTON_LEFT, pressed=false, position=(108, 107), button_mask=0, doubleclick=false
   S
   F
   Alt
   InputEventMouseMotion : button_mask=0, position=(108, 107), relative=(0, -1), speed=(164.152496, 159.119843), pressure=(0), tilt=(0, 0)
   ~~~
 - 보시다시피 인풋타입에 따라 결과가 매우 다릅니다. Key 이벤트는 Key 심볼로 표시됩니다. 
   예를 들어 InputEventMouseButton 을 살펴보겠습니다. 다음 클래스에서 상속됩니다. 
   > - InputEvent : 모든 인풋이벤트의 기본클래스
   > - InputEventWithModifiers : Shift 또는 Alt와 같은 수정자를 눌렀는지 확인하는 기능을 추가합니다. 
   > - InputEventMouse : position 과 같은 마우스 이벤트 프로퍼티를 추가합니다.
   > - InputEventMouseButton : 누른 버튼의 인덱스, 더블클릭 여부 등을 포함합니다. 
 - 이벤트 타입의 사용가능한 프라퍼티 및 메서드를 확인할 수 있도록 이벤트로 작업하는 동안 클래스 레퍼런스를 열어두는 것이 좋습니다. 
 - 프라퍼티를 포함하지 않는 인풋타입의 프라퍼티에 액세스하려고 하면(예 InputEventKey 에서 position 호출) 에러가 발생할 수 있습니다.
   이를 방지하려면 이벤트 타입을 먼저 테스트해야 합니다. 
   ~~~
   func _input(event):
       if event is InputEventMouseButton:
           print("mouse button event at ", event.position)
   ~~~
# InputMap
 - InputMap은 다양한 입력을 처리하는 가장 유연한 방법입니다. keyPressed, mouseClick 과 같은 여러 인풋이벤트를 할당할 수 있는 이름을 가진 input action을 만들어 이를 사용합니다. 
   새로운 godot 프로젝트에는 이미 정의된 여러 기본 액션이 포함되어 있습니다. 이를 보고 직접 추가하려면 Project -> Project Settigns를 열고 InputMap 탭을 선택하세요
   ![](https://docs.godotengine.org/en/stable/_images/inputs_inputmap.png)

## Capturing actions
 - 액션을 정의한 후에는 찾고있는 액션의 이름을 전달하여 is_action_pressed() 및 is_action_released() 를 사용하여 스크립트에서 액션을 처리할 수 있습니다. 
   ~~~
   func _input(event):
       if event.is_action_pressed("my_action"):
           print("my_action occurred!")
   ~~~
# Keyboard events
 - 키보드 이벤트는 InputEventKey 에서 캡쳐됩니다. 인풋 액션을 사용하는것이 더 좋지만, 특별한 키 이벤트를 확인하려는 경우가 있을 수 있습니다. 이 예에서는 T 키를 확인하겠습니다. 
   ~~~
   func _input(event):
       if event is InputEventKey and event.pressed:
           if event.scancode == KEY_T:
               print("T was pressed")
   ~~~
 - 팁 : 스캔코드 상수 목록은 @GlobalScope_KeyList를 참조하십시오. https://docs.godotengine.org/en/stable/classes/class_%40globalscope.html#enum-globalscope-keylist
 - 경고 : 키보드 고스팅으로 인해 한 번에 너무 많은 키를 누르면 지정된 시간에 모든 키 입력이 등록되지 않을 수 있습니다. 
   키보드의 위치로 인해 특정키는 다른 키보다 고스팅이 발생하기 쉽습니다. 일부 키보드는 하드웨어 수준에서 안티고스팅 기능을 제공하지만 이 기능은 일반적으로 저가형 키보드 및 노트북 키보드에는 없습니다. 
   따라서 안티고스팅 없이 키보드에서 잘 작동하도록 설계된 기본 키보드 레이아웃을 사용하는 것이 좋습니다. 자세한 내용은 이 Gamedev 스택 교환 질문을 참조하십시오. (https://gamedev.stackexchange.com/questions/108996/how-to-avoid-ghosting-when-pressing-multiple-keys/109002#109002)
   
## Keyboard modifiers
 - 모디파이어 프라퍼티는 InputEventWithModifiers 에서 상속됩니다. 이렇게 하면 boolean 프라퍼티를 사용하여 모디파이어 조합을 체크할 수 있습니다.
   T 키를 누를때 한가지 일이 발생하고 Shift+T 키를 누를 때 다른 일이 일어나기를 원한다고 상상해 봅시다. 
   ~~~
   func _input(event):
       if event is InputEventKey and event.pressed:
           if event.scancode == KEY_T:
               if event.shift:
                   print("Shift+T was pressed")
               else:
                   print("T was pressed")
   ~~~

# Mouse events
 - 마우스 이벤트는 InputEventMouse 클래스에서 파생되며 InputEventMouseButton 및 InputEventMouseMotion 의 두 가지 타입으로 구분됩니다. 
   이는 모든 마우스 이벤트에 위치 프라퍼티가 포함됨을 의미합니다. 

## Mouse buttons
 - 마우스 버튼 캡쳐는 키 이벤트 처리와 매우 유사합니다. 
   @GlobalScope_ButtonList 에는 가능한 각 버튼에 대한 BUTTON_* 상수 목록이 포함되어 있으며, 이벤트의 button_index 프라퍼티를 통해 보고됩니ㅏㄷ. 
   스크롤휠도 하나의 버튼으로 간주됩니다. 정확히 말하면 2개의 버튼이며, BUTTON_WHEEL_UP 과 BUTTON_WHEL_DOWN 은 모두 별도의 이벤트입니다. 
   ~~~
   func _input(event):
       if event is InputEventMouseButton:
           if event.button_index == BUTTON_LEFT and event.pressed:
               print("Left button was clicked at ", event.position)
           if event.button_index == BUTTON_WHEEL_UP and event.pressed:
               print("Wheel up")
   ~~~

## Mouse motion
 - InputEventMouseMotion 이벤트는 마우스가 움직일 때마다 발생합니다. relative 프라퍼티로 이동 거리를 찾을 수 있습니다. 
 - 다음은 마우스 이벤트를 사용하여 Sprite 노드를 드래그 앤 드롭하는 예입니다. 
   ~~~
   extends Node


   var dragging = false
   var click_radius = 32 # Size of the sprite.


   func _input(event):
       if event is InputEventMouseButton and event.button_index == BUTTON_LEFT:
           if (event.position - $Sprite.position).length() < click_radius:
               # Start dragging if the click is on the sprite.
               if not dragging and event.pressed:
                   dragging = true
           # Stop dragging if the button is released.
           if dragging and not event.pressed:
               dragging = false

       if event is InputEventMouseMotion and dragging:
           # While dragging, move the sprite with the mouse.
           $Sprite.position = event.position
   ~~~
 
# Touch events
 - 터치스크린 장치를 사용하는 경우 터치 이벤트를 생성할 수 있습니다. 
    InputEventScreenTouch는 마우스 클릭 이벤트와 동일하며, InputEventScreenDrag는 마우스 모션과 거의 동일하게 작동합니다. 
 - 팁 : 터치스크린이 아닌 디바이스에서 터치 이벤트를 테스트하려면 Proejct Setting을 열고 "Input Devices/Pointing" 섹션으로 이동하십시오
   "Emulate Touch From Mouse" 를 활성화하면 프로젝트가 마우스 클릭과 동작을 터치 이벤트로 해석합니다. 