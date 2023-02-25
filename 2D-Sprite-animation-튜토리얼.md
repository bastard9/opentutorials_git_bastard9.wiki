2D Sprite animation 튜토리얼

# 링크
 - https://docs.godotengine.org/en/stable/tutorials/2d/2d_sprite_animation.html

# 소개
 - 이 튜토리얼에서는 AnimatedSprite 클래스와 AnimationPlayer 를 사용하여 2D 애니메이션 캐릭터를 만드는 방법을 배웁니다. 
   일반적으로 애니메이션 캐릭터를 생성하거나 다운로드하면 두 가지 방법 중 하나로 제공됩니다. (개별 이미지 또는 모든 애니메이션 프레임을 포함하는 단일 스프라이트 시트)
   Godot 에서는 AnimatedSprite 클래스로 둘다 애니메이션화 할 수 있습니다. 
 - 먼저 AnimatedSprite 를 사용하여 개별 이미지 모음에 애니메이션을 적용합니다. 그런 다음 이 클래스를 사용하여 스프라이트 시트를 애니메이션화합니다. 
   마지막으로 AnimationPlayer와 Sprite의 Animation 프라퍼티를 사용하여 스프라이트 시트를 애니메이션화하는 또 다른 방법을 배웁니다. 
 - 참고 : 다음예제에 대한 아트 https://opengameart.org/users/ansimuz 와 https://opengameart.org/users/tgfcoder

