[MoleGame 분석]
# 게임내용 
 - 게임은 일반적인 두더지 자기 게임이다. 가로 3 세로 3의 구멍이 존재하며 해당 구멍에서 두더지가 나오면 마우스로 클릭시 점수를 획득하는 게임이다.
 - 두더지를 못 잡을시 체력이 깍이며 모든 체력이 다 깍이면 제일 처음 시작 UI로 돌아오는 구조이다. 
# Scene 구성
 - Scene은 2개로 이루어져 있다. 
 - game_scene.scn : 실제 메인 scene이며 2중레이어로 되어 있다. 
   상단레이어는 Panel 로 덮여있고 내부적으로 Start버튼을 가지고 있다. 게임을 시작하면 해당 레이어가 시작하며 시작버튼을 누르면 Panel이 감춰지며 게임이 시작된다. 
   하단레이어는 실제 게임화면이며 9개의 두더지 구멍이 있고, 해당 구멍 아래에 mole_sprite.scn 두더지 Scene이 9개가 자리하고 있다. 게임 시작이 되면 랜덤하게 9개의 구멍에서 두더지 Scene이 나오는 구조이다. 
 - mole_sprite.scn : 위아래로 왔다갔다 하는 두더지 객체이다. 
   다음과 같은 구조로 되어있다. 
   mole : AnimatedSprite
    ㄴ Area2D
	| ㄴ CollisionShape2D
	ㄴ anim : AnimationPlayer 

