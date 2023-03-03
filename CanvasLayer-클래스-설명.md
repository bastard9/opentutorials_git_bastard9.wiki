CanvasLayer 클래스 설명
# 상속
 - Node < Object
# 자식
 - ParallaxBackgound

# 설명
 - 캔버스 그리기 레이어
 - CanvasLayer 의 직접/간접 자식인 CanvasItem 노드들은 해당 레이어에 그려집니다. 
 - layer는 그리기 순서를 정의하는 숫자 인덱스입니다. 
 - 기본 2D Scene은 인덱스 0으로 렌더링되므로, 인덱스가 -1인 CanvasLayer가 아래에 그려지고, 인덱스 1인 CanvasLayer 가 위에 그려집니다. 
   이는 HUD(레이어 1이상) 또는 배경(레이어-1이상)에 매우 유용합니다.
# 튜토리얼
 - Canvas layers(https://docs.godotengine.org/en/3.5/tutorials/2d/canvas_layers.html)
 - Viewport and canvas transforms(https://docs.godotengine.org/en/3.5/tutorials/2d/2d_transforms.html)

# 프라퍼티들
 - Node custom_viewport : CanvasLayer에 할당된 커스텀 뷰포트 노드입니다. null인 경우 대신 기본 뷰포트를 사용합니다. 
 - bool follow_viewport_enable : 활성화된 경우, CanvasLayer는 Viewport의 transform을 사용하므로 screen의 위치에 고정되지 ㅇ낳고 카메라가 움직일 때 이동합니다. follow_viewport_scale과 함께 의사 3D효과에 사용될 수 있습니다.(기본값 false)
 - float follow_viewport_scale : follow_viewport_enable을 사용할때 레이어를 스케일링합니다. foreground 에서 움직이는 레이어는 스케일을 크게하고 background에서 움직이는 레이어는 스케일을 작게해야합니다(기본값 1.0)
 - int layer : 그리기 순서에 대한 layer 인덱스입니다. 낮은 값이 먼저 그려집니다. (기본값 1) 
 - Vector2 offset : 레이어의 기본 오프셋입니다( 기본값 0,0)
 - float rotation : 라디안 단위 레이어 회전입니다. (기본값 0.0)
 - float rotation_degrees : 각도단위 레이어회전입니다.(기본값 0.0)
 - Vector2 Scale : 레이어의 스케일입니다. (기본값 1,1)
 - Transform2D transform : 레이어의 변환입니다(기본값 1,0,0,1,0,0)
 - bool visible : false 인 경우, 이 CanvasLayer 아래의 모든 CanvasItem 이 숨겨집니다. CanvasItem.visible과 달리 CanvasLayer의 가시성은 기본레이어로 전파되지 않습니다. (기본값 true)
 
# 메서드들
 - RID get_Canvas() const : 이 레이어에서 사용하는 캔버스의 RID를 반환합니다. 
 - void hide() : 이 CanvasLayer 아래의 모든 CanvasItem을 숨깁니다. 이는 visible을 false로 설정하는 것과 같습니다. 
 - void show() : 이 CanvasLayer 아래의 모든 CanvasItem을 표시합니다. 이는 visible을 true로 설정하는 것과 같습니다. 
 
# 시그널들
 - visibility_changed ( ) : 레이어의 가시성이 변경될 때 발생합니다. visible 프라퍼티 참고