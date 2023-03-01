[Exporting projects]
# 링크
 - https://docs.godotengine.org/en/stable/tutorials/export/exporting_projects.html

# 익스포트 하는 이유
 - 원래 godot는 프로젝트를 익스포트할 수단이 없었습니다. 개발자는 적절한 바이너리를 컴파일하고 각 플랫폼에 대한 패키지를 수동으로 빌드합니다.
 - 더 많은 개발자(프로그래머가 아닌 사람도 포함)가 사용하기 시작하고 우리회사가 동시에 더 많은 프로젝트를 수행하기 시작하자, 이것이 병목현상이라는 것이 분명해졌습니다.

## On PC
 - Godot 로 PC 에 게임 프로젝트를 배포하는 것은 다소 쉽습니다. project.godot 파일과 동일한 디렉토리에 Godot 바이너리를 놓은 다음 프로젝트 디렉토리를 압축하면 완료됩니다. 
 - 간단해 보이지만 개발자가 이 작업을 원하지 않는 몇 가지 이유가 있을 수 있습니다. 첫 번째는 많은 양의 파일을 배포하는 것이 바람직하지 않을 수 있다는 것입니다. 
   일부 개발자는 호기심 많은 사용자가 게임이 어떻게 만들어졌는지 엿보는 것을 좋아하지 않을 수 있고, 다른 개발자는 게임이 세련되지 않다고 생각할 수 있습니다. 
   또 다른 이유는 개발자는 크기가 더 작고 더 최적화디되고, 에디터와 디버거와 같은 도구를 포함하지 않는 특별히 컴파일된 바이너리를 선호할 수 있기 때문입니다. 
 - 마지막으로 godot는 DLC를 추가 패키지 파일로 생성하기 위한 간단하지만 효율적인 시스템을 가지고 있습니다. (Tutorial Export 3번 문서 Exporting packs, patches, and mods 참고)

## On mobile
 - 모바일 플랫폼의 동일한 시나리오는 조금 더 나쁩니다. 해당 장치에 프로젝트를 배포하기 위해 각 플랫폼에 대한 바이너리가 빌드된 다음 게임 데이터와 함께 네이티브 프로젝트에 추가됩니다. 
 - 이는 개발자가 익스포트 하기 전에 각 플랫폼의 SDK 에 익숙해져야 한다는 것을 의미하기 때문에 번거로울 수 있습니다. 각 SDK를 학습하는 것은 항상 권장되지만 바람직하지 않은 시간에 강제로 학습하게 되면 좌절할 수 있습니다. 
 - 이 접근 방식에는 또 다른 문제가 있습니다. 다른 장치는 실행하기 위해 다른 포맷의 일부데이터를 선호한다는 것입니다. 이에 대한 주요예는 텍스쳐 압축입니다. 
   모든 PC 하드웨어는 10년 이상 표준화된 S3TC(BC) 압축을 사용하지만 모바일 장치는 텍스쳐 압축에 PVRTC(iOS) 또는 ETC(Android)와 같은 다양한 형식을 사용합니다.
 