# mole_sprite 스크립트 구성
 - _ready 함수
   ~~~
   func _ready():
       # 사용자 시그널 "hit on one mole" 과 "missingone mole" 을 정의함. 그러나 이것은 signal 변수를 통해서도 가능하지 않을까?
	   add_user_signal("hit on one mole",[TYPE_OBJECT])
	   add_user_signal("missing one mole",[TYPE_OBJECT])	
	
	   # 최초 위치를 original에 저장. 이동할 위치를 to에 저장(original 보다 위로 60픽셀 이동)
	   original=position
	   to=Vector2(original.x,original.y-60)	
	 
	   # _input 프로세스를 받도록 활성화. 그러나 _input 만 오버라이드 해도 이 값이 자동으로 활성화 된다. 
	   set_process_input(true)	
	
	   # 프로퍼티를 2개의 값 사이로 보간하는 클래스 생성후 자식으로 등록. Tween.start() 전후로 변경시킬 값을 등록시켜야 한다. 
	   tween=Tween.new()
	   add_child(tween)
	   tween.start()
   ~~~
   
 - gamestart 함수
   ~~~
   # 메인 scene(game_scene.scn) 에서 start UI를 클릭시 호출되는 함수. 시작위치를 original로 돌리는 등의 초기화를 한다. 
   func gamestart():
	   live=0
	   status=0
	   position=original
	   tween.start()	
   ~~~
   
 - gameover() 함수 : 메인 scene(game_scene.scn) 에서 플레이어의 체력이 0이 되면 호출되는 함수. tween을 멈춘다. 
   ~~~
   func gameover():
	   tween.stop_all()
   ~~~
   
 - mouse_entered() 와 mouse_exited() 시그널 콜백 함수
   ~~~
   # 자식인 Area2D 에 마우스가 들어오면 mouse_in 을 true로 설정
   func _on_Area2D_mouse_entered():
	   mouse_in = true

   # 자식인 Area2D 에 마우스가 나가면 mouse_in 을 false로 설정
   func _on_Area2D_mouse_exited():
	   mouse_in = false	
   ~~~
   
 - _input(InputEvent e) 함수
   ~~~
   # 입력이 마우스버튼이라면 onClick() 함수 호출(마우스 좌우 클릭)
   func _input(e):
	   if mouse_in && (e is InputEventMouseButton):
		   onClick()
   
   # 두더지 컬리젼이 클릭됐을때 호출되는 함수이다. 이미 살아있지 않다면(live==0) 리턴하고 살아있다면 live=0으로 설정하고 두더지 die애니와 원래위치로 되돌린다. 
   func onClick():	
	   if live==0:
		   return	
	   live=0
	   
	   # 기존에 있던 모든 트윈애니메이션을 중지한다. 0.5초 뒤에 comIn() 함수를 호출한다.
	   tween.remove_all()
	   tween.interpolate_callback(self, 0.5,"comIn")
	   tween.start()	
	   
	   # AnimationPlayer 에서 "die" 애니메이션을 플레이한다.  
	   get_node("anim").play("die")
	   
	   # "hit on one mole"  시그널을 브로드캐스팅 한다. 인자는 self이다. 
	   emit_signal("hit on one mole", self)	
   ~~~
   
 - comIn() 함수 : 두더지가 원래 위치로 돌아가는 함수. 완전히 돌아가면 onIncomplete() 호출하고 여기서 live==1 이면 즉 히트를 못했다면 missing one mole 시그널을 브로드캐스팅한다. 
   ~~~
   func comIn():
	   var t=0.3
	   var delay=0.5
	   
	   # delay(0.5)초 뒤에 position 프라퍼티의 현재위치부터 original(최초위치) 로 0.3초 기간동안 이동합니다. 선형 보간(LINEAR)이고, 보간은 천천히 이동을 시작하여 끝까지 속도를 높입니다(EASE_IN)
	   tween.interpolate_property(self, "position", position, original, t, Tween.TRANS_LINEAR, Tween.EASE_IN,delay)
	   # t(0.3)+delay(0.8)초 후에, 즉 완전히 위치가 original로 돌아간 뒤에, OnIncomplete() 함수를 호출합니다. 
	   tween.interpolate_callback(self,t+delay,"onIncomplete")	
	   tween.start()	
   ~~~
   
 - onIncomplete() 함수 : 두더지가 굴안으로 완전히 들어왔을때 호출되는 함수. 만약 두더지가 살아있다면 "missing one mole" 시그널을 브로드캐스팅한다. 살아있지 않다면 브로드캐스팅하지 않는다. 
   ~~~
   func onIncomplete():	
	   status=0
	   if live==1:
		   emit_signal("missing one mole", self)
   ~~~
   
 - comeOut() 함수 : 두더지를 바깥으로 나오게 하는 함수. 완전히 나오면 onOutComplete() 호출합니다. 
   ~~~ 
    func comeOut():
	   # 나오는 상태이다. status=1, 살아있어서 터치 가능하다 live=1
	   status=1
	   live=1
	
	   get_node("anim").play("run")
	   var t=0.3	
	
       # postion 프라퍼티의 현재 위치로부터 to(이동할위치 original+60)로 0.3초 동안 이동합니다. 선형 보간(LINEAR)이고, 보간은 천천히 이동을 시작하여 끝까지 속도를 높입니다(EASE_IN)
	   tween.interpolate_property (self, "position", position, to, t, Tween.TRANS_LINEAR, Tween.EASE_IN,0)
	   # t(0.3)초 후에 즉 완전히 밖으로 나온뒤에 onOutcomplete() 함수를 호출합니다. onOutcomplete() 에서는 두더지를 다시 들어가게 합니다. 
	   tween.interpolate_callback(self,t, "onOutcomplete")	
	
	   tween.start()
   
	
   func onOutcomplete():	
	   comIn()
   ~~~

