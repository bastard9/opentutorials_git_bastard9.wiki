0. 사용버전은 godot 3.5.1

1. 폴더이름은 happy
   프로젝트명은 Happy (소문자로 했는데, 대문자로 자동변경됨)

2. godot 프로젝트에 git 관리를 하기 위해서는 git 플러그인을 깔아야 한다. (해피 리파지토리로 git을 받았을 경우 이미 깔려있음)
   전체 사용설명서 링크 ( https://github.com/godotengine/godot-git-plugin/wiki/Git-plugin-v2) 
   godot 3.5.1 을 위한 버전은 툴에서 바로 접근이 안된다. 다음 홈페이지를 참고해서 다운받자. https://godotengine.org/asset-library/asset/1410 (godot-git-plugin-v2.1.0.zip)
   윈도우 유저는 2019 재배포 패키지를 깔아야 한다.(https://support.microsoft.com/en-gb/help/2977003/the-latest-supported-visual-c-downloads)
   MacOS 사용자는 Godot에서 플러그인을 로드할 수 있도록 여기에 설명된 대로 일회성 해결 방법을 수행해야 할 수 있습니다. (https://github.com/godotengine/godot-git-plugin/issues/58#issuecomment-793451881)
   Godot 프로젝트의 res://addons/ 디렉토리 아래에 .zip 콘텐츠를 추출합니다.  플러그인은 res://addons/godot-git-plugin에 보관되어야 합니다.
   Godot 프로젝트 관리자를 사용하여 프로젝트를 엽니다.
   
   프로젝트가 로드되면 여러분이 잘 알고 사랑하는 Godot 편집기가 여러분을 맞이할 것입니다. 그러나 이제 편집기에서 VCS 플러그인을 설정할 수 있는 옵션이 있습니다.
   메뉴 Project -> Version Control 을 엽니다. Set up Version Control 을 선택하세요
   어떤 VCS 플러그인을 사용할 것인지 묻는 팝업이 나타납니다. 우리의 경우 Git을 사용하고 있으므로 드롭다운 메뉴에서 GitAPI를 선택합니다
   그런 다음 Initialize를 클릭하고 선택적으로 이 플러그인의 네트워크 기능을 사용하기 위한 원격 세부 정보를 입력한 다음 Apply를 클릭합니다.
   이 플러그인이 자동으로 생성할 .gitignore 및 .gitattributes 파일은 여기에서 선택됩니다.
   GitAPI 옵션이 보이지 않으면 설치 지침에 따라 올바른 폴더를 res://addons/에 복사했는지 확인하십시오.

   Git 플러그인은 Godot 편집기에 다음과 같은 백엔드 후크를 제공합니다.
    - Git에서 파일 및 커밋의 diff를 봅니다. 통합 보기와 분할 보기 모두 Godot 편집기에서 지원됩니다
	- 파일을 스테이징 및 스테이징 해제합니다. 파일 이름을 두 번 클릭하여 스테이지에서 스테이지되지 않은 영역으로 또는 그 반대로 이동합니다.
	- Git에 변경 사항 커밋
	- 분기, 여러 원격을 사용하고 HTTPS 또는 SSH 전송을 통해 Git 원격(예: Github 리포지토리)에 대한 새로운 변경 사항을 푸시/풀/가져옵니다.
	- 작성자 및 기타 메타데이터와 함께 커밋 기록
   이 플러그인의 네트워크 기능을 설정하는 방법은 무엇입니까?
   플러그인을 초기화한 후 원격 로그인 설정을 입력하고 적용을 누르십시오. SSH 공개/개인 키 파일에 이 플러그인을 로드할 수 있는 적절한 권한이 있는지 확인하고 싶을 수 있습니다.   
   Github를 사용하는 경우 HTTPS 비밀번호가 작동하지 않으며 Github 계정에 연결된 Github PAT로 교체해야 합니다. Github PAT 생성에 대한 자세한 내용은 여기를 참조하십시오. (https://docs.github.com/ko/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token)
     전자 메일 주소가 아직 확인되지 않은 경우 확인합니다. 1. 페이지의 오른쪽 위 모서리에서 프로필 사진을 클릭한 다음 Settings 클릭합니다.
	 왼쪽 사이드바에서  Developer Settings을 클릭합니다.
	 왼쪽 사이드바의  Personal access tokens 아래에서 fine-grained tokens을 클릭합니다
	 Generate new tokens을 선택하세요 
	 토큰 이름에서 토큰의 이름을 입력합니다.
	 만료에서 토큰의 만료를 선택합니다.
     필요에 따라 설명에서 토큰의 용도를 설명하는 메모를 추가합니다.
     리소스 소유자에서 리소스 소유자를 선택합니다. 토큰은 선택한 리소스 소유자가 소유한 리소스에만 액세스할 수 있습니다. 조직에서 fine-grained personal access tokens에 옵트인하지 않는 한 구성원인 조직은 표시되지 않습니다. 
     리포지토리 액세스에서 토큰에 액세스할 리포지토리를 선택합니다. 요구 사항에 맞는 최소 리포지토리 액세스를 선택해야 합니다. 토큰에는 항상 GitHub의 모든 퍼블릭 리포지토리에 대한 읽기 전용 액세스가 포함됩니다.
     사용 권한에서 토큰을 부여할 권한을 선택합니다. 리소스 소유자 및 지정한 리포지토리 액세스에 따라 리포지토리, 조직 및 계정 권한이 있습니다. 필요에 필요한 최소한의 권한을 선택해야 합니다.	
     만들어진 토큰 : 이건 baspard9 에게 문의바람
	 
   커밋 탭을 열고 Git 원격에 대한 SSH 끝점을 사용하여 새 원격을 생성합니다. 아래 이미지와 같아야 합니다.
   이미지 Remote Name : origin
        Remote URL : git@github.com:godoteng
   원격 URL의 git@github.com:<organization>/<repository>.git 형식에 유의하십시오.
   이제 Godot는 이 리모트에 새로운 커밋을 푸시하는 동안 지정된 자격 증명을 사용해야 합니다.