# 익스포트 메뉴
  - 다양한 익스포트 작업과정에서, 여러 번 디도한 후, 현재 작업이 가장 잘 작동하는 것으로 입증되었습니다. 
    이 글을 쓰는 시점에서 아직 모든 플랫폼이 지원되는 것은 아니지만 지원되는 플랫폼은 계속 성장하고 있습니다.
 - 익스포트 메뉴를 열려면 Export 버튼을 클릭합니다. 
   ![](https://docs.godotengine.org/en/stable/_images/export.png)
 - 익스포트 메뉴가 열립니다. 그러나 완전히 비어 있습니다. 익스포트 프리셋을 추가해야 하기 때문입니다. 
   ![](https://docs.godotengine.org/en/stable/_images/export_dialog.png)
 - 익스포트 프리셋을 만드려면, 익스포트 메뉴 상단에 있는 Add... 버튼을 클릭합니다. 그러면 익스포트 프리셋을 위해 선택할 수 있는 플랫폼의 드롭다운 리스트가 열립니다. 
   ![](https://docs.godotengine.org/en/stable/_images/export_preset.png)
 - 기본 옵션은 익스포트하기에 충분한 경우가 많으므로 일반적으로 조정할 필요가 없습니다. 
   그러나 많은 플랫폼에서 익스포트하려면 추가적인 툴(SDKs)을 설치해야 합니다. 
   또한 godot는 패키지를 생성하기 위해 설치된 익스포트 템플릿이 필요합니다. 익스포트 메뉴는 누락된 항목이 있을 때 불평하며, 사용자가 문제를 해결할 때까지, 해당 플랫폼에 대한 익스포트를 허용하지 않습니다. 
   ![](https://docs.godotengine.org/en/stable/_images/export_error.png)
 - 이때 사용자는 문서로 돌아와서 해당 플ㄽ폼을 올바르게 설정하는 방법에 대한 지침을 따라야 합니다. 

## 익스포트 템플릿 Export templates
 - 프로젝트를 내보내려면 플랫폼 설정과 별도로 익스포트 템플릿을 설치해야 합니다. 웹 사이트의 다운로드 페이지(https://www.godotengine.org/download)에서 TPZ 파일(ZIP 아카이브로 이름이 변경됨)로 다운로드할 수 있습니다.
 - 다운로드가 완료되면 에디터의 익스포트 템플릿 인스톨 옵션을 사용하여 설치할 수 있습니다. 
   ![](https://docs.godotengine.org/en/stable/_images/exptemp.png)

## 리소스 옵션 
 - 익스포트할때, godot는 익스포트할 모든 파일 목록을 만든 다음 패키지를 만듭니다. 익스포트에는 3가지 모드가 있습니다. 
 > - 프로젝트의 모든 리소스 내보내기(Export all resources in the project)
 > - 선택한 Scene(및 종속성) 내보내기(Export selected scenes(and dependencies))
 > - 선택한 리소스(및 종속성) 내보내기(Export selected resources(and dependencies))
 ![](https://docs.godotengine.org/en/stable/_images/expres.png)

 - Export all resources in the project 는 프로젝트의 모든 리소스를 내보냅니다. 
   Export selected scenes 와 Export selected resources 는 프로젝트에서 Scene  또는 Resource의 리스트를 제공하여, 내보낼 모든 Scene 또는 resource를 선택해야 합니다. 
  ![](https://docs.godotengine.org/en/stable/_images/expselected.png)
 
 - 참고 : 이름이 마침표(.)로 시작하는 파일 및 폴더는 export된 프로젝트에 포함되지 않습니다. 이는 익스포트된 PCK 파일에 .git 과 같은 버전 제어 폴더가 포함되지 않도록 하기 위해 수행됩니다.
 - 리소스 목록 아래에는 설정할 수 있는 2개의 필터가 있습니다. 첫 번째는 .txt, ".json", .csv 와 같은 비 리소스 파일을 프로젝트와 함계 내보낼 수 있도록 합니다. 
   두 번째 필터는 모든 파일을 수동으로 선택 해제하지 않고 특정 유형의 모든 파일을 제외하는데 사용할 수 있습니다. 예를 들어 .png 파일입니다. 
 
# 커맨드라인에서 익스포트하기
 - 프로덕션에서는 빌드를 자동화하는 것이 유용하며 godot는 --export 및 --export-debug 커맨드라인 파라미터로 이를 지원합니다. 
   커맨드라인에서 익스포트하려면 여전히 익스포트 파라미터를 정의하기 위한 익스포트 프리셋이 필요합니다. 커맨드의 기본 호출은 다음과 같습니다. 
   ~~~
   godot --export "Windows Desktop" some_name.exe
   ~~~
 - "Windows Desktop" 이라는 프리셋이 있고, 템플릿을 찾을 수 있다고 가정하면 some_name.exe 로 익스포트합니다. ( 익스포트 프리셋 이름은 공백이나 특수문자가 포함된 경우 땅모표로 묶어야 합니다.)
   출력경로는 프로젝트 경로 또는 절대 경로에 상대적입니다. 커맨드가 호출된 디렉토리를 반영하지 않습니다. 
 - 출력파일 확장자는 godot 익스포트 프로세스 에서 사용하는 것과 일치해야 합니다. 
 > - 윈도우즈 : .exe
 > - 맥 : .zip(모든 플랫폼에서 만든경우) 또는 .dmg( 맥에서 익스포트한 경우) .app 은 직접 지원되지 않지만, 생성된 ZIP 아카이브에는 .app 번들이 포함되어 있습니다. 
 > - 리눅스 : 모든 확장자(없음 포함). .x86_64 는 일반적으로 64비트 x86 바이너리에 사용됩니다. 
 > - HTML5 : .zip
 > - Android : .apk
 > - iOS : .zip

 - 또한 PCK 또는 ZIP  파일만 익스포트하도록 구성하여, 익스포트된 단일 메인 팩 파일을 여러 godot 실행파일과 함께 사용할 수 있습니다. 
   이렇게 하는 경우에도 커맨드라인에서 익스포트 프리셋 이름을 계속 지정해야 합니다. 
   ~~~
   godot --export-pack "Windows Desktop" some_name.pck
   ~~~
 - 커맨드를 실앻하기 전에 프로젝트 폴더로 cd 명령어 이동할 필요가 없도록 --export 플래그를 --path 플래그와 결합하는 것이 종종 유용합니다. 
   ~~~
   godot --path /path/to/project --export "Windows Desktop" some_name.exe
   ~~~
 - 커맨드라인에서 godot를 사용하는 방법에 대한 자세한 내용은 Command line tutorial 을 참고하세요.  (https://docs.godotengine.org/en/stable/tutorials/editor/command_line_tutorial.html#doc-command-line-tutorial)

# PCK 대 ZIP 팩파일 포맷
 - 각 형식에는 장점과 단점이 있습니다. PCK는 대부분의 사용 사례에서 권장되는 기본 형식이지만 필요에 따라 ZIP 아카이브를 대신 사용할 수도 있습니다. 

## PCK 포맷
 - 압축되지 않은 형식. 파일 크기는 더 크지만 읽기/쓰기 속도는 더 빠릅니다. 
 - PCK 파일을 추출하고 생성하는 타사 도구가 있더라도 일반적으로 사용자의 운용체제이 있는 도구를 사용하여 읽고 쓸 수 없습니다.

## ZIP  포맷
 - 압축형식. 파일 크기는 작지만 읽기/쓰기 속도는 느립니다. 
 - 일반적으로 사용자의 운영체제에 있는 툴을 사용하여 읽고 쓸 수 있습니다. 이는 모딩을 더 쉽게 만드는데 유용할 수 있습니다,. ( 다음 튜토리얼 Exporting packas, patches, and mods 참고)
 - 경고 : 알려진 버그로 인해 ZIP 파일을 팩 파일로 사용할때 내보낸 익스포트된 바이너리가 자동으로 사용하려고 시도하지 않습니다. (https://github.com/godotengine/godot/pull/42123)
   따라서 플레이어가 더블클릭할 수 있는 런치스크립트를 만들거나 터미널로부터 실행하도록 해서 프로젝트를 실행하도록 해야 합니다. 
   ~~~
   :: launch.bat (Windows)
   @echo off
   my_project.exe --main-pack my_project.zip
   
   # launch.sh (Linux)
   ./my_project.x86_64 --main-pack my_project.zip
   ~~~
 - 런치 스크립트를 저장하고 익스포트한 바이너라와 같은 폴더에 넣습니다. Linux 에서는 chmod +x launch.sh 커맨드를 사용하여 런치스크립트에 실행 권한을 부여해야 합니다. 
 