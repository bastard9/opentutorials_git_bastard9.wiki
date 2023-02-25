Using InputEvent
# 링크
 - https://docs.godotengine.org/en/stable/tutorials/inputs/inputevent.html

# 이것이 무엇인가?
 - input관리는 일반적으로 OS 나 플랫폼에 관계없이 복잡합니다. 이를 조금 쉽게 하기 위해 특수 내장 유형인 InputEvent 가 제공됩니다. 
   이 데이터타입은 여러 유형의 input event(입력이벤트)를 포함하도록 구성할 수 있습니다. 인풋이벤트는 엔진을 통해 이동하며 목적에 따라 여러 위치에서 수신될수 있습니다. 
 - 다음은 ESC 키를 누르면 게임을 종료하는 간단한 예입니다. 
   ~~~
   func _unhandled_input(event):
       if event is InputEventKey:
           if event.pressed and event.scancode == KEY_ESCAPE:
               get_tree().quit()
   ~~~
 - 그러나 제공된 InputMap 기능을 사용하는 것이 더 깨끗하고 유연하여, 인풋에 대한 액션을 정의하고 다른키를 할당할 수 있습니다. 
   이렇게 하면 동일한 액션에 대해 여러키를 정의할 수 있습니다.(예 : 키보드 ESC 및 게임패드의 Start버튼)
   그런다음 코드를 업데이트 하지 않고도 프로젝트의 설정에서 이 매핑을 더 쉽게 변경할 수 있으며, 게임이 런타임에 키 매핑을 변경할 수 있도록 그 상단에 키 매핑 피쳐를 빌드할 수도 있습니다. 
 - Project -> Project Settings -> Input Map 에서 InputMap을 설정할 다음 다음과 같이 해당 액션을 사용할 수 있습니다. 
   ~~~
   func _process(delta):
       if Input.is_action_pressed("ui_right"):
           # Move right.
   ~~~

