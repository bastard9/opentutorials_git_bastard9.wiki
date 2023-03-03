Tutorial 2D ~2~ Viewport and canvas transforms

# 링크
 - https://docs.godotengine.org/en/3.5/tutorials/2d/2d_transforms.html
 
# 소개 
 - 이 문서는 로컬에서 컨텐츠를 그리는 순간부터 화면에 그려질 때까지 노드에 대해 진행되는 2D 변환(transform)에 대한 개요입니다. 이 개요에서는 엔진의 매우 낮은 수준의 세부사항에 대해 설명합니다. 

# Canvas transform
 - 이전 튜토리얼에서 언급했듯이 CanvasLayer, 모든 CanvasItem 노드(Node2D와 Control은 여기에서상속됨)는 CanvasLayer 에 상주합니다. 
   모든 CanvasLayer 에는 Transfrom2D 로 액세스 할 수 있는 변환(translation, rotation, scale, 등)이 있습니다. 
 - 또한 이전 튜토리얼에서 다뤘듯이, 노드들은 내장된 캔버스에 기본 layer 0에 그려집니다. 다른 layer에 노드를 배치하려면 CanvasLayer 노드를 사용할 수 있습니다. 

# Global canvas transform
 - Viewport 에는 Global Canvas transform(전역 캔버스 변환, Transform2D타입) 이 있습니다. 이것은 마스터 변환이며, 모든 개별 캔버스 레이어 변환에 영향을 줍니다. 
   일반적으로 이 변환은 많이 사용되지 않지만, Goddot 에디터에서 CanvasItem Editor 에서 사용됩니다. 

# Stretch transform
 - 마지막으로 Viewport에는 스크린을 리사이징 하거나 stretch(늘일)할때 사용되는 Stretch transform 이 있습니다. 이 변환은 내부적으로 사용되지만,( Tutorial Rendering 의 Multiple resolutions 에서 말한것처럼)
   각 Viewport 에서 수동으로 설정할 수도 있습니다. 
 - MainLoop._input_event() 콜백에서 수신된 인풋이벤트는 이 transform(변환)이 이미 곱해져 있지만, 그 위이 다른 변환은 제외되어 있습니다. 
   InputEvent 좌표를 로컬 CanvasItem 좌표로 변환하기 위해서, 편의상의 CanvasItem.make_input_local() 함수가 추가되었습니다. 
 
# Transform 순서
 - CanvasItem 로컬 프라퍼티의 좌표가 실제 스크린 좌표가 되려면 다음 transform 체인을 적용해야 합니다. 
   ![](https://docs.godotengine.org/en/3.5/_images/viewport_transforms2.png)
   
# Transform 함수들
 - 다음 함수들을 사용하여 각각의 변환을 얻을 수 있습니다. 
 > - CanvasItem : CanvasItem.get_global_transform()
 > - CanvasLayer : CanvasItem.get_canvas_transform()
 > - CanvasLayer + GlobalCanvas + Stretch : CanvasItem.get_viewport_transform()
 
 - 마지막으로 CanvasItem 로컬 좌표를 screen 좌표로 변환하려면 다음 순서로 곱하면 됩니다. 
   ~~~
   var screen_coord = get_viewport_transform() * (get_global_transform() * local_pos)
   ~~~
 - 그러나 일반적으로 screen 좌표로 작업하는 것은 바람직하지 않습니다. 권장되는 접근 방식은 자동 스크린 해상도 조정이 제대로 작동하도록 Canvas 좌표(CanvasItem.get_global_transform() 에서 간단하게 작업하는 것입니다.)
 
# Feeding custom input events(커스텀 입력 이벤트 공급)
 - SceneTree 에 커스텀 인풋 이벤트를 제공하는 것이 종종 바람직합니다. 위의 지식으로 이를 올바르게 수행하려면 다음과 같은 방법으로 수행해야 합니다. 
   ~~~
   var local_pos = Vector2(10, 20) # local to Control/Node2D
   var ie = InputEventMouseButton.new()
   ie.button_index = BUTTON_LEFT
   ie.position = get_viewport_transform() * (get_global_transform() * local_pos)
   get_tree().input_event(ie)
   ~~~