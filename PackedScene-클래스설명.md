PackedScene
# 상속
 - Resource - Reference - Object
# 설명
 - 시리얼라이즈된 Scene의 추상화
 - Scene 파일에 대한 단순화된 인터페이스입니다. Scene 리소스 자체에서 수행할 수 있는 작업 및 검사에 대한 액세스를 제공합니다. 
 - 노드를 파일에 저장하는데 사용할 수 있습니다. 저장할 때 노드와 노드가 소유한 모든 노드들이 저장됩니다. (Node의 owner 프로퍼티 참고)
 - 참고 : 노드는 자신을 소유할 필요가 없습니다. 
   
 - 세이브 된 Scene을 로드하는 예
   ~~~ 
   # 컴파일타임에 path를 알 수 없는 경우 preload 대신 load()를 사용하십시오.  Use `load()` instead of `preload()` if the path isn't known at compile-time.
   var scene = preload("res://scene.tscn").instance()
   # 스크립트가 연결된 노드의 자식으로 노드를 추가합니다. Add the node as a child of the node the script is attached to.
   add_child(scene)
   ~~~
 - 서로 다른 owner를 가진 노드들을 저장하능 예 : 다음 예에서는 3개의 오브젝트를 생성합니다.  Node2D(node), RigidBody2D(rigid), CollisionObject2D(collision)  
   collision 은 rigid의 자식이고, rigid는 node의 자식입니다. 오직 rigid 만 node가 소유하므로, pack은 이 두 노드만 저장하고 collision 은 저장하지 않습니다. 
   ~~~
   # 오브젝트들을 만든다. Create the objects.
   var node = Node2D.new()
   var rigid = RigidBody2D.new()
   var collision = CollisionShape2D.new()

   # 오브젝트 계층구조를 만든다. Create the object hierarchy.
   rigid.add_child(collision)
   node.add_child(rigid)

   # rigid의 owner를 변경한다. 그러나 collision은 하지 않는다. Change owner of `rigid`, but not of `collision`.
   rigid.owner = node

   var scene = PackedScene.new()
   # 오직 node와 rigid만 팩된다. Only `node` and `rigid` are now packed.
   var result = scene.pack(node)
   if result == OK:
       var error = ResourceSaver.save("res://path/name.scn", scene)  # Or "user://..."
       if error != OK:
           push_error("An error occurred while saving the scene to disk.")
		   
   ~~~
   
# 프로퍼티
 - Dictionary _bundled : Scene의 딕셔너리 표현입니다. 
   사용가능한 키에는 PackedScen의 리소스에 대해 "rnames", "variant" , 노드에 대해 "node_count", "nodes", "node_paths", 기본 Scene 자식 오버라이드에 대해 "editable_instance", 신호연결에 대해 "conn_count", "conn", 포맷스타일에 대해 "version" 입니다. 
   기본값 ( {"conn_count": 0,"conns": PoolIntArray(  ),"editable_instances": [  ],"names": PoolStringArray(  ),"node_count": 0,"node_paths": [  ],"nodes": PoolIntArray(  ),"variants": [  ],"version": 2} )
   
# 메서드
 - bool can_instance() const : Scene 파일에 노드가 있으면 true를 리턴합니다. 
 - SceneState get_state() : scene 파일의 내용을 나타내는 SceneState를 리턴합니다. 
 - Node instance( GenEditState edit_state=0 ) const : Scnene 의 node 계층구조를 인스턴스화합니다. 차일드 Scnene의 인스턴스화를 트리거합니다. 
   루트 노드에서 Node.NOTIFICATION_INSTANCED 알림을 트리거합니다. 
 - Error pack( Node path ) : Pack 은 주어진 노드가 소유하지 서브노드를 무시합니다. Node.owner를 참조하십시오. 

> * test