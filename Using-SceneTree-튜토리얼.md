링크 
 - https://docs.godotengine.org/en/stable/tutorials/scripting/scene_tree.html
# 소개
 - 이전 튜토리얼에서는 모든 것이 노드 개념을 중심으로 진행되었습니다. Scene은 노드의 모음입니다. 노드는 SceneTree에 들어가면 활성화됩니다. 
# MainLoop
 - Godot 가 내부적으로 작동하는 방식은 다음과 같습니다. 처음에 실행되는 유일한 인스턴스인 OS 클래스가 있습니다. 그런다음 모든 드라이버, 서버, 스크립팅 언어, 씬 시스템 등이 로드됩니다.
 - 초기화가 완료되면, OS가 실행할 MainLoop를 제공해야 합니다. 지금까지 이 모든것이 내부적으로 작동하는 것입니다.(내부적으로 작동하는 방식에 관심이 있는 경우 소스코드에서 main/main.cpp 파일을 확인하세요)
 - 사용자 프로그램, 또는 게임은 MainLoop 에서 시작됩니다. 이 클래스에는 initialization, idle(프레임 동기화 콜백), fixed(물리 동기화 콜백), input을 위한 몇 가지 메서드가 있습니다. 
   다시 말하지만 이것은 낮은 수준이며 Godot에서 게임을 만들때 자신의 MainLoop를 작성하는 것은 거의 의미가 없습니다. 

# SceneTree
 - Godot의 작동방식을 설명하는 방법 중 하나는 저수준 미들웨어를 넘어선 고수준 게임 엔진이라는 것입니다. 
 - Scene System은 게임 엔진이고, OS와 Server는 저수준 API 입니다. 
 - Scene system은 자체 메인 루프를 OS인 SceneTree에 제공합니다. 이것은 Scene을 실행할 때 자동으로 인스턴스화되고 설정되므로 추가 작업을 수행할 필요가 없습니다.
 - 몇 가지 중요한 용도가 있기 때문에 이 클래스가 존재한다는 것을 아는 것이 중요합니다. 
   1. 여기에는 루트 Viewport가 포함되어 있습니다. 루트 Viewport는 Scene이 처음 열렸을때 자식으로 추가되어 SceneTree의 일부가 됩니다(자세한 내용은 다음에 설명)
   2. 여기에는 그룹에 대한 정보가 포함되어 있으며 그룹의 모든 노드를 호출하거나, 노드목록을 가져올 수 있는 수단이 있습니다. 
   3. 여기에는 pause 설정 또는 process 종료와 같은 일부 전역 상태 기능이 포함되어 있습니다. 
 - 노드가 SceneTree의 일부인 경우 SceneTree 싱글톤은 Node.get_tree()를 호출하여 얻을 수 있습니다. 
 
# Root viewport 
 - 루트 뷰포트는 항상 Scene의 맨 위에 있습니다. 노드에서 다음 두 가지 방법으로 얻을 수 있습니다.
   ~~~
   get_tree().get_root() # Access via scene main loop.
   get_node("/root") # Access via absolute path.
   ~~~
 - 이 노드에는 main 뷰포트가 포함되어 있습니다. (뷰포트자체가 Node의 한 종류이다)뷰포트의 자식은 기본적으로 뷰포트 내부에 그려지므로, 모든 노드의 맨 위는 항상 이 타입의 노드이며 그렇지 않으면 아무것도 표시되지 않습니다.
 - Scnene에 다른 뷰포트를 만들수 있지만(화면 분할 효과 등을 위해), 이 뷰포트는 사용자가 만들지 않는 유일한 뷰포트입니다. SceneTree 내부에서 자동으로 생성됩니다. 

# Scene tree
 - 노드가 직접 또는 간접적으로 루트 뷰포트에 연결되면 Scene tree의 일부가 됩니다. 
 - 즉 이전 튜토리얼에서 설명한 대로 _enter_tree() 및 ready() 콜백(및 _exit_tree() 콜백 )을 받습니다. 
   [이미지 주소 : https://docs.godotengine.org/en/stable/_images/activescene.png]
 - 노드가 SceneTree에 들어가면 활성화 됩니다. 그러면 process, input 받기, 2D 및 3D 시각적 표시, 알림 수신 및 전송, 사운드 플레이 등에 필요한 모든 것에 액세스 할 수 있습니다. SceneTree에서 제거되면 이러한 능력을 잃습니다. 

# Tree order
 - 2D 그리기, processing, 알림받기와 같은 Godot의 대부분의 노드작업은 트리 순서로 수행됩니다. 즉 트리 순서가 낮은 부모 및 형제는 현재 노드보다 먼저 알림을 받습니다. 
   [이미지 주소 : https://docs.godotengine.org/en/stable/_images/toptobottom.png]

# Scene Tree 에 진입하여 "활성화"
 1. Scene이 디스크에서 로드되거나 스크립팅으로 생성됩니다. 
 2. 해당 Scene의 루트노드(단 하나의 루트 기억하십니까?)는 (SceneTree에 있는) 루트 뷰포트의 자식으로 추가되거나 그 자식 또는 손자에 추가됩니다. 
 3. 새로 추가된 Scene의 모든 노드는 위에서 아래 순서로 "enter_tree" 알림(GDScript의 _enter_tree() 콜백)을 수신합니다. 
 4. 추가 알림 "ready"(GDScript의 _ready()콜백)는 노드와 모든 자식이 활성화된 Scene에 있을때 편의를 위해 제공됩니다.
 5. Scene(또는 그 일부)이 제거되면 "exit_scene" 알림(GDScript의 _exit_free() 콜백)을 아래에서 위로 수신합니다. 
 
# Changing current scene
 - Scene이 로드된 후 이  Scene을 다른 Scene으로 변경하려는 경우가 많습니다. 이를 수행하는 간단한 방법은 SceneTree.change_scene() 함수를 사용하는 것입니다. 
   ~~~
   func _my_level_was_completed():
   get_tree().change_scene("res://levels/level2.tscn")
   ~~~
 - 파일 경로를 사용하는 대신 SceneTree.change_scene_to(PackedScene scene) 함수를 사용하여 미리 만들어진 PackedScene 리소스를 사용할 수도 있습니다. 
   ~~~
   var next_scene = preload("res://levels/level2.tscn")

   func _my_level_was_completed():
       get_tree().change_scene_to(next_scene)
   ~~~
 - 이는 Scene을 전환하는 빠르고 유용한 방법이지만, 새로운 Scene이 로드되어 실행될 때까지 게임이 정지된다는 단점이 있습니다. 
   게임개발의 어느 시점에서는 프로그래스바, 애니메이션 인디케이터 또는 스레드(백그라운드)로딩을 사용하여 적절한 로드 화면을 만드는 것이 바람직할 수 있습니다. 
   이 작업은 자동 로드(다음 장 참조) 및 백그라운드 로드(https://docs.godotengine.org/en/stable/tutorials/io/background_loading.html#doc-background-loading)를 사용하여 수동으로 수행해야 합니다. 
