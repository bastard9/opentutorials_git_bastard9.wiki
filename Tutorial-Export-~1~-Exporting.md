[Exporing]
# 링크
 - https://docs.godotengine.org/en/stable/tutorials/export/exporting_basics.html
 
# 개요
 - 이제 작동하는 게임이 있으므로 성공을 다른 사람들과 공유하고 싶을 것입니다. 그러나 단지 프로젝트를 열 수 있도록 친구에게 Godot를 다운로드 하도록 요청하는 것은 실용적이지 않습니다. 
   대신 프로젝트를 내보내어 누구나 실행할 수 있는 패키지 로 변환할 수 있습니다.
 - 게임을 내보내는 방법은 대상 플랫폼에 따라 다릅니다. 이 자습서에서는 다양한 플랫폼용 Dodge the Creeps 게임을 내보내는 방법을 배웁니다. 그러나 먼저 게임 작동 방식을 약간 변경해야 합니다. 
 - 참고 : 아직 "Dodge the Creeps"를 직접 만들지 않았다면 이 튜토리얼을 계속하기 전에 Your first 2D game(https://docs.godotengine.org/en/stable/getting_started/first_2d_game/index.html#doc-your-first-2d-game)을 읽어보세요. 
 
# 프로젝트 준비하기
 - Dodge the Creeps 에서는 키보드 컨트롤을 사용하여 플레이어의 캐릭터를 움직였습니다. 게임이 PC 플랫폼에서 실행되는 경우에는 문제가 없지만 휴대폰이 태블릿에서는 터치스크린 입력을 지원해야 합니다. 
   클릭 이벤트는 터치 이벤트와 동일하게 처리될 수 있으므로, 클릭 및 입력 스타일로 게임을 변환합니다.   
 - 기본적으로 godot는 터치 입력에서 마우스 입력을 에뮬레이트 합니다. 즉 마우스 이벤트에서 발생하도록 코딩된 경우 터치역시 동일하게 트리거 시킬 것입니다. 
   godot는 또한 마우스 클릭에서 터치 입력을 에뮬레이션할 수 있습니다. 터치 입력으로 전환한 후에도 컴퓨터에서 게임을 계속 플레이할 수 있어야 합니다. 
 - Project > Project Settings 아래 Input Devices > Pointing 에서 Emulate Touch From Mouse를 활성화합니다. 
   ![](https://docs.godotengine.org/en/stable/_images/export_touchsettings.png)
 - 우리는 또한 게임이 다양한 크기의 화면에서 일관되게 확장되도록 하고 싶으므로 프로젝트 설정에서 Display로 이동한 다음 Window를 클릭합니다. Stretch 옵션에서 Mode를 2d로 Aspect를 keep로 설정합니다. 
 - 여전히 Window 설정에서 Handheld 에서 Orientation도 portrait로 설정합니다. 
   ![](https://docs.godotengine.org/en/stable/_images/export_handheld_stretchsettings.png)
 - 다음으로 Player.gd 스크립트를 수정하여 인풋 메서드를 변경해야 합니다. key 인풋을 제거하고 플레이거 터치(또는 클릭) 이벤트에 의해 설정된 "target"을 향해 이동하도록 할 것입니다. 
 - 다음은 변경 사항에 대한 설명이 포함된 플레이어의 전체 스크립트입니다. 
   ~~~
   extends Area2D

   signal hit

   export var speed = 400
   var screen_size
   # Add this variable to hold the clicked position.
   var target = Vector2()

   func _ready():
       hide()
       screen_size = get_viewport_rect().size

   func start(pos):
       position = pos
       # Initial target is the start position.
       target = pos
       show()
       $CollisionShape2D.disabled = false

   # Change the target whenever a touch event happens.
   func _input(event):
       if event is InputEventScreenTouch and event.pressed:
           target = event.position

   func _process(delta):
       var velocity = Vector2()
       # Move towards the target and stop when close.
       if position.distance_to(target) > 10:
           velocity = target - position

   # Remove keyboard controls.
   #    if Input.is_action_pressed("ui_right"):
   #       velocity.x += 1
   #    if Input.is_action_pressed("ui_left"):
   #        velocity.x -= 1
   #    if Input.is_action_pressed("ui_down"):
   #        velocity.y += 1
   #    if Input.is_action_pressed("ui_up"):
   #        velocity.y -= 1

       if velocity.length() > 0:
           velocity = velocity.normalized() * speed
           $AnimatedSprite.play()
       else:
           $AnimatedSprite.stop()

       position += velocity * delta
       # We still need to clamp the player's position here because on devices that don't
       # match your game's aspect ratio, Godot will try to maintain it as much as possible
       # by creating black borders, if necessary.
       # Without clamp(), the player would be able to move under those borders.
       position.x = clamp(position.x, 0, screen_size.x)
       position.y = clamp(position.y, 0, screen_size.y)

       if velocity.x != 0:
           $AnimatedSprite.animation = "walk"
           $AnimatedSprite.flip_v = false
           $AnimatedSprite.flip_h = velocity.x < 0
       elif velocity.y != 0:
           $AnimatedSprite.animation = "up"
           $AnimatedSprite.flip_v = velocity.y > 0

   func _on_Player_body_entered( body ):
       hide()
       emit_signal("hit")
       $CollisionShape2D.set_deferred("disabled", true)
   ~~~

# main Scene 설정
 - 메인 씬은 게임이 시작되는 씬입니다. 이 Dodge the Creeps  예제의 경우 Project -> Project Settings -> Application -> Run 에서 폴더 아이콘을 클릭하고 선택하여 메인 씬을 Main.tscn 으로 설정합니다. 
 
# Export Templates
 - 프로젝트를 내보내려면 http://godotengine.org/download에서 export templates(내보내기 템플릿)을 다운로드해야 합니다.
   이러한 템플릿은 각 플랫폼에 대해 미리 컴파일된 에디터가 없는 엔진의 최적화된 버전입니다. Editor -> Managet Export Templates 를 클릭하여 godot에서 다운로드 할 수도 있습니다. 
 - 참고 Steam에서 godot를 다운로드했다면 export templates가 이미 포함되어 있습니다. 따라서 Manage Export Templates 다이알로그를 사용하여 다운로드할 필요가 없습니다. 
 - 나타나는 창에서 Download를 클릭하여 godot 버전과 일치하는 템플릿 버전을 얻을 수 있습니다.
    ![](https://docs.godotengine.org/en/stable/_images/export_template_manager.png)
 - 참고 : Export templates 는 특정 godot 버전에 바인딩됩니다. godot를 업그레이드 하려는 경우 새 버전과 일치하는 템플릿을 다운로드 해야 합니다.
 
# Export presets
 - 다음으로 메뉴 Project -> Export 를 클릭하여 export(내보내기) 설정을 구성할 수 있습니다. 
 - Add... 를 클릭하고 플랫폼을 선택하여 새로운 익스포트 프리셋을 만듭니다. 다양한 설정으로 원하는 만큼 프리셋을 만들 수 있습니다. 
   ![](https://docs.godotengine.org/en/stable/_images/export_presets_window.png)
 - 창 하단에는 2개의 버튼이 있습니다. Export PCK/ZIP 은 프로젝트 데이터의 압축된 버전만 생성합니다. 여기에는 실행 파일이 포함되어 있지 않으므로 프로젝트를 자체적으로 실행할 수 없습니다. 
 - 두번째 버튼인 Export Project 는 안드로이드용 .apk 또는 윈도우즈용 .exe와 같은 게임의 완전한 실행 가능 버전을 생성합니다. 
 - Resources 와 Features 탭에서 각 플랫폼에 대해 게임을 익스포트하는 방법을 커스터마이즈 할 수 있습니다. 

# 플랫폼별 Exporting
 - 이 섹션에서는 필요한 추가 소프트웨어 또는 요구사항을 포함여 각 플랫폼에 대한 프로세스를 안내합니다. 

## PC (Linux/macOS/Windows)
 - PC 플랫폼 익스포트는 지원되는 세 가지 운영체제에서 동일하게 작동합니다. export 창을 열고 Add...를 클릭하여 만들고 싶은 프리셋을 생성합니다. 
   그런다음 Export Project를 클릭하고 이름과 대상 폴더를 선택합니다. 프로젝트 폴더 외부의 위치를 선택하세요. 
 - Save를 클릭하면 엔진이 익스포트 파일을 빌드합니다. 
 - 참고 : macOS 용으로 익스포트 할때, macOS컴퓨터에서 익스포트를 한다면, .dmg 파일이 생성되지만, Linux 또는 Windows를 사용하면 .zip이 생성됩니다. 
   두 경우 모두 압축된 파일에는 더블클릭으로 실행할 수 있는 macOS의 .app이 포함되어 있습니다. 
 - 참고 : 윈도우즈에서 익스포트된 실행파일에 기본 아이콘이 아닌 다른 아이콘을 지정하려면 수동으로 변경해야합니다.Changing application icon for Windows 문서를 보세요

## Android
 - 팁 : 모바일 장치에는 다양한 기능이 있습니다. 대부분의 경우 godot의 기본설정이 작동하지만 모바일 개발은 때떄로 과학보다 예술에 가깝고 모든 것이 작동하도록 하려면 약간의 실험을 하고 도움을 찾아야 할 수도 있습니다. 
 - 안드로이드 용으로 프로젝트를 익스포트 하려면 먼저 다음 소프트웨어를 다운로드해야 합니다. 
 > - Android SDK :  https://developer.android.com/studio/
 > - Open JDK(버전8이 필요함. 더 최신버전은 작동하지 않음) : https://adoptopenjdk.net/index.html
 - Android Studio를 처음 실행하는 경우 Configure -> SDK Manager 를 클릭하고 Android SDK Platform Tools 를 설치합니다. 
   그러면 godot가 디바이스와 통신하는데 사용한느 adb 커맨드라인 툴이 설치됩니다. 
 - 그런 다음 시스템의 커맨드에서 다음 커맨드를 실행하여 debug keystore (디버그 키저장소)를 만듭니다. 
   ~~~
   keytool -keyalg RSA -genkeypair -alias androiddebugkey -keypass android -keystore debug.keystore -storepass android -dname "CN=Android Debug,O=Android,C=US" -validity 9999
   ~~~
 - Godot 메뉴에서 Editor -> Editor Settings를 클릭하고 Export/Android 섹션을 선택합니다. 여기에서 시스템의 Android SDK 애플리케이션에 대한 경로와 방금 생성한 keystore의 위치를 설정해야 합니다. 
   ![](https://docs.godotengine.org/en/stable/_images/export_editor_android_settings.png)
 - 역주 : 기본으로 했다면 C:\Users\[USERNAME]\AppData\Local\Android\Sdk
         기본으로 했다면 C:\Program Files\Eclipse Adoptium\jdk-8.0.362.9-hotspot\bin
 - 이제 내보낼 준비가 되었습니다. Project -> Export 를 클릭하고 Android 용 프리셋을 추가합니다. (위 참조). 새로 추가된 Android 프리셋을 선택합니다. 
   Options 에서, Screen 으로 이동하고 Orientation 을 Portrait 로 설정합니다. 게임이 가로 모드인 경우 (측 창의 가로픽셀이 높이보다 큰 경우) 이 설정을 Landscape로 둡니다.
 - Export Project 버튼을 클릭하면 Godot가 기기에 다운로드할 수 있는 APK를 빌드합니다. 명령줄에서 이 작업을 수행하려면다음을 사용합니다.
   ~~~
   adb install dodge.apk
   ~~~
 - 참고 : 장치가 개발자 모드에 있어야 할 수 있습니다. 자세한 설명은 장치 설명서를 참고하세요
 - 시스템에서 지원하는 경우 호환되는 Android 기기를 연결하면 godot 의 플레이테스트 버튼 영역에 One-click Deploy 버튼이 나타납니다. 
   ![](https://docs.godotengine.org/en/stable/_images/export_android_oneclick.png)
 - 이 버튼을 클릭하면 APK가 빌드되고 한 번에 기기에 복사됩니다. 

# 참고 andorid 설정
 - https://developer.android.com/games/engines/godot/godot-configure
 
# iOS
 - 참고 : iOS용 게임을 빌드하려면 Xcode가 설치된 macOS를 실행하는 컴퓨터가 있어야 합니다. 
 - export 전에 프로젝트를 성공적으로 내보내려면 몇 가지 설정을 완료해야 합니다. 먼저 Apple 개발자 계정에 로그인하고 Membership 섹션을 보면 찾을 수 있는 App Store team Id입니다. 
 - 아래와 같이 아이콘과 시작화면 이미지도 제공해야 합니다. 
   ![](https://docs.godotengine.org/en/stable/_images/export_ios_settings.png)
 - Export Project 를 클릭하고 대상폴더를 선택합니다. 
 - 프로젝트를 성공적으로 익스포트하면 선택한 위치에 다음 폴더와 파일들이 생성된 것을 확인할 수 있습니다. 
   ![](https://docs.godotengine.org/en/stable/_images/export_xcode_project_folders.png)
 - 이제 Xcode에서 프로젝트를 열고 iOS용 프로젝트를 빌드할 수 있습니다. Xcode 빌드 절차는 이 튜토리얼의 범위를 벗어납니다. 
   자세한 내용은 https://help.apple.com/xcode/mac/current/#/devc8c2a6be1 를 보세요

# HTML5(web)
 - HTML5 프리셋에서 Export Project를 클릭합니다. 기본 설정을 변경할 필요가 없습니다. 
   익스포트가 완료되면 다음 파일이 포함된 폴더가 생성됩니다. 
   ![](https://docs.godotengine.org/en/stable/_images/export_web_files.png)
 - 브라우저에서 .html 파일을 보면 게임을 플레이 할 수 있습니다. 그러나 파일을 직접 열 수는 없습니다. 대신 웹서버에서 서비스를 제공해야 합니다.
   컴퓨터에 하나라도 설정되어 있지 않는 경우, 온라인으로 검색하여 특ㅈ덩 OS에 대한 제안을 찾을 수 있습니다. 
 - HTML 파일을 배치한 URL을 브라우저에서 엽니다. 시작화면이 표시되기전, 게임이 로드되는 동안 잠시 기다려야 할 수 있습니다. 
   ![](https://docs.godotengine.org/en/stable/_images/export_web_example.png)
 - 문제가 발생하면 게암 아래의 콘솔창에 알려줍니다. 프로젝트를 익스포트할때 나타나는 최종 파일 다이알로그에서 Export With Debug 를 비활성화하여 비활성화할 수 있습니다. 
   ![](https://docs.godotengine.org/en/stable/_images/export_web_export_with_debug_disabled.png)
 - 참고 : WebAssembly는 모든 주요 브라우저에서 지원되지만, 여전히 새롱누 기술이므로 작동하지 않는 기능이 있을 수 있습니다. 
   브라우저를 최신 버전으로 업데이트했는지 확인하고 Godot GitHub 리포지토리엣허 발견한 버그를 보고하세요.(https://github.com/godotengine/godot/issues)
 