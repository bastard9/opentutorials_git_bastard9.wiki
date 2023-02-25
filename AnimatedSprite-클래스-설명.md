AnimatedSprite 클래스 설명
# 링크
 - https://docs.godotengine.org/en/stable/classes/class_animatedsprite.html
# 상속
 - Node2D < CanvasItem < Node < Object
# 설명
 - 애니메이션을 재생할 프레임으로 여러 텍스쳐를 포함하는 스프라이트 노드입니다. 
 - AnimatedSprite 는 여러 텍스쳐를 애니메이션 프레임으로 전달하는 점을 제외함녀 Sprite 노드와 유사합니다. 
   애니메이션은 스프라이트에 대한 애니메이션 프레임을 제공하기 위해 이미지 파일 (또는 해당파일이 포함된 폴더)을 가져올 수 있는 SpriteFrames 리소스를 사용하여 생성됩니다. 
   SpriteFrames 리소스는 SpriteFrames 하단 패널을 통해 편집기에서 구성할 수 있습니다. 
 - 참고 _normal 또는 _specular 접미사가 있는 추가 SpriteFrames 리소스를 생성하여 노말 또는 스페큘러(광택) 맵의 세트를 연결할 수 있습니다. 
   예를 들어 3개의 SpriteFrames 리소스 run, run_normal, run_specular 가 있으면 실행 애니메이션이 노말과 스페큘러 맵을 사용합니다. 
   
# 프라퍼티 
 - String animation : 프레임 리소스의 현재 애니메이션입니다. 이 값이 변경되면 frame 카운터가 재설정됩니다.  (기본값 "default)
 - bool centered : true인 경우 텍스쳐가 중앙에 배치됩니다. (기본값 true) 
 - bool flip_h : true인 경우 텍스쳐가 수평으로 뒤집힙니다( 기본값 false)
 - bool flip_v : true인 경우 텍스쳐가 수직으로 뒤집힙니다 (기본값 false)
 - int frame : 표시된 애니메이션 프레임의 인덱스입니다 (기본값 0)
 - SpriteFrames frames : 애니메이션이 포함된 SpriteFrames 리소스입니다. SpriteFrames 리소스의 상태를 로드, 편집, 지우기, 유니크하게 만들기, 저장하기 옵션을 허용합니다. 
 - Vector2 offset : 텍스쳐의 드로잉 오프셋입니다. 
 - bool playing : true인 경우 애니메이션이 현재 재생 중입니다.  (기본값 false)
 - float speed_scale : 애니메이션 속도에 이 값을 곱합니다. (기본값 1.0)
 
# 메서드
 - void play ( String anim="", bool backwards=false ) : anim 이라는 애니메이션을 재생합니다. anim이 제공되지 않으면 현재 애니메이션이 재생됩니다. backwards가 true이면 역으로 재생됩니다. 
 - void stop() 현재 애니메이션을 중지합니다( frame 카운터를 재설정하지 않음)

# 시그널
 - animation_finished ( ) : 애니메이션이 완료되면 발생합니다(마지막 프레임 재생시). 애니메이션이 루프되는 경우, 마지막 프레임이 그려질때마다 이 시그널이 방출됩니다. 
 - frame_changed ( ) : frame 프라퍼티가 변경될 때마다 발생합니다. 

