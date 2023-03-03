튜토리얼 2D ~1~ Canvas layers
# 링크
 - https://docs.godotengine.org/en/3.5/tutorials/2d/canvas_layers.html
# Viewport 와 CanvasItem
 - CanvasItem 은 Node2D 또는 Control과 같은 일반 2D 노드인 모든 2D 노드의 기반노드입니다. 
   Node2D, Control 둘다 CanvasItem 에서 상속합니다. 캔버스아이템들을 트리에 정렬할 수 있습니다. 
   각 캔버스아이템은 부모의 변환(transform)을 상속합니다. 부모가 이동하면 자식도 이동합니다. 
 - CanvasItem 노드 및 이 노드에서 상속되는 노드들은, (노드들을 표시하는) Viewport의 직접/간접 자식입니다. 
 - Viewport 에는 Viewport.canvas_transform 프라퍼티가 있어서, 포함된 CanvasItem 계층구조에 커스텀한 Transform2D 변환을 적용할 수 있습니다. 
   Camera2D 와 같은 노드는 변환(transform)을 변경하여 작동합니다. 
 - 스크롤과 같은 효과를 얻으려면, Viewport.canvas_transform 프라퍼티를 조작하는 것이 루트 캔버스아이템과 함께 전체 Scene을 이동하는 것보다 더 효율적입니다. 
 - 하지만 일반적으로, 우리는 게임이나, 앱의 모든것이 Viewport.canvas_transform 의 대상이 되는것을 원하지 않습니다.  예를 들어
 > - Parallax Backgrounds : 스테이지의 나머지 부분보다 느리게 움직이는 배경
 > - UI : 게임세계에 대한 우리의 관점에서 보여지는 HUD 또는 UI를 생각해 보십시오. 우리는 생명카운터, 점수표시, 및 기타요소가 게임세계에서 시점이 변경될때라도 화면상의 위치를 유지하기를 원합니다. 
 > - Transitions : 전환(페이드, 블렌드)에 사용되는 시각효과가 고정된 화면위치에 남아있기를 원할 수 있습니다. 
 
 - 단일 SceneTree에서 이렇나 문제를 어떻게 해결할 수 있을까요?

# CanvasLayers
 - 답은 CanvasLayer로 모든 자식 및 손자에 대해 별도의 2D 렌더링 레이어를 추가하는 노드입니다. 
   Viewport의 자식은 기본적으로 layer 0에서 그리는 반면 CanvasLayer는 임의의 숫자 layer에서 그립니다. 
   숫자가 큰 레이어가 숫자가 작은 레이어 위에 그려집니다. CanvasLayer에는 자체 transform(변환)도 있으며 다른 레이어의 transform에 의존하지 않습니다. 
   이를 통해 게임세계의 시점에 변경되는 동안 UI가 스크린공간에 고정될 수 있습니다. 
 - 이에 대한 예는 parallax background(시차배경)을 만드는 것입니다. 레이어 -1에서 CanvasLayer로 이 작업을 수행할 수 있습니다. 
   점수, 생명, 일시정지 버튼이 있는 화면역시 layer 1 에서 생성할 수 있습니다. 
 - 다음은 어떻게 보이는지에 대한 다이어그램입니다. 
   ![](https://docs.godotengine.org/en/3.5/_images/canvaslayers.png)
 - CanvasLayer 는 트리순서와 무관하며, layer 숫자에만 의존하므로 필요할 때 인스턴스화할 수 있습니다. 
 - 참고 : CanvasLayers는 노드의 그리기 순서를 제어하는 데 필요하지 않습니다. 노드가 다른 노드 앞 또는 뒤에 올바르게 그려지도록 하는 표준 방법은 Scene panel에서 노드의 순서를 조작하는 것입니다. 
   Scene Panel에서 최상위 노드는 뷰포트에서 제일뒤에 그려집니다. 2D 노드에는 그리기 순서를 제어하는 프로퍼티도 있습니다.(Node2D.z_index참고)