# 어떻게 작동합니까?
 - 모든 인풋이벤트는 사용자/플레이어에서 시작됩니다.(InputEvent를 생성하고 제스쳐에 유용한 엔진으로 피드백할 수 있습니다.)
   각 플랫폼의 OS 오브젝트는 장치에서 이벤트를 읽은다음 이를 MainLoop에 공급합니다. 
   SceneTree는 기본 MainLoop 구현이므로 이벤트가 여기에 공급됩니다. Godot는 현재 SceneTree 오브젝트를 가져오는 함수인 get_tree() 를 제공합니다. 
 - 그러나 SceneTree는 이벤트로 무엇을 해야할 지 모르기 때문에 "root"뷰포트(ScneTree의 첫번째 노드)에서부터 시작하여 뷰포트들에 이벤트를 제공합니다. 
   뷰포트는 수신된 인풋으로 많은 작업을 순서대로 수행합니다. 
   ![](https://docs.godotengine.org/en/stable/_images/input_event_flow.png)

1. 우선 표준 Node._input() 함수를 오버라이드하는 (그리고 Node.set_process_input() 으로 입력처리가 비활성화되지 않은) 모든 노드에서 호출됩니다. 
   어떤 함수가 이벤트를 소비하면 SceneTree.set_input_as_handled() 를 호출할 수 있으며 이벤트는 더 이상 확산되지 ㅇ낳습니다. 
   이렇게 하면 GUI 에서 소비하기 이전에도 관심 있는 모든 이벤트를 필터링할 수 있습니다. 게임 플레이 인풋의 경우 GUI가 이벤트를 먼저 처리할 수 있기 때문에 Node._unhandled_input() 이 일반적으로 더 적합합니다. 
2. 둘째 GUI에 인풋을 공급하기 위해 control이 인풋을 수신할 수 있는지 확인합니다. 수신할 수 있다면 Control은 가상함수 Control._gui_input()을 호출하고 gui_input 시그널이 방출됩니다.(이 함수는 스크립트에서 상속하여 스크립트로 다시 구현할 수 있습니다.)
   Control이 이벤트를 소비하려는 경우 Control.accept_event() 를 호출하여 이벤트를 더 이상 확산시키지 않습니다. 
   Control.mouse_filter 프라퍼티를 사용하여 Control._gui_input() 콜백을 통해서 Control이 마우스이벤트를 알릴지 여부와, 이러한 이벤트가 추가로 전파되는지 여부를 제어합니다. 
3. 지금까지 아무도 이벤트를 사용하지 않은 경우 unhandled input 콜백함수가 오버라이드 되었다면 (그리고 Node.set_process_unhandled_input()으로 비활성화되지 않은 경우) 호출됩니다. 
   어떤 함수가 이벤트를 소비하면 SceneTree.set_input_as_handled() 를 호출할 수 있으며 이벤트는 더 이상 확산되지 않습니다. 
   unhandled input. 콜백은 풀스크린 게임플레이 이벤트에 이상적이므로 GUI가 활성화되면 수신되지 않습니다. 
4. 지금까지 아무도 이벤트를 원하지 않았고, Object Picking 이 켜져있는 상태에서 Camera가 뷰포트에 할당되면, 물리월드(클릭한위치부터 시작한 반직선)로부터 ray(반직선)이 캐스트 됩니다. 
   (루트 뷰포트의 경우,  Project Settings 에서도 이것을 활성화할 수 있습니다. )
   이 반직선이 오브젝트에 닿으면 관련된 물리오브젝트에서 CollisionObject._input_event() 함수를 호출합니다. (바디는 기본적으로 이 콜백을 받지만 areas는 받지 않습니다. 이것은 Area 프라퍼티를 통해서 구성할 수 있습니다.)
5. 마지막으로 이벤트가 처리되지 않은 경우 트리의 다음 Viewport로 전달되고, 그렇지 않으면 무시됩니다. 

 - Scene 내에 모든 수신노드에 이벤트를 보낼때 뷰포트는 반대깊이 우선순서로 이벤트를 보냅니다. SceneTree 맨 아래에 있는 노드에서 시작하여 루트 노드에서 끝납니다. 
   ![](https://docs.godotengine.org/en/stable/_images/input_event_scene_flow.png)
 - GUI 이벤트도 SceneTree 에서 윗방향으로 이동하지만, 이러한 이벤트들은 특정 컨트롤을 대상으로 하기 때문에, 대상 Control 노드의 직계 조상만 이벤트를 수신합니다. 
 - Godot 의 노드기반 디자인에 따르면 , 이를 통해 전문화된 하위노드가 특정 이벤트를 처리하고 소비할 수 있으며, 조상 즉 궁극적으로는 Scene root는 필요한 경우 보다 일반화된 동작을 제공할 수 있습니다. 

# 인풋이벤트 파헤쳐보기 Anatomy of an InputEvent
 - InputEvent는 기본내장유형일 뿐이며, 아무것도 나타내지 않으며, 이벤트ID(각 이벤트마다 증가함), 장치인덱스 등과 같은 일부 기본정보만 포함합니다. 
 - 아래 표에 설명된 몇 가지 특수유형의 InputEvent가 있습니다. 
 1. InputEvent (타입인덱스 None) ( 설명 : 빈 인풋이벤트)
 2. InputEventKey (타입인덱스 KEY) ( 설명 : scancode 와 Unicode 값과 수정자를 포함합니다.)
 3. InputEventMouseButton (타입인덱스 MOUSE_BUTTON) ( 설명 : button, 수정자 modifier 등과 같은 클릭정보를 포함합니다.)
 4. InputEventMouseMotion (타입인덱스 MOUSE_MOTION) ( 설명 : 상대/절대 position, speed 와 같은 모션정보를 포함합니다.)
 5. InputEventJoypadMotion(타입인덱스 JOYSTICK_MOTION) ( 설명 : 조이스틱/조이패드 아날로그 축 정보를 포함합니다.)
 6. InputEventJoypadButton(타입인덱스 JOYSTICK_BUTTON) ( 설명 : 조이스틱/조ㅓ이패드 버튼 정보를 포함합니다.)
 7. InputEventScreenTouch (타입인덱스 SCREEN_TOUCH) ( 설명 : 멀티터치 press/release 정보를 포함합니다(모바일기기에서만 가능))
 8. InputEventScreenDrag  (타입인덱스 SCREEN_DRAG) ( 설명 : 멀티터치 드래그 정보를 포함합니다.(모바일기기에서만 가능))
 9. InputEventAction (타입인덱스 SCREEN_ACTION) ( 설명 : 일반 action 을 포함합니다. 이러한 이벤트는 프로그래머가 피드백으로 생성하는 경우가 많습니다. 아래에서 자세히 설명)

# Actions
 - InputEvent는 미리 정의된 액션을 나타내거나 나타내지 않을 수 있습니다. 액션은 게임 로직을 프로그래밍화할 때 입력 장치를 추상화하기 때문에 유용합니다. 이를 통해 다음이 가능합니다. 
 > - 인풋이 다른 여러 장치에서 작동하는 동일한 코드(예 PC의 키보드, 콘솔의 조이패드)
 > - 인풋을 런타임에 재구성
 - Project Settings 메뉴에서 Action 탭에서 액션을 생성할 수 있습니다. 
 - 모든 이벤트에는 InputEvent.is_action(), InputEvent.is_pressed() 메서드와  InputEvent 가 있습니다.
 - 또는 게임 코드로부터 액션을 다시 제공하는 것이 바람직할 수 있습니다. (이것의 좋은 예는 제스쳐를 감지하는 것입니다.) 
   Input 싱글통에는 다음과 같은 메서드가 있습니다. Input.parse_input_event()  일반적으로 다음과 같이 사용합니다. 
   ~~~
   var ev = InputEventAction.new()
   # Set as move_left, pressed.
   ev.action = "move_left"
   ev.pressed = true
   # Feedback.
   Input.parse_input_event(ev)
   ~~~
# InputMap
 - 코드에서 인풋을 커스터마이즈하고 리매핑해야하는 경우가 많습니다. 전체 작업흐름이 action() 에 의존하는 경우, InputMap 싱글톤은 런타임에 다른 action을 재할당하거나 생성하는데 이상적입니다. 
   이 싱글톤은 저장되지 않으며(수동으로 수정해야 함), 해당 상태는 프로젝트 설정(project.godot)에서부터 실행됩니다. 따라서 이러한 유형의 동적시스템은 프로그래머가 가장 적합하다고 생각하는 방식으로 설정을 저장해야 합니다. 
