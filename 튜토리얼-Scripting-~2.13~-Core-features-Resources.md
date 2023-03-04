튜토리얼 Scripting ~2.13~ Core features Resources

# 링크
 - https://docs.godotengine.org/en/3.5/tutorials/scripting/resources.html#

# Resources

## Node 와 Resources
 - 이 튜토리얼까지 우리는 Godot의 Node 클래스에 초점을 맞췄습니다. 이것이 동작을 코딩하는 데 사용하고 대부분의 엔진 기능이 이에 의존하기 때문입니다.
   마찬가지로 중요한 또 다른 데이터 유형이 있습니다. Resource(리소스)입니다.
 - 노드는 스프라이트 그리기, 3D 모델, 물리 시뮬레이션, 사용자 인터페이스 정렬 등의 기능을 제공합니다. 리소스는 데이터 컨테이너입니다.
   노드는 스스로 아무것도 하지 않습니다. 대신 노드는 리소스에 포함된 데이터를 사용합니다.
 - Godot가 디스크에서 저장하거나 로드하는 모든 것은 리소스입니다. 장면(.tscn 또는 .scn 파일), 이미지, 스크립트...
   다음은 텍스처, 스크립트, 메시, 애니메이션, AudioStream, Font, Translation 과 같은 몇 가지 리소스 예제입니다.
 - 엔진이 디스크에서 리소스를 로드할 때 한 번만 로드합니다. 해당 리소스의 복사본이 이미 메모리에 있는 경우 리소스를 다시 로드하려고 하면 매번 동일한 복사본이 반환됩니다. 리소스에는 데이터만 포함되어 있으므로 복제할 필요가 없습니다.
 - 노드 또는 리소스인 모든 오브젝트는 프라퍼티를 export내보낼 수 있습니다. String, integer, Vector2 등과 같은 많은 유형의 속성이 있으며 이러한 유형은 리소스가 될 수 있습니다.
   이는 노드와 리소스 모두 리소스를 속성으로 포함할 수 있음을 의미합니다.
   ![](https://docs.godotengine.org/en/3.5/_images/nodes_resources.png)

## External vs built-in
 - 리소스를 저장하는 방법에는 두 가지가 있습니다. 
 1. Scene의 External로, 디스크에 개별파일로 저장됨
 2. .tscn 또는 .scn 파일에 첨부되어 Built-in으로 저장됨

 - 좀 더 구체적으로 말하자면 스프라이트 노드의 텍스처는 다음과 같습니다.
   ![](https://docs.godotengine.org/en/3.5/_images/spriteprop.png)
 
 - 리소스 미리보기를 클릭하면 리소스의 속성을 보고 편집할 수 있습니다.
   ![](https://docs.godotengine.org/en/3.5/_images/resourcerobi.png)
 
 - path 속성은 리소스의 출처를 알려줍니다. 이 경우 robi.png라는 PNG 이미지에서 가져옵니다. 리소스가 이와 같은 파일에서 온 경우 external(외부) 리소스입니다.
   path를 지우거나 이 경로가 비어 있으면 내장 리소스가 됩니다.
 - 내장 리소스와 외부 리소스 간의 전환은 Scene을 저장할 때 발생합니다. 위의 예에서 "res://robi.png" 경로를 지우고 저장하면 Godot는 이미지를 .tscn 장면 파일 안에 저장합니다.
 - 참고 : 빌트인 리소스를 저장하더라도 장면을 여러 번 인스턴스화하면 엔진은 하나의 복사본만 로드합니다.
 
## 코드에서 리소스 불러오기
 - 코드에서 리소스를 로드하는 방법에는 두 가지가 있습니다. 첫째, 언제든지 load() 함수를 사용할 수 있습니다.
   ~~~
   func _ready():
        var res = load("res://robi.png") # Godot loads the Resource when it reads the line.
        get_node("sprite").texture = res
   ~~~
 - 리소스를 미리 로드할 수도 있습니다. 로드와 달리 이 함수는 디스크에서 파일을 읽고 컴파일 타임에 로드합니다. 결과적으로 변수 경로로 사전 로드를 호출할 수 없습니다. 상수 문자열을 사용해야 합니다.
   ~~~
   func _ready():
        var res = preload("res://robi.png") # Godot loads the resource at compile-time
        get_node("sprite").texture = res
   ~~~

## Lading Scene
 - 장면도 리소스이지만 문제가 있습니다. 디스크에 저장된 장면은 PackedScene 유형의 리소스입니다. Scene은 리소스 안에 압축됩니다.
 - 장면의 인스턴스를 얻으려면 PackedScene.instance() 메서드를 사용해야 합니다.
   ~~~
   func _on_shoot():
        var bullet = preload("res://bullet.tscn").instance()
        add_child(bullet)
   ~~~
 - 이 메서드는 장면의 계층 구조에 노드를 만들고 이를 구성한 다음 장면의 루트 노드를 반환합니다. 그런 다음 다른 노드의 자식으로 추가할 수 있습니다.
 - 이 접근 방식에는 몇 가지 장점이 있습니다. PackedScene.instance() 함수는 빠르기 때문에 매번 디스크에서 다시 로드하지 않고도 새로운 적, 총알, 효과 등을 생성할 수 있습니다.
   항상 그렇듯이 이미지, 메시 등은 장면 인스턴스 간에 모두 공유됩니다.
 
## 리소스 해제
 - 리소스가 더 이상 사용되지 않으면 자동으로 해제됩니다.
   대부분의 경우 리소스는 노드에 포함되어 있습니다. 노드를 해제하면 다른 노드에서 사용하지 않는 경우 엔진이 소유한 모든 리소스도 해제됩니다.

## 자신만의 리소스 만들기
 - Godot의 모든 객체와 마찬가지로 사용자는 리소스를 스크립팅할 수도 있습니다.
   리소스 스크립트는 개체 속성과 직렬화된 텍스트 또는 이진 데이터(*.tres, *.res) 간에 자유롭게 변환하는 기능을 상속합니다.
   또한 참조 유형에서 참조 계산 메모리 관리를 상속합니다.
 - 여기에는 JSON, CSV 또는 사용자 지정 TXT 파일과 같은 대체 데이터 구조에 비해 많은 뚜렷한 이점이 있습니다. 
   사용자는 이러한 애셋을 Dictionary(JSON) 또는 파싱할 File로만 가져올 수 있습니다. 리소스를 차별화하는 것은 Object, Reference, Resource 클래스 기능의 상속입니다.
 > - 상수를 정의할 수 있으므로 다른 데이터 필드나 개체의 상수는 필요하지 않습니다.
 > - 속성에 대한 setter/getter 메서드를 포함하여 메서드를 정의할 수 있습니다. 이를 통해 기본 데이터의 추상화 및 캡슐화가 가능합니다. 리소스 스크립트의 구조를 변경해야 하는 경우 리소스를 사용하는 게임도 변경할 필요가 없습니다.
 > - 신호를 정의할 수 있으므로 리소스는 관리하는 데이터의 변경 사항에 대한 응답을 트리거할 수 있습니다.
 > - 속성이 정의되어 있으므로 사용자는 데이터가 존재할 것임을 100% 알고 있습니다.
 > - 리소스 자동 직렬화 및 역직렬화는 내장된 Godot 엔진 기능입니다. 사용자는 리소스 파일의 데이터를 가져오기/내보내기 위해 사용자 지정 논리를 구현할 필요가 없습니다.
 > - 리소스는 하위 리소스를 재귀적으로 직렬화할 수도 있으므로 사용자는 훨씬 더 정교한 데이터 구조를 설계할 수 있습니다.
 > - 사용자는 리소스를 버전 관리가 쉬운 텍스트 파일(*.tres)로 저장할 수 있습니다. 게임을 내보낼 때 Godot는 리소스 파일을 바이너리 파일(*.res)로 직렬화하여 속도와 압축률을 높입니다.
 > - Godot 엔진의 인스펙터는 즉시 사용 가능한 리소스 파일을 렌더링하고 편집합니다. 따라서 사용자는 데이터를 시각화하거나 편집하기 위해 사용자 지정 논리를 구현할 필요가 없는 경우가 많습니다. 이렇게 하려면 FileSystem 도크에서 리소스 파일을 두 번 클릭하거나 Inspector에서 폴더 아이콘을 클릭하고 대화 상자에서 파일을 엽니다.
 > - 기본 리소스 외에 다른 리소스 유형을 확장할 수 있습니다.
 - Godot는 인스펙터에서 커스텀 리소스를 쉽게 생성할 수 있도록 합니다.
 1. Inspector에서 일반 리소스 개체를 만듭니다. 스크립트가 해당 유형을 확장하는 한 이것은 Resource를 파생시키는 유형일 수도 있습니다
 2. Inspector에서 script 속성을 당신의 스크립트로 설정합니다.
 - Inspector는 이제 리소스 스크립트의 custom 속성을 표시합니다. 해당 값을 편집하고 리소스를 저장하면 Inspector가 사용자 지정 속성도 직렬화합니다! 인스펙터에서 리소스를 저장하려면 인스펙터의 도구 메뉴(오른쪽 상단)를 클릭하고 "저장" 또는 "다른 이름으로 저장..."을 선택합니다.
 - 스크립트의 언어가 스크립트 클래스를 지원하면 프로세스가 간소화됩니다. 스크립트의 이름만 정의하면 Inspector의 생성 대화 상자에 추가됩니다. 이렇게 하면 생성한 리소스 개체에 스크립트가 자동으로 추가됩니다.
 - 몇 가지 예를 살펴보겠습니다.
   ~~~
   # bot_stats.gd
   extends Resource
   export(int) var health
   export(Resource) var sub_resource
   export(Array, String) var strings

   # Make sure that every parameter has a default value.
   # Otherwise, there will be problems with creating and editing
   # your resource via the inspector.
   func _init(p_health = 0, p_sub_resource = null, p_strings = []):
       health = p_health
       sub_resource = p_sub_resource
       strings = p_strings

   # bot.gd
   extends KinematicBody

   export(Resource) var stats

   func _ready():
       # Uses an implicit, duck-typed interface for any 'health'-compatible resources.
       if stats:
           print(stats.health) # Prints '10'.
   ~~~
 - 참고 : 리소스 스크립트는 Unity의 ScriptableObjects와 유사합니다. Inspector는 사용자 지정 리소스에 대한 기본 제공 지원을 제공합니다.
   그러나 원하는 경우 사용자는 자신의 제어 기반 도구 스크립트를 설계하고 EditorPlugin과 결합하여 데이터에 대한 사용자 지정 시각화 및 편집기를 만들 수도 있습니다.
   Unreal Engine 4의 DataTables 및 CurveTables도 리소스 스크립트로 쉽게 다시 만들 수 있습니다. DataTable은 문자열을 보조 사용자 지정 리소스 스크립트에 매핑하는 사전과 유사한 사용자 지정 구조체에 매핑된 문자열입니다.
   ~~~
   # bot_stats_table.gd
   extends Resource

   const BotStats = preload("bot_stats.gd")

   var data = {
       "GodotBot": BotStats.new(10), # Creates instance with 10 health.
       "DifferentBot": BotStats.new(20) # A different one with 20 health.
   }

   func _init():
       print(data)
   ~~~
 - dictionary 값을 인라인하는 대신 다음과 같이 할 수도 있습니다.
 1. 스프레드시트에서 값 테이블을 가져오고 이러한 키-값 쌍을 생성하거나...
 2. 편집기 내에서 시각화를 디자인하고 이러한 유형의 리소스를 열 때 Inspector에 추가하는 간단한 플러그인을 만듭니다.
 
 - CurveTable은 float 값의 배열 또는 Curve/Curve2D 리소스 개체에 매핑되는 것을 제외하면 동일합니다.

 - 경고 : 리소스 파일(*.tres/*.res)은 파일에서 사용하는 스크립트의 경로를 저장합니다. 로드되면 이 스크립트를 해당 유형의 확장으로 가져와서 로드합니다.
   즉, 하위 클래스, 즉 스크립트의 내부 클래스(예: GDScript에서 class 키워드 사용)를 할당하려고 하면 작동하지 않습니다. Godot는 스크립트 하위 클래스의 사용자 정의 속성을 제대로 직렬화하지 않습니다.
   아래 예에서 Godot는 노드 스크립트를 로드하고 리소스를 확장하지 않는지 확인한 다음 유형이 호환되지 않기 때문에 스크립트가 리소스 개체에 대해 로드하지 못한 것을 확인합니다.
   ~~~
   extends Node

   class MyResource:
       extends Resource
       export var value = 5

   func _ready():
       var my_res = MyResource.new()

       # This will NOT serialize the 'value' property.
       ResourceSaver.save("res://my_res.tres", my_res)
   ~~~