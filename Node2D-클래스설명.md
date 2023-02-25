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
