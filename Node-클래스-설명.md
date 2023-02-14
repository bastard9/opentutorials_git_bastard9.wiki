클래스 설명
[Node]
# 링크
 - https://docs.godotengine.org/en/stable/classes/class_node.html#class-node
# 상속
 - Object
# 설명
 - 모든 Scene 객체의 기본 클래스입니다. 
 - 노드는 Godot의 빌딩 블록입니다. 노드는 다른 노드의 자식으로 할당하여 트리 배열을 만들수 있습니다. 주어진 노드는 모든 형제(주어진 노드의 직접적인 자식)가 고유한 이름을 가져야 한다는 요구사항만 지킨다면 자식으로 원하는 수의 노드를 포함할 수 있습니다. 
 - 노드의 트리를 Scene 이라고 합니다. Scene을 디스크에 저장한 다음, 다른 Scene에 인스턴스화 할 수 있습니다. 이는 Godot 프로젝트의 아키텍쳐 및 데이터 모델에서 매우 높은 유연성을 허용합니다.
 - Scene Tree : SceneTree 클래스 에는 노드들의 활성화 트리가 포함됩니다. 노드가 Scene tree에 추가되면 NOTIFICATION_ENTER_TREE 알림을 받고 해당노드의 _enter_Tree 콜백이 트리거됩니다. 
   자식노드는 항상 부모노드의 뒤에 추가됩니다. 즉 부모노드의 _enter_tree 콜백은 자식 노드보다 먼저 트리거됩니다. 
   모든 노드가 SceneTree에 추가되면, NOTIFICATION_READY  알림을 받고 각각의 _ready() 콜백이 트리거됩니다. 
   노드 그룹의 경우 _ready() 콜백이 자식노드에서 시작하여 부모노드로 이동하면서 역순으로 호출됩니다. 
   즉 SceneTree에 노드를 추가할때, 콜백에 다음순서가 적용됩니다: 부모의 _enter_tree(), 자식의 _enter_tree(), 자식의 _ready(), 부모의 _ready(전체 SceneTree 에 대해 재귀)
 - Processing : 노드는 "process" 상태를 오버라이드 할 수 있으므로 각 프레임에서 process(무언가를 수행)를 요청하는 콜백할 수신할수 있습니다
   Normal processing(콜백 _process(), set_process()로 토글됨))은 가능한 한 빨리 발생하고 프레임 속도에 따라 달라지므로 처리시간 delta(초단위)가 파라미터로 전달됩니다. 
   Physics processing(콜백 _physics_process(), Set_physics_process()로 토글됨)은 초당 고정횟수(기본적으로 60회)가 발생하며 물리 엔진과 관련된 코드에 유용합니다. 
 - 노드는 input 이벤트도 처리할 수 있습니다. 프로그램이 수신하는 각 input에 대해 _input() 함수가 호출됩니다.  많은 경우에 이것은 과잉일 수 있으며(단순 프로젝트에 사용되지 않는 한 unhandled_input() 함수가 선호될 수 있습니다. 
   unhandled_input()은 input 이벤트가 다른누군가(일반적으로 GUI Control 노드)에 의해 처리되지 않았을때 호출되며, 노드가 의도한 이벤트만 수신하도록 합니다. 
 - Scene 계층구조를 추적하기 위해(특히 Scene을 다른 Scene에 인스턴스화할때) onwer 프로퍼티가 있는 노드에 대해 소유자를 설정할 수 있습니다. 이것은 누가 무엇을 인스턴스화 했는지 추적합니다. 이것은 에디터와 툴을 작성할때 주로 유용합니다. 
 - 마지막으로 Object.free() 또는 queue_free()로 노드를 해제하면 모든 자식도 해제됩니다. 
 - Groups : 노드는 쉽게 관리할 수 있도록 원하는 만큼 많은 그룹에 추가할 수 있습니다. 예를 들어 게임에 따라 "enemy" 또는 "Collectables"와 같은 그룹을 만들 수 있습니다. 
   add_to_Group(), is_in_group(), remove_from_group() 함수를 참고하세요.
   그런 다음 이러한 그룹의 모든 노드를 검색하고 반복하며 SceneTree 클래스 상의 메서드를 통해 그룹의 메서드를 호출할 수 있습니다. 
 - Networking with nodes : 서버에 연결한후(또는 서버를 만든후, NetworkedMultiplayerENet 참고, https://docs.godotengine.org/en/stable/classes/class_networkedmultiplayerenet.html#class-networkedmultiplayerenet)
   내장된 RPC(원격 프로시져 호출) 시스템을 사용하여 네트워크를 통해 통신할 수 있습니다. 메서드 이름과 함께 rpc 함수를 호출하면 로컬 및 연결된 모든 피어(피어:연결을 허용하는 서버 및 클라이언트)에서 호출됩니다. 
   RPC 호출을 수신하는 노드를 식별하기 위해 Godot는 NodePath를 사용합니다(노드 이름이 모든 피어에서 동일한지 확인) 또한 높은 수준의 네트워킹 자습서 및 해당 데모를 살펴보십시오
   
# 프로퍼티
 - MultiplayerAPI custom_multiplayer : 기본 MultiplayeAPI에 대한 재정의입니다. 기본 SceneTree를 사용하려면 null로 설정하십시오.( set_custom_multiplayer(value), get_custom_multiplayer() )  
 - String filename : Scene이 파일에서 인스턴스화되면 최상위 노드에는 filename으로 로드된 절대 파일경로가 포함됩니다.(예 res://levels/1.tscn). 아니라면 filename이 빈 문자열로 설정됩니다.
 - MultiplayerAPI multiplayer : 이 노드와 연결된 MultiplayerAPI 인스턴스입니다. custom_multiplayer 또는 기본 SceneTree(트리내부의 경우) 입니다. 
 - String name : 노드의 이름입니다. 이 이름은 형제(동일한 부모의 다른 자식노드)간에 고유합니다. 기존 이름으로 설정하면 노드 이름이 자동으로 변경됩니다. (set_name(value), get_name() )
   참고 : 자동 생성된 이름에는 add_child()를 사용할 때 고유한 이름을 위해 예약된 @문자가 포함될 수 있습니다. 이름을 수동으로 설정하면 @가 제거됩니다. 
 - Node owenr : 노드의 소유자. 노드는 다른 노드를 소유자로 가질 수 있습니다.(트리에서 오름차순으로 유효한 부모, 조부모인 경우). 노드를 저장할때(PackedScene 사용) 노드가 소유한 모든 모든 노드들이 함께 저장됩니다. 이를 통해 인스턴싱 및 서브인스턴싱을 통해 복잡한 SceneTree를 생성할 수 있습니다. (set_owner(value), get_owner())
   참고 : 자식을 PackedScene에 유지하려면 add_child()를 호출하는 것 외에도 owner를 설정해야 합니다. 이는 일반적으로 Tool 스크립트 및 에디터 플러그인과 관련이 있습니다. 
   owner를 설정하지 않고 add_child() 를 호출하면 새로 추가된 Node는 2D/3D 뷰에서는 보이지만 Scenetree에서는 보이지 않습니다.
 - PauseMode pause_mode : 일시정지모드. SceneTree 가 일시중지된 경우 노드가 작동하는 방식입니다. (기본값 0, set_pause_mode(value), get_pause_mode() )
 - PhysicsInterpolationMode physics_interpolation_mode : 노드당 물리 보간을 활성화 또는 비활성화할수 있으므로 전역으로 물리 보간을 켜고 끄는 것보다 더 세밀한 제어를 제공합니다. (기본값 0, set_physics_interpolation_mode(value), get_physics_interpolation_mode() )
   참고 : 이는 커스텀 보간이 때때로 우수한 결과를 제공할 수 있는 카메라에 특히 유용할 수 있습니다. 
 - int process_priority : 활성화된 프로세싱 콜백(예 : NOTIFICATIOIN_PROCESS, NOTIFICATION_PHYSICS_PROCESS 및 그들의 해당 내부항목)의 실행 순서에서 노드의 우선순위입니다. 이 값이 낮은 노드는 프로세싱 콜백을 먼저 실행합니다.  (기본값 0, set_process_priority(value), get_process_priority() )
 - bool unique_name_in_owner : owner에서 이 노드의 이름을 고유한 이름으로 설정합니다. 이렇게 하면 해당 Scene 내의 모든 노드에서 전체 경로대신 %Name으로 노드에 액세스 할 수 있습니다. 
   동일한 owner를 가진 다른 노드가 이미 해당이름을 고유한 것으로 선언한 경우, 다른 노드의 이름은 더 이상 고유한 이름으로 설정되지 않습니다. (기본값 false, set_unique_name_in_owner(value), is_unique_name_in_owner() )
   
# 메서드
 - void _enter_tree ( ) virtual : 노드가 SceneTree에 들어갈 때 호출됩니다. (예 : 인스턴스 생성시, Scene 변경시, 스크립트에서 add_child 호출후). 노드에 자식이 있는 경우 해당 _enter_tree 콜백이 먼저 호출된 다음 자식의 콜백이 호출됩니다. 
   Object._notification의 NOTIFICATION_ENTER_TREE 알림에 해당합니다. 
 - void _exit_tree () virtual : 노드가 SceneTree를 떠나려고 할 때 호출됩니다.(예 : 해제시, Scene 변경시, 스크립트에서 remove_child 호출후), 노드에 자식이 있는 경우 모든 자식들이 트리를 떠난후 _exit_tree 콜백이 마지막으로 호출됩니다. 
   Object._notification의 NOTIFICATION_EXIT_TREE 알림에 해당합니다. 노드가 이미 활성 트리를 떠났을때 알림을 받으려면  tree_exited()에 연결하십시오.
 - String _get_configuration_warning() virtual : 이 메서드에서 반환된 문자열은 이를 override하는 스크립트가 tool 스크립트인 경우 SceneDock에 경고로 표시됩니다.
   빈 문자열을 반환하면 경고가 발생하지 않습니다. 
   이 노드에 대한 경고를 업데이트해야 하는 경우 update_configuration_warning을 호출하십시오. 
 - void _input( InputEvent event ) virtual : Input 이벤트가 있을 때 호출됩니다. Input 이벤트는 노드가 소비할 때까지 노드 트리를 통해서 전파됩니다. 
   input processing이 활성화된 경우에만 호출되는데, 활성화는 이 메서드가 오버라이드 되면 자동으로 수행되며, set_process_input() 으로 토글할 수 있습니다.
   input 이벤트를 소비하고 다른 노드로 전파되는 것을 중지하려면, SceneTree.set_input_as_handled()를 호출할 수 있습니다. 
   게임플레이 입력의 경우 _unhandled_input() 및 _unhandled_key_input()이 일반적으로 GUI가 먼저 이벤트를 가로챌 수 있으므로 더 적합합니다. 
   참고 : 이 메서드는 노드가 SceneTree에 있는 경우(즉 고아가 아닌 경우)에만 호출됩니다. 
 - void _physics_process( float delta ) virtual : 메인 루프의 물리처리(physics processing) 단계에서 호출됩니다. physics processing는 프레임 속도가 물리와 동기화됨을 의미합니다. 즉 delta변수는 일정해야 합니다. delta는 초 단위입니다.
   physics processing가 활성화된 경우에만 호출되는데, 활성화는 이 메서드가 오버라이드 되면 자동으로 수행되며, set_physics_process()로 토글할 수 있습니다. 
   Object._notification의 NOTIFICATION_PHYSICS_PROCESS 알림에 해당합니다. 
   참고 : 이 메서드는 노드가 SceneTree에 있는 경우(즉 고아가 아닌 경우)에만 호출됩니다. 
 - void _process( float delta ) virtual : 메인루프의 처리(processing) 단계에서 호출됩니다. processing은 모든 프레임에서 가능한 한 빨리 발생하므로 이전 프레임이후의 delta 시간은 일정하지 ㅇ낳습니다. delta는 초단위 입니다. 
   Processing이 활성화된 경우에만 호출되는데, 활성화는 이 메서드가 오버라이드 되면 자동으로 수행되며, set_process()로 토글할 수 있습니다. 
   Object._notification 의 NOTIFICATION_PROCESS 알림에 해당합니다.
   참고 : 이 메서드는 노드가 SceneTree에 있는 경우(즉 고아가 아닌 경우)에만 호출됩니다. 
 - void _ready() virtual  : 노드가 "준비(ready)" 상태일 때, 즉 노드와 그 자식이 모두 SceneTree에 진입했을대 호출됩니다. 만약 노드에 자식이 있는 경우 자식 _ready() 콜백이 먼저 호출되고, 부모노드는 나중에 받습니다.
   Object._notification의 NOTIFICATION_READY 알림에 해당합니다. 변수에 대한 onready 키워드도 참조하십시오
   일반적으로 초기화에 사용됩니다. 더 이른 초기화의 경우 Object._init()를 사용할 수 있습니다. _enter_tree()도 참조하십시오.
   참고 : _ready()는 각 노드에 대해 한 번만 호출할 수 있습니다. SceneTree에서 노드를 제거하고 다시 추가한 후에는 _ready()가 두번째에는 호출되지 않습니다. 이는 request_ready() 다른 호출을 요청함으로서 우회할수 있으며, 노드를 다시 추가하기전에 어디서나 호출할 수 있습니다. 
 - void _unhandled_input( InputEvent event ) virtual :InputEvent 가 _input 또는 GUI Control 아이템에 의해 소비되지 않을 때 호출됩니다. InputEvent는 노드에서 소비할 때까지 노드트리를 통해 전파됩니다.
   unhandled input processing이 활성화된 경우에만 호출되는데, 활성화는 이 메서드가 오버라이드 되면 자동으로 수행되며, set_process_unhandled_input() 으로 토글할 수 있습니다. 
   input event를 소비하고 다른 노드로 전파되는 것을 중지하려면 SceneTree.set_input_as_handled()를 호출할 수 있습니다. 
   게임플레이 입력의 경우, GUI가 이벤트를 먼저 가로챌 수 있으므로, 일반적으로 _input()함수보다 이 함수와 _unhandled_key_input()함수가 더 적합니다. 
   참고 : 이 메서드는 노드가 SceneTree에 있는 경우(즉 고아가 아닌 경우)에만 호출됩니다. 
 - void _unhandled_key_input( InputEventKey event ) virtual : InputEventKey가 _input 또는 GUI Control 아이팀에 의해 소비되지 않을 때 호출됩니다. InputEvent는 노드에서 소비할 때까지 노트트리를 통해 전파됩니다.
   unhandled key input processing이 활성화된 경우에만 호출되며, 이 메서드가 오버라이드 도 ㅣ면 자동으로 수행되며, set_process_unhandled_key_input()으로 토글할 수 있습니다. 
   input event를 소비하고 다른 노드르 전파되는 것을 중지하려면 SceneTree.set_input_as_handled()를 호출할 수 있습니다. 
   게임플레이 입력의 경우, GUI가 이벤트를 먼저 가로챌 수 있도록 허용하므로, 일반적으로 _input() 함수보다 이 함수와 _unhandled_input()함수가 더 적합합니다. 
   참고 : 이 메서드는 노드가 SceneTree에 있는 경우(즉 고아가 아닌 경우)에만 호출됩니다. 
 - void add_child( Node node, bool legible_unique_name=false ) : 자식노드를 추가합니다. 노드는 자식을 여러개 가질 수 있지만, 모든 자식은 고유한 이름을 가져야 합니다. 부모 노드가 삭제되면 자식 노드도 자동으로 삭제되므로 최상위 노드를 삭제하여 전체 Scene을 제거할 수 있습니다. 
   legible_unique_name 이 true 이면 자식노드는 type대신 인스턴스화되는 노드의 이름을 기반으로 사람이 읽을 수 있는 이름을 갖게 됩니다.
   참고 : 자식노드가 이미 부모를 가진경우에는 함수가 실패합니다. 부모노드에서 자식노드를 제거하려면 먼저 remove_child()를 사용하십시오. 예를 들어
   ~~~ 
   if child_node.get_parent():
       child_node.get_parent().remove_child(child_node)
   add_child(child_node)
   ~~~
   참고 : 자식을 PackedScene에 유지하려면 add_child()를 호출하는 것 외에도 owner를 설정해야 합니다. 이는 니란적으로 tool 스크립트 와 editor플러그인과 관련이 있습니다. 만약 owner를 설정하지 않고 add_child()를 호출하면 새로 추가된 Node는 2D/3D뷰에서는 보이지만 SceneTree에서는 보이지 않습니다. 
 - void add_child_below_node(Node node, Node child_node, bool legible_unique_name=false) : child_node를 자식으로 추가합니다. 자식은 자식목록중에서 인자로 지정된 node 아래에 배치됩니다. 
   legible_unique_name 이 true이면 자식 노드는 type태신 인스턴스화 되는 노드의 이름을 기반으로 사람이 읽을 수 있는 이름을 갖게 됩니다. 
 - void add_to_group( String group, bool persistent=false) : 노드를 그룹에 추가합니다. 그룹은 노드의 하위집합에 대해 이름을 지정하고 구성하는 도우미입니다. 예를 들면 "enemies" 또는 "collectable"
   노드는 여러 그룹에 속할 수 있습니다. 노드는 언제든지 그룹에 할당될 수 있지만, SceneTree 내부에 있을때까지는 추가되지 않을 것입니다. (is_inside_trree()함수 참고). SceneTree의 그룹 메서드를 참고하세요
   persistent 파라미터는 PackedScene에 노드를 압축하고 파일에 저장될 때 사용됩니다.  persistent가 아닌 그룹은 저장되지 않습니다. 
   참고 : 성능상의 이유로 노드 그룹의 순서는 보장되지 않습니다. 노드그룹의 순서는 프로젝트 실행에 따라 다를 수 있으므로 의존해서는 안 됩니다. 
 - bool can_process() const : SceneTree가 pause 된 동안 노드가 처리할 수 있으면 true를 반환합니다. (pause_mode 참고)
   SceneTree가 일시 중지되지 않은 경우 항상 true를 반환하고 노드가 트리에 없으면 false를 반환합니다. 
 - SceneTreeTween create_tween() : 새로운 SceneTreeTween을 만들고 이 노드에 바인딩합니다. 이는 다음을 수행하는 것과 동일합니다.
 ~~~
   get_tree(). create_tween().bind_node(self)
 ~~~
 - Node duplicate( int flags=15) const : 노드를 복제하여 새 노드를 반환합니다. 
   flags를 사용하여 동작을 미세 조정할 수 있습니다. (DuplicateFlags 참조, https://docs.godotengine.org/en/stable/classes/class_node.html#enum-node-duplicateflags)
   참고 : 노드에 생성자 인수가 있는 스크립트가 포함된 경우(즉 Object._init 메서드에 인수를 제공해야 하는 경우) 제대로 작동하지 않습니다. 이 경우 스크립트 없이 노드가 복제됩니다.
 - Node find_node( String mask, bool recursive=true, bool owned=true ) const : Strings.match 에서와 같이 이름이 mask와 일치하는 이 노드의 하위노드를 찾습니다. 
   즉 대소문자를 구분하지만, "*"는 0개 이상의 문자와 일치하고 "?"는 "."을 제외한 모든 단일 문자와 일치합니다. 
   일치하는 노드가 없으면 null을 반환합니다. 
   참고 : 전체 경로와 일치가 아닌, 개별노드 이름에 대해서만 일치를 검사합니다.
   파라미터 owend가 true인 경우 이 메서드는 오직 owner가 이 노드인것에 대해서만 검사합니다. 이는 스크립트를 통해 인스턴스화된 장면에 특히 중요합니다. 이러한 장면에는 소유자가 없기 때문입니다. 
   참고 : 이 메서드는 노드의 모든 자손을 전부 검사하기 때문에, 다른 노드에 대한 참조를 얻는 가장 느린방법입니다. 가능하면 대신 get_node() 사용을 고려하십시오. 
   finde_node() 너무 자주 사용하지 앟으려면 노드참조를 변수에 캐싱하는 것이 좋습니다. 
 - Node find_parent(String mask) const : String.match 에서와 같이 이름이 mask와 일치하는 현재 노드의 첫번째 부모를 찾습니다.
   즉 대소문자를 구분하지만, "*"는 0개 이상의 문자와 일치하고 "?"는 "."을 제외한 모든 단일 문자와 일치합니다. 
   참고 : 전체 경로와 일치가 아닌, 개별노드 이름에 대해서만 일치를 검사합니다.
   참고 : 이 방법은 장면 트리에서 위쪽으로 이동하므로 크고 깊게 중첩된 SceneTree에서는 속도가 느려질 수 있습니다. 가능하면 대신 get_node() 사용을 고려하십시오. 
   find_parent() 너무 자주 사용하지 않으려면 노드 참조를 변수에 캐싱하는 것이 좋습니다. 
 - Node get_child( int idx) const : 인덱스로 자식노드를 반환합니다. (get_child_count 참고) 이 방법은 종종 노드의 모든 자식을 반복하는데 사용됩니다. 
   이름을 통해 자식노드에 액세스하려면 get_node() 사용하십시오. 
 - int get_child_count() const : 자식노드의 수를 반환합니다. 
 - Array get_children() const : 노드의 자식에 대한 참조 배열을 반환합니다. 
 - Array get_groups() const : 노드가 멤버로 속해 있는 그룹들의 배열을 반환합니다. 
   참고 : 성능상의 이유로 노드 그룹의 순서는 보장되지 않습니다. 노드 그룹의 순서는 프로젝트 실행에 따라 다를 수 있으므로 의존해서는 안 됩니다. 
   참고 : 엔진은 일부 그룹이름을 내부적으로 사용합니다.(모두 밑줄로 시작) 내부 그룹과의 충돌을 피하려면 이름이 밑줄로 시작하는 커스텀 그룹을 추가하지 마십시오. get_groups()를 반복하는 동안 내부 그룹을 제외하려면 다음 스니펫을 사용하십시오. 
   ~~~
   # Stores the node's non-internal groups only (as an array of Strings).
   var non_internal_groups = []
   for group in get_groups():
       if not group.begins_with("_"):
           non_internal_groups.push_back(group)
   ~~~
 - int get_index() const : 노드의 인덱스, 즉 부모에서 형제들사이의 위치를 반환합니다. 
 - int get_network_master() const : 이 노드에 대한 네트워크 마스터의 피어ID를 반환합니다. set_network_master()를 참고하세요.
 - Node get_node( NodePath path ) const : 노드를 가져옵니다. NodePath는 노드에 대한 (현재 노드에서) 상대경로 또는 (SceneTree에서) 절대 경로 일 수 있습니다. 
   경로가 없으면 null이 반환되고 에러가 로그로 기록됩니다. 반환값에 대한 메서드에 액세스하려고 하면 "Attempt to call <method> on a null instance" 에러가 발생합니다. 
   참고 : 절대경로 가져오기는 노드가 SceneTree 내부에 있을 때만 작동합니다(is_inside_tree 참고)
   예제 : 현재 노드가 Character 이고 다름 트리가 있다고 가정합니다. 
   ~~~
   /root
   /root/Character
   /root/Character/Sword
   /root/Character/Backpack/Dagger
   /root/MyGame
   /root/Swamp/Alligator
   /root/Swamp/Mosquito
   /root/Swamp/Goblin
   ~~~
   가능한 패스는 다음과 같습니다. 
   ~~~
   get_node("Sword")
   get_node("Backpack/Dagger")
   get_node("../Swamp/Alligator")
   get_node("/root/MyGame")
   ~~~
 - Array get_node_and_resource(NodePath path) : NodePath의 서브네임(예 Area2D/CollisionShape2D:shape)으로 지정된 대로 노드와 해당리소스 하나를 가져옵니다.
   NodePath에 중첩된 리소스가 여러 개 지정된 경우 마지막 리소스를 가져옵니다. 
   반환 값은 크기 3의 배열입니다. 첫번째 인덱스는 노드를 가리키고(찾지 못하면 null), 두번째 인덱스는 리소스를 가리키고(찾지못하면 null), 세번째 인덱스는 나머지 NodePath입니다(있는경우)
   예를 들어 Area2D/CollisionShape2D 가 유효한 노드이고 shpae 프로퍼티에 RectangleShape2D 리소스가 할당되었다고 가정하면 다음과 같은 출력이 있을 수 있습니다. 
   ~~~
   print(get_node_and_resource("Area2D/CollisionShape2D")) # [[CollisionShape2D:1161], Null, ]
   print(get_node_and_resource("Area2D/CollisionShape2D:shape")) # [[CollisionShape2D:1161], [RectangleShape2D:1156], ]
   print(get_node_and_resource("Area2D/CollisionShape2D:shape:extents")) # [[CollisionShape2D:1161], [RectangleShape2D:1156], :extents]
   ~~~
 - Node get_node_or_null(NodePath path) const : get_node()와 유사하지만 경로가 유효한 노드를 가리키지 않는 경우 에러를 기록하지 않습니다. 
 - Node get_parent() const : 현재 노드의 부모 노드를 반환하거나 노드에 부모가 없으면 null 을 반환합니다. 
 - NodePath get_path() const : 현재 노드의 절대 경로를 반환합니다. 현재 노드가 SceneTree 내부에 있는 경우에만 작동합니다.(is_inside_tree() 참조)
 - NodePath get_path_to( Node node ) const :  이 노드에서 지정된 노드로의 상대 NodePath를 반환합니다. 두 노드는 동일할 Scnene에 있어야 하며 그렇지 않으면 기능이 실패합니다. 
 - float get_physics_process_delta_time() const : 마지막 물리바운드프레임(_physics_process() 참고) 이후 경과된 시간(초)을 반환합니다. 
   Engine.iterations_per_second 를 통해 초당 프레임이 변경되지 않는 한 physics processing 에서 항상 상수값입니다. 
 - int get_position_in_parent() const : SceneTree 브랜치에서 노드의 순서를 반환합니다. 예를 들어, 첫 번째 자식노드에서 호출되면 위치는 0입니다. 
 - float get_process_delta_time() const : 마지막 process 콜백이후 경과된 시간(초)을 반환합니다. 이 값은 프레임다 다를 수 있습니다. 
 - bool get_scene_instance_load_placeholder() const : 이것이 인스턴스 로드 플레이스 홀더인 경우 true를 반환합니다. InstancePlaceholder를 잠조하세요.(https://docs.godotengine.org/en/stable/classes/class_instanceplaceholder.html#class-instanceplaceholder)
 - SceneTree get_tree() const : 이 노드를 포함하는 SceneTree를 반환합니다. 
 - Viewport get_viewport() const : 노드의 Viewport를 반환합니다. 
 - bool has_node( NodePath path ) const : NodePath가 가리키는 노드가 존재하면 true를 반환합니다. 
 - bool has_node_and_resource( NodePath path ) const : NodePath가 유효한 노드를 가리키고 해당 subname이 유효한 리소스를 가리키는 경우 true를 반환합니다. (예 : Area2D/CollisionShape2D:shape)
   리소스 유형이 아닌 프로퍼티(예 노드 또는 프리미티브 매스타입)는 리소스로 간주되지 않습니다. 
 - bool is_a_parent_of( Node node ) const : 주어진 노드가 현재 노드의 직접 또는 간접 자식이면 true를 반환합니다. 
 - bool is_displayed_folded() const : Scene Dock에서 노드가 접힌(축소된) 경우 true를 반환합니다. 
 - bool is_greater_than( Node node ) const : 주어진 노드가 현재노드보다 Scnene 하이어라키 에서 나중에 발생했다면 true를 반환합니다. 
 - bool is_in_group( String group ) const : 이 노드가 지정된 그룹에 있으면 true를 반환합니다. 설명의 참고사항과 SceneTree의 group 메서드를 참고하세요
 - bool is_inside_tree() const : 이 노드가 현재 SceneTree 안에 있으면 true를 반환합니다. 
 - bool is_network_master() const : 로컬시스템이 이 노드의 master이면 true를 반환합니다. 
 - bool is_physics_interpolated() const : 이 노드에 대해 물리보간 플래그가 설정되어 있으면 true를 반환합니다(physics_interpolation_mode()함수를 참고하세요)
   참고 : 보간은 플래그가 설정되고 SceneTree 내에서 물리보간이 활성화된 경우에만 활성화됩니다. 이는 is_physics_interpolated_and_enabled()를 사용하여 테스트할 수 있습니다. 
 - bool is_physics_interpolated_and_enabled() const : 물리 보간이 활성화되고 (physics_interpolation_mode() 참고) SceneTree에서도 활성화되어 있다면 true를 반환합니다. 
   이는 물리보간이 전역적으로 활성화되어 있는지 여부도 확인하는 is_physics_interpolated()의 편리한 버전입니다. 
   SceneTree.physics_interpolation(https://docs.godotengine.org/en/stable/classes/class_scenetree.html#class-scenetree-property-physics-interpolation)  및 ProjectSettings.physics/common/physics_interpolation 을 참고하세요(https://docs.godotengine.org/en/stable/classes/class_projectsettings.html#class-projectsettings-property-physics-common-physics-interpolation)
 - bool is_physics_processing() const : 물리 처리가 활성화된 경우 true를 반환합니다. (Set_physics_process()  참고)
 - bool is_physics_processing_internal() const : 내부 피직스 프로세싱이 활성화된 경우 true를 반환합니다.(set_physics_process_internal() 참고 )
 - bool is_processing() const : processing 이 활성화된 경우 true를 리턴합니다( set_process() 참고 )
 - bool is_processing_input() const : 노드가 input을 처리중이면 true를 반환합니다( set_process_input() 참고 )
 - bool is_processing_internal() const : 내부 processing 이 활성화된 경우 true를 반환합니다(set_process_internal() 참고 )
 - bool is_processing_unhandled_input() const : 노드가 unhandled input을 처리하는 경우 true를 반환합니다( set_process_unhandled_input() 참고 )
 - bool is_processing_unhandled_key_input() const : 노드가 unhandled key input 을 처리하는 경우 true를 반환합니다( set_process_unhandled_key_input() 참고 )
 - void move_child( Node child_node, int to_position ) : 자식 노드를 다른 자식 중에서 다른위치(순서)로 이동합니다. calls, signals 등은 트리순서로 수행되므로 자식 노드의 순서를 변경하는 것이 유용할 수 있습니다. 
 - void print_stray_nodes() : 모든 stray 노드(SceneTree 외부의 노드)를 인쇄합니다. 디버깅에 사용됩니다. 디버그 빌드에서만 작동
 - void print_tree() : 트리를 stdout에 인쇄합니다. 주로 디버깅 목적으로 사용됩니다. 이 버전은 현재 노드에 상대적인 경로를 표시하며 get_node() 함수에 복사/붙여넣기에 적합합니다. 
   예제 출력
   ~~~
   TheGame
   TheGame/Menu
   TheGame/Menu/Label
   TheGame/Menu/Camera2D
   TheGame/SplashScreen
   TheGame/SplashScreen/Camera2D
   ~~~
 - void print_tree_pretty() : print_tree()와 유사하게 트리를 stdout으로 출력합니다. 이 버전은 Scene inspector에 표시되는 것과 유사한 더 많은 그래픽 표현을 표시합니다. 큰 tree를 조사할 때 유용합니다. 
   예제 출력
   ~~~
   ┖TheGame
   ┠╴Menu
   ┃  ┠╴Label
   ┃  ┖╴Camera2D
   ┖SplashScreen
      ┖Camera2D
	~~~
 - void propagate_call( String method, Array args=[], bool parent_first=false) : 지정된 method 가 존재하는 경우 지정된 args 인자를 사용하여 이 노드에서 호출하고 모든 자식에 대해 재귀적으로 호출합니다. 
   만약 parent_first 인자가 true이면 메서드는 현재 노드에서 먼저 호출된 다음 모든 자식에서 호출됩니다. parent_first가 false이면 자식이 먼저 호출됩니다. 
 - void propagate_notification( int what ) : 모든 노드에서 Object.notification 을 호출하여 재귀적으로 현재 노드와 모든 자식에게 알립니다. 
 - void queue_free() : 현재 프레임의 끝에서 삭제할 노드를 큐에 넣습니다. 삭제되면 모든 자식노드들도 삭제됩니다.  
   이 방법은 Object.free와 달리 노드를 안전하게 삭제할 수 있도록 합니다. Object.is_queued_for_deletion 을 사용하여 프레임 끝에서 노드가 삭제되는지 여부를 확인합니다. 
   중요 : 노드를 가리키는 변수가 있는 경우 노드가 해제되도 null에 할당되지 않습니다. 대신 이전에 해제된 인스턴스를 가리키며 해당노드의 메서드를 호출하거나, 해당노드의 프로퍼티에 액세스하기 전에 @GDScript.is_instance_valid()로 확인해야 합니다. 
 - void raise() : 이 노드를 부모 노드의 자식 계층구조의 제일 밑으로 이동합니다. 그리기 순서가 트리의 순서에 따라 달라지기 때문에 GUI(control 노드)에서 종종 유용합니다.
   최상위 노드가 먼저 그려진 다음 계층 구조에서 최상위 노드 아래에 있는 모든 형제가 그 위에 연속적으로 그려집니다. raise()를 사용한 후에 Control은 형제 위에 그려집니다. 
 - void remove_and_skip() : 노드를 제거하고 모든 자식을 부모 노드의 자식으로 설정합니다(있는 겨우). 제거된 노드를 통과하는 모든 이벤트 구독은 구독취소됩니다. 
 - void remove_child(Node node) : 자식노드를 제거합니다. 노드는 삭제되지 않으며 수동으로 삭제해야 합니다. 
   참고 : 이 함수는 owner가 더 이상 부모 또는 조상이 아닌경우 제거된 Node(또는 그 자손)의 owner를 null 로 설정할 수 있습니다. 
 - void remove_from_group( String group ) : 그룹에서 노드를 제거합니다. 설명의 참고사항과 SceneTree의 그룹메서드를 참고하세요
 - void replace_by( Node node, bool keep_data=false ) :  Scene에 있는 노드를 지정된 노드로 바꿉니다. 이 노드를 통과하는 구독은 손실됩니다.
   참고 : 인자로 주어진 노드는 교체된 노드가 가진 모든 자식노드들의 새로운 부모가 됩니다. 
   참고 : 교체된 노드는 자동으로 해제되지 않으므로 나중에 사용할 수 있도록 변수에 보관하거나 Object.free()를 사용하여 해제해야 합니다. 
 - void request_ready() : _ready()가 다시 호출되도록 요청합니다. 메서드는 즉시 호출되지 않지만, 노드가 SceneTree에 다시 추가될때로 예약됩니다(_ready() 참고 ) 
   _ready()는 요청한 노드에 대해서만 호출됩니다. 즉 자식노드들도 _ready()를 호출하기 원한다면 개별로 다시 요청해야 합니다. ( 이 경우, _ready()는 일반적인 순서와 동일한 순서로 호출됨)
 - void reset_physics_interpolation() : 물리 보간이 활성화되면 노드를 근본적으로 다른 transform(예 : 레벨내 배치)으로 이동하면 객체가 physics tick을 통해 이전 위치에서 새 위치로 이동하도록 렌더링될 때 눈에 보이는 결함이 발생할 수 있습니다. 
   이 결함은 reset_physics_interpolation()을 호출하여 방지할 수 있습니다. 이는 physics ticks이 완료될 때까지보간을 일시적으로 끕니다. 
   NOTIFICATION_RESET_PHYSICS_INTERPOLATION 은 노드와 모든 자식에서 재귀적으로 수신됩니다. 
   참고 : 이 함수는 노드를 이동하기 전이 아니라 이동한 후에 호출해야 합니다. 
 - Variant rpc( String method, ...) vararg : 지정된 메서드에 대한 원격 프로시저 호출 요청을 네트워크의 피어(및 로컬)로 보내고 선택적으로 모든 추가 인수를 RPC에서 호출한 메서드에 대한 인수로 보냅니다. 
   호출 요청은 정확히 동일한 노드 이름을 포함하여 동일한 NodePath를 가진 노드에서만 수신됩니다.  
   동작은 지정된 메서드에 대한 RPC 구성에  따라 다릅니다. rpc_config()를 참고하세요. 메서드는 기본적으로 RPC에 노출되지 않습니다. 프로퍼티를 위해서는 rset() rset_config() 도 참고하세요 null을 반환합니다. 
   참고 : SceneTree 에서 connected_to_server 신호를 받은 후에만 클라이언트에서 RPC를 안전하게 사용할 수 있습니다. 또한 server_disconnected와 같은 SceneTree 시그널 또는 SceneTree.network_peer.get_connection_status() == CONNECTION_CONNECTED를 확인하여 연결 상태를 추적해야 합니다. 
 - void rpc_config( String method, RPCMode mode ) : 인자 method의 RPC 모드를 지정된 모드로 변경합니다. RPCMode를 참고하세요 (https://docs.godotengine.org/en/stable/classes/class_multiplayerapi.html#enum-multiplayerapi-rpcmode)
   대안은 해당 키워드(remote, master, puppet, remotesync, mastersync, puppetsync)로 메서드 및 속성에 주석을 추가하는 것입니다. 
   기본적으로 메서드는 네트워킹(및 RPC)에 노출되지 않습니다. 프로퍼티는 rset과 rset_config 를 참고하세요
 - Variant rpc_id(int peer_id, String method, ...)vararg : peer_id로 식별되는 특정 피어에 rpc를 보냅니다(NetworkedMultiplayerPeer.set_target_peer 참고)null을 반환합니다. 
 - Variant rpc_unreliable( String method, ... ) vararg : 신뢰할 수 없는 프로토콜을 사용하여 rpc를 보냅니다. null을 반환합니다.
 - Variant rpc_unreliable_id( int peer_id, String, method, ...) vararg : 신뢰할 수 없는 프로토콜을 사용하여 peer_id로 식별된 특정 피어에 rpc를 보냅니다. (NetworkedMultiplayerPeer.set_target_peer 참고)null을 반환합니다. 
 - void rset( String property, Variant Value ) : 다른 피어(및 로컬)에서 프로퍼티 값을 원격으로 변경합니다. 동작은 주어진 프로퍼티에 대한 RPC 구성에 따라 다릅니다. rset_confi를 참고하세요. 메서드를 위한 RPCS는 rpc함수를 참고하세요. 대부분의 정보는 이 메서드에서도 적용됩니다. 
 - void rset_config( String property, RPCMode mode ) : 인자 proeprty의 RPC 모드를 인자 mode로 변경합니다. RPCMode를 참고하세요. 대안은 해당 키워드(remote, master, puppet, remotesync, mastersync, puppetsync)로 메서드및 프라퍼티에 주석을 추가하는 것입니다. 
   기본적으로 프라퍼티는 네트워킹 (및 RPC)에 노출되지 않습니다. 메서드에 대해서는 rpc 및 rpc_config를 참고하세요
 - void rset_id(int peer_id, String property, Variant value ) : peer_id 로식별되는 특정피어의 프로퍼티 값을 원격으로 변경합니다(NetworkedMultiplayerPeer.set_target_peer 참고)
 - void rset_unreliable( String property, Variant value ) : 신뢰할 수 없는 프로토콜을 사용하여 다른 피어(및 로컬)에서 프로퍼티 값을 원격으로 변경합니다.
 - void rset_unreliable_id(int peer_id, String propergy, Variant value ) 신뢰할 수 없는 프로토콜을 사용하여 peer_id로 식별되는 특정 피어의 프로퍼티 값을 원격으로 변경합니다. (NetworkedMultiplayerPeer.set_target_peer 참고)
 - void set_display_folded( bool fold ) : Scene dock 에서 노드의 접힌상태를 설정합니다. 
 - void set_network_master( int id, bool recursive=true) : 노드의 네트워크 마스터를 주어진 peer id를 가진 피어로 설정합니다. 네트워크 마스터는 네트워크 노드에 대한 권한이 있는 피어입니다. 
   master 및 puppet 키워드와 함께 사용하면 유용합니다. 기본적으로 상위 노드에서 상속되며 궁극적으로 기본 피어 ID 1(서버)이 됩니다. 
   recursive가 지정된 피어는 이 노드의 모든 자식에 대한 마스터로 재귀적으로 설정됩니다. 
 - void set_physics_process( bool enable ) : 물리(즉 고정프레임 속도) 처리를 활성화하거나 비활성화합니다. 
   노드가 process  중일때, 고정된(일반적으로 60FPS, 변경하려면 Engine.iterations_per_second 참고) 간격으로 NOTIFICATION_PHYCIS_PROCESS를 수신합니다.(존재하는 경우 _physics_process 콜백이 호출됨)
   _physics_process()가 오버라이드되면 자동으로 활성화됩니다. _ready() 이전에 이것에 대한 호출은 모두 무시됩니다. 
 - void set_physics_process_internal( bool enable ) : 이 노드에 대한 내부 물리를 활성화 또는 비활성화 합니다. 
   internal physics processing(내부 물리처리)는 일반 _physics_process() 호출과 별도로 발생하며 노드가 일시 중지되거나 스크립팅을 통해 물리처리가 비활성화된 경우에도 적절한 기능을 보장하기 위해 일부 노드에서 내부적으로 사용됩니다
   내장 노드의 동작을 조작하기 위한 고급 사용에만 유용합니다. 
   경고 : 내장 노드는 자체 논리에 대한 내부 처리에 의존하므로 코드에서 이 값을 변경하면 예기치 않은 동작이 발생할 수 있습니다. 이 내부 논리에 대한 스크립트 액세스는 특정 고급사용을 위해 제공되지만 안전하지 않으며 지원되지 않습니다. 
 - void set_process( bool enable ) : processing을 활성화하거나 비활성화합니다. 노드가 처리될때 그려지는 모든 프레임에서 NOTIFICATION_PROCESS 를 수신합니다. (존재하는 경우 _process()콜백이 호출됨)
   _process()가 오버라이드 되면 자동으로 활성화됩니다. _ready() 호출 이전에 이것에 대한 호출은 무시됩니다. 
   
 - void set_process_input( bool enable ) : input processing을 활성화하거나 비활성화합니다. 이것은 GUI control에 필요하지 않습니다. _input()이 오버라이드 되면 자동으로 활성화됩니다. _ready()이전에 이것에 대한 모든 호출은 무시됩니다. 
 - void set_process_internal(bool enable) : 이 노드에 대한 internal processing을 활성화하거나 비활성화합니다. 
   내부처리는 일반 _process() 호출과 별도로 발생하며 일부 노드에서 내부적으로 사용되어 노드가 일시 중지되거나 스크립팅을 위해 비활성화된 경우에도 적절한 기능을 보장합니다. 내장 노드의 동작을 조작하기 위한 고급 사용에만 유용합니다. 
   경고 : 내장 노드는 자체 논리에 대한 내부 처리에 의존하므로 코드에서 이 값을 변경하면 예기치 않은 동작이 발생할 수 있습니다. 이 내부 논리에 대한 스크립트 액세스는 특정 고급사용을 위해 제공되지만 안전하지 않으며 지원되지 않습니다. 
 - void set_process_unhandled_input( bool enable ) : unhandled input processing 을 활성화합니다. 이것은 GUI control에 필요하지 않습니다. 
   이를 통해 노드는 이전에 처리되지 않은 모든 입력을 수신할 수 있습니다(일반적으로 control에 의해) _unhandled_input() 이 오버라이드 되면 자동으로 활성화 됩니다. _ready()이전에 이것에 대한 모든 호출은 무시됩니다. 
 - void set_process_unhandled_key_input( bool enable ) : unhandled key input processing을 활성화합니다. _unhandled_key_input()이 오버라이드 되면 자동으로 활성화됩니다. _ready()이전에 이것에 대한 모든 호출은 무시됩니다. 
 - void set_scene_instance_load_placeholdeR( bool load_placeholder ) : 인스턴스 로드 자리표시자인지 여부를 설정합니다. InstancePlaceHolder를 참고하세요
 - void update_configuration_warning() : Scene Dock 에서 이 노드에 대해 표시되는 경고를 업데이트 합니다. _get_configuration_warning()을 사용하여 표시할 경고 메세지를 설정합니다. 