# AnimatedSprite 로 개별 이미지
 - 이 시나리오에서는 각 이미지에 캐릭터의 애니메이션 프레임중 하나가 포함된 이미지 모음이 있습니다. 이 예에서는 다음 애니메이션을 사용합니다. 
   ![](https://docs.godotengine.org/en/stable/_images/2d_animation_run_preview.gif)
   
 - 여기에서 이미지를 다운로드 할 수 있습니다.  (https://docs.godotengine.org/en/stable/_downloads/8bf979dd497cbe4450a6295fea32df17/run_animation.zip)
 - 이미지의 압출을 풀고 프로젝트 폴더에 넣습니다. 다음 노드처럼 씬트리를 설정합니다. 
   ![](https://docs.godotengine.org/en/stable/_images/2d_animation_tree1.png)
 - 루트노드는 Area2D 또는 RigidBody2D 일 수도 있습니다. 애니메이션은 동일하게 만들어집니다. 애니메이션이 완료되면 CollisionShape2D에 shpae(모양)을 할당할 수 있습니다. 
   자세한 내용은 Physics introduction 튜토리얼 을 참고하세요 
   이제 AnimatedSprite를 선택하고 SpriteFrames 프라퍼티에서 "New SpriteFrames"를 선택합니다. 
   ![](https://docs.godotengine.org/en/stable/_images/2d_animation_new_spriteframes.png)
   
 - 새로운 SpriteFrames 리소스를 클릭하면 에디터 창 하단에 새로운 패널이 표시됩니다. 
   ![](https://docs.godotengine.org/en/stable/_images/2d_animation_spriteframes.png)
 - 왼쪽의 FileSystem 독에서 8개의 개별 이미지를 SpriteFrames 패널의 중앙 부분으로 드래그합니다. 왼쪽에서 애니메이션 이름을 "default" 에서 "run" 으로 변경합니다. 
   ![](https://docs.godotengine.org/en/stable/_images/2d_animation_spriteframes_done.png)
   
 - Inspector로 돌아가 Playing 프라퍼티의 상자를 선택합니다. 이제 뷰포트에서 애니메이션이 재생되는 것을 볼 수 있습니다. 
   그러나 약간 느립니다. 이 문제를 해결하려면 SpriteFrames 패널에서 속도(FPS) 설정을 10으로 변경합니다. 
 - "New Animation" 버튼을 클릭하고 추가 이미지를 추가하여 애니메이션을 추가할 수 있습니다. 

## 애니메이션 제어
 - 애니메이션이 완료되면  play() 및 stop() 메서드를 사용하여 코드를 통해 애니메이션을 제어할 수 있습니다. 
   다음은 오른쪽 화살표 키를 누르고 있는 동안 애니메이션을 재생하고 키를 놓으면 중지하는 간단한 예입니다. 
   ~~~
   extends KinematicBody2D

   onready var _animated_sprite = $AnimatedSprite

   func _process(_delta):
       if Input.is_action_pressed("ui_right"):
           _animated_sprite.play("run")
       else:
           _animated_sprite.stop()
   ~~~
   
# AnimatedSprite 가 있는 스프라이트 시트
 - 또한 AnimatedSprite 클래스를 사용하여 스프라이트 시트에서 쉽게 애니메이션을 만들 수 있습니다. 이 공개 도메인 스프라이트 시트를 사용합니다. 
   ![](https://docs.godotengine.org/en/stable/_images/2d_animation_frog_spritesheet.png)
 - 이미지를 마우스 우클릭으로 다른 이름으로 이미지 저장 을 선택하여 다운로드한 다음 이미지를 프로젝트 폴더에 복사합니다. 
 - 이전에 개별 이미지를 사용할 때와 동일한 방식으로 씬트리를 설정합니다. AnimatedSprite를 선택하고 해당 SpriteFrames 프라퍼티에서 "New SpriteFrames" 를 선택합니다. 
 - 새로운 SpriteFrames 리소스를 클릭합니다. 이번에는 아래쪽 패널이 나타나면 "Add Frames form a Sprite Sheet" 버튼을 서택합니다. 
   ![](https://docs.godotengine.org/en/stable/_images/2d_animation_add_from_spritesheet.png)
 - 파일을 열라는 메시지가 표시됩니다. 스프라이트 시트를 선택합니다. 
 - 새 창이 열리고 스프라이트 시트가 표시됩니다. 가장 먼저 해야 할 일은 스프라이트 시트의 세로 및 가로 이미지 수를 변경하는 것입니다. 이 스프라이트 시트에는 가로4/새로2 개의 이미지가 있습니다. 
   ![](https://docs.godotengine.org/en/stable/_images/2d_animation_spritesheet_select_rows.png)
 - 다음으로 스프라이트 시트에서 애니메이션에 포함할 프레임을 선택합니다. 상위 4개를 선택한 다음 하단에 "Add 4 Frames" 버튼을 클릭하여 애니메이션을 만듭니다. 
   ![](https://docs.godotengine.org/en/stable/_images/2d_animation_spritesheet_selectframes.png)
 - 이제 하단 패널의 애니메이션 목록 아래에 애니메이션이 표시됩니다. 애니메이션의 이름을 jump로 변경하려면 default를 더블클릭합니다. 
   ![](https://docs.godotengine.org/en/stable/_images/2d_animation_spritesheet_animation.png)
 - 마지막으로 인스펙터에서 AnimatedSprite 의 Playing 프라퍼티를 체크하여 개구리가 점프하는 것을 확인합니다. 
   ![](https://docs.godotengine.org/en/stable/_images/2d_animation_play_spritesheet_animation.png)
   
# AnimationPlayer 로 스프라이트 시트
 - 스프라이트 시트를 사용할 때 애니메이션을 적용할 수 있는 또 다른 방법은 표준 Sprite 노드를 사용하여 텍스쳐를 표시한 다음 AnimationPlayer를 사용하여 텍스쳐 간의 변경사항을 애니메이션하는 것입니다. 
 - 6개의 애니메이션 프레임이 포함된 이 스프라이트시트를 고려해보자. 
   ![](https://docs.godotengine.org/en/stable/_images/2d_animation_player-run.png)
 - 이미지를 마우스 우클릭으로 "다른 이름으로 이미지 저장"을 선택하여 다운로드한 다음 이미지를 프로젝트 폴더에 복사합니다. 
 - 우리의 목표는 이러한 이미지를 루프를 돌면서 차례로 표시하는 것입니다. 씬트리를 설정하는 것으로 시작합니다. 
   ![](https://docs.godotengine.org/en/stable/_images/2d_animation_tree2.png)
 - 참고 : 루트노드는 Area2D 또는 RigidBody2D일 수도 있습니다. 애니메이션은 여전히 같은 방식으로 만들어집니다. 애니메이션이 완료되면 CollisionShape2D에 모양을 할당할 수 있습니다. 
   자세한 내용은 Physics introduction 튜토리얼 을 참고하세요 
 - 스프라이트시트를 Sprite 의 Texture 프라퍼티로 드래그하면 전체 시트가 화면에 표시되는 것을 볼 수 있습니다. 
   개별 프레임으로 분할하려면 Inspector에서 Animation 섹션을 확장하고, Hframes를 6 으로 설정합니다. Hframes 및 Vframes 는 스프라이트 시트의 수평 및 수직 프레임 수 입니다. 
   ![](https://docs.godotengine.org/en/stable/_images/2d_animation_setframes.png)
 - 이제 Frame 프라퍼티의 값을 변경해 보십시오. 범위가 0~5까지이고 Sprite에 의해 표시되는 이미지가 그에 따라 변경되는 것을 볼 수 있습니다. 이 프라퍼티를 애니메이션화 할 것입니다. 
 - AnimationPlayer 를 선택하고 Animation 버튼을 클릭하고 "New"를 클릭합니다. 새 애니메이션의 이름을 "walk"로 지정합니다. 애니메이션 길이를 0.6으로 설정하고 "Loop" 버튼을 클릭하면 애니메이션이 반복됩니다. 
   ![](https://docs.godotengine.org/en/stable/_images/2d_animation_new_animation.png)
 - 이제 Sprite 노드를 선택하고 열쇠 아이콘을 클릭하여 새로운 트랙을 추가합니다. 
   ![](https://docs.godotengine.org/en/stable/_images/2d_animation_new_track.png)
 - 0에서 5까지의 모든 프레임이 있을때까지 타임라인에 각 지점마다(기본적으로 0.1초) 프레임을 계속 추가합니다.실제로 애니메이션 트랙에 프레임이 나타나는 것을 볼 수 있습니다. 
   어떻게 보이는지 보려면 애니메이션에서 "Play" 를 누르십시오. 
   ![](https://docs.godotengine.org/en/stable/_images/2d_animation_running.gif)

## AnimationPlayer 로 애니메이션 제어하기
 - AnimatedSprite와 마찬가지로 play() 및 stop() 메서드를 사용하여 코드를 통해 애니메이션을 제어할 수 있습니다. 이번에도 오른쪽 화살표 키를 누르고 있는 동안 애니메이션을 재생하고 키를 놓으면 중지하는 예제입니다. 
   ~~~
   extends KinematicBody2D

   onready var _animation_player = $AnimationPlayer

   func _process(_delta):
       if Input.is_action_pressed("ui_right"):
           _animation_player.play("walk")
       else:
           _animation_player.stop()
   ~~~
 - 참고 : 한 번에 애니메이션과 별도의 프로퍼티를 동시에 업데이트 하는 경우(예를 들어 플랫포머 게임에서 캐릭터가 "turning" 애니메이션을 시작하는 동안 캐릭터가 회전할 때, 스프라이트의 h_flip/v_flip 프라퍼티를 업데이트 할 수 있습니다. )
   play()는 즉시 적용되지 않는다는 것이 중요합니다. 대신 다음에 애니메이션 플레이어를 처리할 때 적용됩니다. 이 경우 다음 프레임에 표시되어 속성 변경이 적용되었지만 애니메이션은 적용되지 않은 '글리치' 프레임이 발생할 수 있습니다.
   이 문제가 발생하면 play()를 호출한 후에 advance(0)를 호출하여 애니메이션을 즉시 업데이트할 수 있습니다.

# 요약
 - 이 예제는 2D 애니메이션을 위해 godot에서 사용할 수 있는 2개의 클래스를 보여줍니다. 
   AnimationPlayer는 AnimatedSprite 보다 조금 더 복잡하지만, position 이나 scale 같은 다른 프라퍼티에 애니메이션을 적용할 수 있는 추가 기능을 제공합니다. 
   AnimationPlayer 클래스는 AnimatedSprite 와 함꼐 사용할 수도 있습니다. 필요에 가장 적합한 것이 무엇인지 실험해 보세요. 
   
 