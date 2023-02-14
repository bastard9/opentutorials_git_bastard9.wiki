# Node2D
## 링크
 - https://docs.godotengine.org/en/stable/classes/class_node2d.html#class-node2d-property-transform
## 상속
 - CanvasItem - Node - Object
## 설명
 - 모든 2D관련 노드들이 상속하는 2D 게임객체 입니다. position, rotation, scale, Z index 가 있습니다. 
 - transform(position, rotation, scale)이 있는 2D 게임 객체입니다. 
 - 물리 객체와 스프라이트를 포함한 모든 2D 노드는 Node2D에서 상속됩니다. 
 - Node2D를 부모 노드로 사용하여 2D프로젝트에서 자식들을 이동, 크기조정, 회전할 수 있습니다. 또한 노드의 렌더링 순서를 제어합니다. 

## 프로퍼티
 - Vector2 global_position : 전역 위치( set_global_position(value), get_global_position() )
 - float global_rotation : 라디안단위 전역 회전값( set_global_rotation(value), get_global_rotation() )
 - float global_rotation_degrees : 각도단위 전역 회전값( set_global_rotation_degrees(value), get_global_rotation_degrees() )
 - Vector2 global_scale : 전역 크기( set_global_scale(value), get_global_scale() )
 - Transform2D global_transform : 전역 Transform2D ( set_global_transform(value),  get_global_transform() )
 - Vector2 position : 노드의 부모에 상대적인 위치입니다. (기본값 Vector2(0,0), set_position(value), get_position() )
 - float rotation : 노드의 부모에 상대적인 라디안단위 회전값(기본값 0.0, set_rotation(value), get_rotation() )
 - float rotation_degrees : 노드의 부모에 상대적인 각도단위 회전값(기본값 0.0, set_rotation_degrees(value), get_rotation_degrees() )
 - Vector2 scale : 노드의 크기입니다. 2D에서 음수 X 스케일은 트랜스폼 매트릭스에서 분해할 수 없습니다. 스케일이 Godot에서 변환 매트릭스로 표현되는 방식으로 인해 X축의 음수 스케일은 Y축의 음수 스케일로 변경되고 분해될 때 180도 회전합니다.(기본값은 Vector2(1,1), 
 - Transform2D transform : 로컬 Transform2D (set_transform(value), get_transform() )
 - bool z_as_relative : true인 경우 노드의 Z 인덱스는 부모의 Z인덱스에 상대적입니다. 이 노드의 Z 인덱스가 2이고, 부모의 Z인덱스가 3이면 이 노드의 유효 Z인덱스는 2+3=5가 됩니다. (기본값 true, set_z_as_relative(value), is_z_relative() )
 - int z_index : Z 인덱스. 노ㅡ가 렌더리오디는 순서를 제어합니다. Z인덱스가 더 높은 노드가 다른노드 앞에 표시됩니다. VisualServer.CANVAS_ITEM_Z_MIN 과 VisualServer.CANVAS_ITEM_Z_MAX(포함) 사이여야 합니다.-4096~4096 (기본값 0, set_z_index(value), get_z_index())
 
##  메서드
 - void apply_scale ( Vector2 ratio ) : 현재 스케일에 ratio 벡터를 곱합니다. 
 - float get_angle_to ( Vector2 point ) const : 노드와 point 사이의 각도를 라디안단위로 반환합니다. 반환된 각도의 그림은(https://raw.githubusercontent.com/godotengine/godot-docs/master/img/node2d_get_angle_to.png)
 - Transform2D get_relative_transform_to_parent ( Node parent ) const : 이 노드의 부모에 상대적인 Transform2D 를 반환합니다. 
 - void global_translate ( Vector2 offset ) : 노드의 전역 위치에 offst 벡터를 추가합니다. 
 - void look_at ( Vector2 point ) : 전역 좌표를 사용할것으로 예상된느 point를 향하도록 노드를 회전합니다. 
 - void move_local_x ( float delta, bool scaled=false ) : Node._process의 delta를 기반으로 노드의 X축에 로컬 translation을 적용합니다. scaled가 false이면 이동을 정규화합니다. 
 - void move_local_y ( float delta, bool scaled=false ) : Node._process의 delta를 기반으로 노드의 Y축에 로컬 translation을 적용합니다. scaled가 false이면 이동을 정규화합니다.
 - void rotat( float radians ) : 현재 회전에서 시작하여 라디안 단위로 노드에 회전을 적용합니다.
 - Vector2 to_global ( Vector2 local_point ) const : 제공된 local_point를 전역 위치 공간의 위치로 변환합니다. 입력값은 호출되는 Node2D에 상대적인 로컬일 것으로 예상됩니다. 예를 들어 이 방법을 자식 노드의 위치에 적용하면 자식의 위치가 전역좌표 공간으로 올바르게 변환되지만, 노드 자체의 위치에 적용하면 노드 자체의 transformation이 전역위치로 통합되므로 잘못된 결과가 제공됩니다. 
 - Vector2 to_local ( Vector2 global_point ) const : 제공된 global_point를 로컬 좌표 공간의 위치로 변환합니다. 출력값은 호출된 Node2D에 상대적인 로컬입니다. 예를 들어 자식노드의 위치를 결정하는 데는 적합하지만 , 부모에 대한 자신의 위치를 결정하는 데는 적합하지 않습니다. 
 - void translate ( Vector2 offset ) : 로컬 좌표에서 지정된 offset 만큼 노드를 이동합니다. 

# 튜토리얼 2D 커스텀 그리기
## 링크
 - https://docs.godotengine.org/en/stable/tutorials/2d/custom_drawing_in_2d.html
## 소개
 - Godot에는 스프라이트, 폴리곤, particle 및 모든 종류의 것들을 그릴 수 있는 노드가 있습니다. 대부분의 경우 이 정도면 충분합니다. 하지만 항상 그런 것은 아닙니다.
 - 그 특정한 것을 그릴 노드가 존재하지 않아 두려움, 불안, 분노로 울기 전에, 모든 2D 노드(Control 또는 Node2D 기반)가 사용자 정의 명령을 쉽게 그릴 수 있다는 것을 아는 것이 좋습니다. 하기도 정말 쉽습니다.
 - 2D 노드의 커스텀 그리기는 정말 유용합니다. 다음은 몇 가지 사용사례입니다. 
   - trails이 있는 이미지 또는 특별한 애니메이션되는 폴리곤과 같이 기존 노드가 수행할 수 없는 형태 또는 로직을 그립니다. 
   - 테스트스 보드와 같이 노드와 호환되지 않는 시각화(tetrix 예제는 커스텀 그리기 긴으을 사용하여 블록을 그립니다. 
   - 많은 숫자의 간단한 객체를 그립니다. 커스텀 그리기는 많은 수의 노드를 사용하는 오버헤드를 방지하여 메모리 사용량을 낮추고, 성능을 향상시킬 수 있습니다. 
   - 커스텀 UI 컨트롤 만들기. 사용할 수 있는 컨트롤은 많지만, 일반적이지 않은 요구사항이 있는 경우 커스텀 컨트롤이 필요할 수 있습니다. 

## Drawing
 - Control 또는 Node2D와 같은 CanvasItem 파생노드에 스크립트를 추가합니다. 그런 다음 _draw() 함수를 오버라이드 합니다. 
~~~
   extends Node2D
   func _draw():
       #Your draw commands here
       pass
~~~
 - Draw 명령은 CanvasItem 클래스 레퍼런스에 설명되어 있습니다. 많은 draw 함수가 있습니다. 
 
## Updating
 - _draw() 함수는 한 번만 호출되고, draw 명령이 캐싱되고 기억되므로 추가호출이 필요하지 않습니다. 
 - 상태가 다른것이 변경되어 다시 그리기가 필요한 경우 동일한 노드에서 CanvasItem.update()를 호출하면 새로운 _draw() 호출이 발생합니다. 
 - 여기 조금 더 복잡한 예제가 있습니다. 수정할 경우 다시 그려지는 텍스쳐 변수입니다. 
~~~
   extends Node2D

   export (Texture) var texture setget _set_texture

   func _set_texture(value):
       # 만약 texture 변수가 외부에서 수정되었다면 이 콜백이 호출됩니다. 
       texture = value  # texture는 변경됩니다. 
       update()  # 노드의 시각적 표현 업데이트

   func _draw():
       draw_texture(texture, Vector2())
~~~
 - 경우에 따라 매 프레임마다 그리는 것이 필요할 수 있습니다. 이를 위해 다음과 같이 _process() 콜백에서 _update()를 호출하면 됩니다. 
~~~
   extends Node2D

   func _draw():
       # Your draw commands here
       pass

   func _process(delta):
       update()
~~~

## 예제 : 원호 그리기
- 우리는 이제 Godot가 기능을 제공하지 않는 것을 그리기 위애 Godot 엔진의 커스텀 그리기 기능을 사용할 것입니다. 예를 들어 Godot는 전체 원을 그리는 draw_circle()함수를 제공합니다. 그러나 원의 일부를 그리는 경우는 어떻습니까? 
### Arc function
   - Arc(호)는 circle 파라미터, 즉 중심위치와 반지름을 지원하는 것으로 시작합니다. 그런다음 Arc 자체는 Arc가 시작하는 각도와 멈추는 각도로 정의합니다. 이것은 draw 함수에 제공해야 하는 4개의 인수입니다. 색상값도 제공하므로 원하는 경우 다른 색상으로 Arc를 그릴수 있습니다. 
   - 기본적으로 화면에 도형을 그리려면 하나에서 다음으로 연결된 특정수의 점들로 분해해야 합니다. 여루분이 상상할 수 있듯이 shape이 더 많는 점으로 만들어질수록 그것은 부드럽게 보일 것이지만, 처리 비용 측면에서도 더 무거울 것입니다. 
     일반적으로 Shape이 큰 경우(또는 카메라에 가까운 3D)에는 각진모양이 없도록 점을 더 많이 그려야 합니다. 반대로 모양이 작은 경우(Ehsms 카메라에 먼 3D_)에는 처리 비용을 절약하기 위해 점 수를 줄일 수 있습니다. 이를 Level of Detail(LOD)라 합니다. 
	 이 예에서는 반지름에 관계없이 고정된 수의 점을 사용합니다. 
~~~
        func draw_circle_arc(center, radius, angle_from, angle_to, color):
        var nb_points = 32
        var points_arc = PoolVector2Array()

        for i in range(nb_points + 1):
            var angle_point = deg2rad(angle_from + i * (angle_to-angle_from) / nb_points - 90)
            points_arc.push_back(center + Vector2(cos(angle_point), sin(angle_point)) * radius)

        for index_point in range(nb_points):
            draw_line(points_arc[index_point], points_arc[index_point + 1], color)
~~~
   - Shpae 을 분해해야 하는 점의 수를 기억합니까? nb_points 변수에서 이 숫자를 값 32로 고정했습니다. 그런 다음 단순히 Vector2의 배열인 빈 PoolVector2Array를 초기화합니다. 
     다음 단계는 Arc를 구성하는 이 32개 점의 실제 위치를 계산하는 것으로 구성됩니다. 이것은 첫 번째 for루프에서 수행됩니다. 위치를 계산하려는 포인트 수에 대해 반복하고 마지막 포인트를 포함하기 위해 1을 더합니다. 
	 먼저 시작각도와 끝 각도 사이에서 각 점의 각도를 결정합니다. 각 각도가 90도씩 감소하는 이유는 삼각법을 사용하여 각 각도에서 2D위치를 계산하기 때문입니다. (코사인 및 사인항목)
	 그러나 간단히 하기 위해 cos()과 sin()은 각도가 아닌 라디안을 사용합니다. 0도(0라디안)의 각도는 3시에서 시작하지만, 12시위치부터 세는것을 시작하려고 합니다. 그래서 우리는 12시부터 세는것을 시작하기 위해 각 각도를 90도씩 줄이는 것입니다. 
	 각각의 라디안으로 원에 위치한 점의 실제 위치는 Vector2(cos(angle), sin(angle))로 지정됩니다. cos() 및 sin()은 -1~1 사이의 값을 반환하므로 반지름이 1인 원에 위치합니다.)
	 반지름이 radius를 가진 원의 위치를 지정하려면 단순히 이 위치에 radius를 곱하기만 하면 됩니다. 마지막으로 원의 center 위치에 비치해야 하며 이는 Vector2D값을 추가하여 수행됩니다. 
	 마지막으로 이전에 정의한 PoolVector2Array에 점들을 삽입합니다. 
	 이제 실제로 점들을 그려야 합니다. 상상할 수 있듯이 단순히 32개의 점을 그리는 것이 아니라, 각 점 사이에 있는 모든 점을 그려야 합니다. 
	 이전 방법을 사용하여 모든 점을 직접 계산하고 하나씩 그릴 수 있습니다. 그러나 이것은 너무 복잡하고 비효율적이므로 (명시적으로 필요한경우 제외) 각 점 사이에 선을 그립니다.
     원의 반지름이 크지 않으면 한 쌍의 점 사이의 각 선의 길이는 그들을 볼 수 있을 만큼 길지 않습니다. 그런 일이 발생하면 점의 수를 늘리면 됩니다. 

### Draw the arc on the screen
   - 이제 화면에 무언가를 그리는 기능이 생겼습니다. _draw() 함수 내에서 호출할 시간입니다. 
~~~
        func _draw():
        var center = Vector2(200, 200)
        var radius = 80
        var angle_from = 75
        var angle_to = 195
        var color = Color(1.0, 0.0, 0.0)
        draw_circle_arc(center, radius, angle_from, angle_to, color)
~~~
   - ![](https://docs.godotengine.org/en/stable/_images/result_drawarc.png)
   
### Arc polygon function
   - 한 단계 더 나아가 arc로 정의된 디스크의 테두리 부분뿐만 아니라, 그 내부도 그리는 함수를 작성할 수 있습니다. 
   - 이 방법은 선 대신 다각형을 기르는 것을 제외하면 이전과 완전히 동일합니다. 
~~~
        func draw_circle_arc_poly(center, radius, angle_from, angle_to, color):
        var nb_points = 32
        var points_arc = PoolVector2Array()
        points_arc.push_back(center)
        var colors = PoolColorArray([color])

        for i in range(nb_points + 1):
            var angle_point = deg2rad(angle_from + i * (angle_to - angle_from) / nb_points - 90)
            points_arc.push_back(center + Vector2(cos(angle_point), sin(angle_point)) * radius)
        draw_polygon(points_arc, colors)
~~~
   - ![](https://docs.godotengine.org/en/stable/_images/result_drawarc_poly.png)
   
### Dynamic custom drawing 
   - 좋습니다. 이제 화면에 커스텀 내용을 그릴 수 있습니다. 그러나 이것은 정적입니다. 이 모양이 center를  중심으로 회전하도록 합시다.
     이를 위한 해결책은 angle_from 및 angle_to 갑을 시간 경과에 따라 변경하는 것입니다. 
     이 예에서는 단순히 50씩 증분합니다. 이 증분값은 일정하게 유지되어야 합니다. 그렇지 않으면 회전속도가 그에 따라 변경됩니다. 	 
     먼저 스크립트 상단에서 angle_from 및 angle_to 변수를 전역 변수로 만들어야 합니다. 또는 다른 노드에 저장하고 get_node를 사용하여 액세스하게 할 수도 있습니다. 
~~~
     extends Node2D

     var rotation_angle = 50
     var angle_from = 75
     var angle_to = 195
~~~
   - _process(delta) 함수에서 이 값을 변경합니다. 
     또한 여기에서 angle_from 및 angle_to 값을 증가시킵니다. 그러나 0~360 사이로 결과값을 wrap() 하는것을 잊지 말아야 합니다. 즉 각도가 361도이면 실제로는 1도입니다. 
	 이 값을 감싸지 않으면 스크립트는 올바르게 작동하지만, 각도 값은 Godot가 관리할 수 있는 최대정수값(2^31-1)에 도달할때까지 시간이 지남에 따라 점점 커집니다. 이런 일이 발생하면 Godot가 충돌하거나 예기치 않은 동작을 일으킬 수 있습니다. 
	 마지막으로 _draw()를 자동으로 호출하도록 update() 함수를 호출하는 것을 잊지 말아야 합니다. 이렇게 하면 프레임을 새로 고칠 시기를 제어할 수 있습니다. 
~~~
        func _process(delta):
        angle_from += rotation_angle
        angle_to += rotation_angle

        # We only wrap angles when both of them are bigger than 360.
        if angle_from > 360 and angle_to > 360:
            angle_from = wrapf(angle_from, 0, 360)
            angle_to = wrapf(angle_to, 0, 360)
        update()
~~~
   - 또한 다음 변수를 사용하도록 _draw()함수를 수정하는 것을 잊지 마십시오.
~~~
        func _draw():
        var center = Vector2(200, 200)
        var radius = 80
        var color = Color(1.0, 0.0, 0.0)

        draw_circle_arc( center, radius, angle_from, angle_to, color )
~~~
   - 실행합시다. 작동하지만, Arc가 미친듯이 빠르게 회전하고 있습니다. 뭐가 문제일까요?
     그 이유는 GPU가 실제로 가능한 한 빨리 프레임을 표시하기 때문입니다. speed로 그리기를 정규화해야 합니다. 이를 달성하려면 _process()함수의 delta 파라미터를 사용해야 합니다. 
	 delta는 마지막으로 렌더링된 두 프레임 사이에 경과된 시간을 포함합니다.  일반적으로 작기 때문에 (약 0.0003초 이지만 하드웨어에 따라 다름) delta를 사용하여 그리기를 제어하면 프로그램이 모든 하드웨에어세 동일한 속도로 실행됩니다. 
	 우리의 경우에는 단순히 rotation_angle 변수에 _process() 함수의 deltat를 곱하기만 하면 됩니다. 이렇게 하면 렌더링 속도에 직접적으로 의존하는 훨씬 작은 값으로 2개의 각도가 증가합니다. 
~~~
        func _process(delta):
        angle_from += rotation_angle * delta
        angle_to += rotation_angle * delta

        # We only wrap angles when both of them are bigger than 360.
        if angle_from > 360 and angle_to > 360:
            angle_from = wrapf(angle_from, 0, 360)
            angle_to = wrapf(angle_to, 0, 360)
        update()
~~~
   - 다시 실행합시다. 이번에는 회전이 제대로 표시됩니다. 
   
### Anitialiasd drawing
   Godot는 안티앨리어싱을 활성화하기 위해 draw_line()에 파라미터를 제공하지만 모든 상황(예:모바일/웹 플랫폼 또는 HDR이 활성화된 경우)에서 안정적으로 작동하지 않습니다. 
   draw_polygon()에서는 사용할 수 있는 안티앨리어싱 매개변수가 없습니다. 
   이 문제를 해결하려면 Antialiased Line2D 애드온(Antialiased Polygon2D 그리기도 지원함)을 설치하고 사용하십시오 (링크 : https://github.com/godot-extended-libraries/godot-antialiased-line2d)
   이 애드온은 저수준 _draw() 함수가 아닌 고수준 노드에 의존합니다. 
   
## Tools
 - 에디터에서 노드를 실행하는 동안 자신의 노드를 그리는 것이 필요할 수도 있습니다. 이는 일부기능 또는 동작의 미리보기 또는 시각화로 사용할 수 있습니다. 
   자세한 내용은 에디터에서 코드 실행을 참조하세요 (링크 : https://docs.godotengine.org/en/stable/tutorials/plugins/running_code_in_the_editor.html#doc-running-code-in-the-editor)