# game_scene 스크립트 구성
 - _ready() 함수 : 초기화함수. 두더지 스프라이트를 모으고, 각 두더지 스프라이트에서 발생하는 hit와 miss signal을 연결하고, 두더지를 랜덤하게 나오도록 선택하는 onTimer 주기함수 등록
   ~~~
   func _ready():
	   randomize()
	   for i in range(3):
		   moleArr.push_back(get_node("bg"+str(i)+"/mole0"))
		   moleArr.push_back(get_node("bg"+str(i)+"/mole1"))
		   moleArr.push_back(get_node("bg"+str(i)+"/mole2"))	
	
	   arrlen=moleArr.size()
	
	   # moleArr 은 결국 mole_Sprite Scene이다. moleArr에서 방출하는 시그널을 현재 game_scene의 함수 OnHit와 OnMiss에 각각 연결한다. 
	   # 즉 두더지를 플레이거 적시에 쳤을때, onHit 함수를 호출하고, 때리지 못했을때 onMiss 함수를 호출한다. 
	   for i in range(arrlen):		
		   moleArr[i].connect("hit on one mole",self,"onHit")
		   moleArr[i].connect("missing one mole",self,"onMiss")	
		
	   # 파일에 저장된 최대 점수기록을 읽어온다. 
	   maxpoint=read()
	   # Label 에 text를 설정한다. 
	   get_node("score").set_text(score_str+str(point))
	   get_node("maxscore").set_text(maxscore_str+str(maxpoint))
	
	   # wait_time 주기로 계속 onTimer 함수를 호출한다. 기본값은 speed()함수에서 얻어오며 1.0이다. 레벨이 오를수록 0.9, 0.8로  줄어든다. 
	   timer=Timer.new()
	   timer.connect("timeout",self,"onTimer")
	   timer.set_one_shot(false)
	   timer.set_wait_time(speed())
	
	   # timer를 자식으로 추가
	   add_child(timer)	
	   set_process(true)
	   # Tween을 자식으로 추가
	   tween=Tween.new()
	   add_child(tween)
	   tween.start()
   ~~~
 - onHit() : 두더지 스프라이트에서 hit on one mole 시그널을 보내면 호출되는 함수. 점수를 올리고, 점수가 25점씩 올라갈때마다 두더지 발생속도를 높인다. 
   ~~~
   func onHit(obj):
	   point=point+1
	   get_node("score").set_text(score_str+str(point))
	   if maxpoint<point:
		   maxpoint=point
		   save()
	   get_node("maxscore").set_text(maxscore_str+str(maxpoint))
	
	   if (point>0 and point%25==0):
		   change_speed()
   ~~~

 - onMiss() : 두더지 스프라이트에서 missing one mole 시그널을 보내면 호출되는 함수. 체력을 깍고, 0이되면, timer도 멈추고, 게임시작 Panel을 다시 보여주고 각 두더지 sprite에 gameover()함수 호출
   ~~~ 
   func onMiss(obj):
	   hp=hp-10
	   if hp<0:
		   hp=0
	   # hp ProgressBar 에 값을 설정한다. 
	   get_node("hp").set_value(hp)	
	   if hp==0:
		   gameOver=true
		   get_node("Panel").show()
		   timer.stop()
		   for i in range(moleArr.size()):
			   moleArr[i].gameover()
   ~~~
 
 - onTimer() : 주기적으로 호출되며 (최초엔 1.0초마다), 호출될때마다 두더지가 밖으로 나오게 하는  moleComeOut() 함수를 호출
   ~~~
   func onTimer():
	   if gameOver==false:
		   moleComeOut()
   ~~~
   
 - moleComeOut() : 임의의 두더지를 밖으로 나오게 하는 함수
   ~~~
   func moleComeOut():	
       # 0~8 사이의 임의 값을 얻음
	   var idx = randi() % arrlen
	   var mole=moleArr[idx]
	   if gameOver==false:
           # 두더지가 status==1이면 해당 두더지가 밖에 나와있는 상태이다. 0.1초 뒤에 다시 이 함수를 호출하도록 한다. 
		   if mole.status==1:
			   tween.remove_all()
			   tween.interpolate_callback(self, 0.1,"moleComeOut")
		   else:
			   mole.comeOut() # 두더지를 밖으로 나오게 하는 mole_scene:comeOut 함수를 호출한다.
   ~~~
 - _on_startButton_pressed() : startButton이 눌리면 호출되는 함수
   ~~~
   func _on_startButton_pressed():
       # 게임시작 Panel을 감춘다. 
	   get_node("Panel").hide()
	   gameOver=false
	   hp=100
	   point=0
	   level=0
	   
	   # 두더지들의 gamestart 함수를 호출한다. 
	   for i in range(moleArr.size()):
		   moleArr[i].gamestart()
	
	   get_node("hp").set_value(hp)	
	   get_node("score").set_text(score_str+str(point))
	   timer.set_wait_time(speed())
	   timer.start()
	~~~
	
 - _process()함수 : cancel 입력을 받으면 응용프로그램을 종료하는 SceneTree::quit() 함수를 호출한다. 
   ~~~
   func _process(delta):
	   if(Input.is_action_pressed("ui_cancel")):
		   get_tree().quit()
   ~~~