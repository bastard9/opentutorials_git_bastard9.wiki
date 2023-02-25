[Tween]
# 상속
 - Node < Object
# 설명
 - https://docs.godotengine.org/en/stable/classes/class_tween.html
 - 시간 경과에 따라 노드의 속성을 부드럽게 애니메이션화합니다.
 - Tween 은 수치 프라퍼티가 값 범위에 대해 보간되어야 하는 애니메이션에 유용합니다. 트윈이라는 이름은 키프레임을 지정하고 컴퓨터가 키프레임 사이에 나타나는 프레임을 보간하는 애니메이션 기술인 인비트윈(in-betweening)에서 유래했습니다.
 - 최종 값을 미리 알지 못하는 애니메이션에는 Tween이 AnimationPlayer보다 더 적합합니다. 예를 들어, 동적으로 선택된 카메라 확대/축소 값을 보간하는 것은 Tween 노드에서 가장 잘 수행됩니다. AnimationPlayer 노드로 동일한 작업을 수행하는 것은 어려울 것입니다.
 - 다음은 2D 노드가 두 위치 사이를 부드럽게 이동하도록 하는 간단한 사용 예입니다.
   ~~~
   var tween = get_node("Tween")
   tween.interpolate_property($Node2D, "position",
        Vector2(0, 0), Vector2(100, 100), 1,
        Tween.TRANS_LINEAR, Tween.EASE_IN_OUT)
   tween.start()
   ~~~
 - 많은 메서드에는 위의 "position"와 같은 속성 이름이 필요합니다. 인스펙터에서 속성 위로 마우스를 가져가면 올바른 속성 이름을 찾을 수 있습니다
 - 또한 "property:component"(예: position:x)를 사용하여 속성의 구성 요소를 직접 제공할 수도 있습니다. 이 경우 특정 구성 요소에만 적용됩니다.
 
# 메서드
 - bool start ( ) : 트윈을 시작합니다. 이 전후에 애니메이션을 정의할 수 있습니다.
 - bool stop ( Object object, String key="" ) : object와  property/method 쌍이 있는 경우 트윈을 중지합니다. 기본적으로 key를 지정하지 않는 한 모든 트윈이 중지됩니다.
 - bool stop_all ( ) : 모든 트윈 애니메이션을 중지합니다.
 - bool interpolate_property ( Object object, NodePath property, Variant initial_val, Variant final_val, float duration, TransitionType trans_type=0, EaseType ease_type=2, float delay=0 )
   delay 초 후에, duration 기간동안 initial_val 값에서부터 final_val 값까지 object의 property 를 애니메이션합니다. initial_val 을 null로 하면 property의 초기값이 사용됩니다. 
   trans_type 에는 TransitionType 을 사용하고, ease_type 에는 EaseType 을 사용합니다. 이 값은 보간의 타이밍과 방향을 제어합니다. 자세한 내용을 설명을 참고하세요.
 - bool interpolate_callback ( Object object, float duration, String callback, Variant arg1=null, Variant arg2=null, Variant arg3=null, Variant arg4=null, Variant arg5=null, Variant arg6=null, Variant arg7=null, Variant arg8=null )
   duration 시간 후에 object의 callback 함수를 호출합니다. arg1~arg5 까지는 콜백에 전달할 인수입니다. 
 - bool interpolate_deferred_callback ( Object object, float duration, String callback, Variant arg1=null, Variant arg2=null, Variant arg3=null, Variant arg4=null, Variant arg5=null, Variant arg6=null, Variant arg7=null, Variant arg8=null )
   메인스레드에서 duration 시간 후에 object의 callback 함수를 호출합니다. arg1~arg5 까지는 콜백에 전달할 인수입니다. 

[Timer]
# 상속
 - Node < Object
# 설명
 - https://docs.godotengine.org/en/stable/classes/class_timer.html
 - 지정된 시간을 카운트다운하고 0에 도달하면 signal을 내보냅니다. repeat 또는 one-shot 모드
 - 참고: 노드를 인스턴스화하지 않고 원샷 타이머를 만들려면 SceneTree.create_timer를 사용하세요
# 시그널
 - timeout ( ) :타이머가 0에 도달하면 발생합니다.
# 프라퍼티
 - bool autostart
   참이면 장면 트리에 들어갈 때 타이머가 자동으로 시작됩니다.
   참고: 이 속성은 타이머가 장면 트리에 들어가 시작되면 자동으로 false로 설정됩니다.
 - bool one_shot : 참이면 타이머가 0에 도달하면 중지합니다. 기본값(false) 거짓이면 다시 시작합니다.
 - bool paused : 참이면 타이머가 일시 중지되고 start가 호출되더라도 다시 일시 중지가 해제될 때까지 처리되지 않습니다.
 - TimerProcessMode process_mode : TIMER_PROCESS_PHYSICS = 0 --- 각 프레임에서 물리 단계 동안 타이머를 업데이트합니다(고정 프레임 속도 처리). TIMER_PROCESS_IDLE = 1 --- 각 프레임의 유휴 시간 동안 타이머를 업데이트합니다.
 - float time_left : 타이머의 남은 시간(초)입니다. 타이머가 비활성화되면 0을 반환합니다. 참고: 이 값은 설정할 수 없습니다. 타이머의 남은 시간을 변경하려면 start() 메서드을 사용하십시오.
 - float wait_time : 대기 시간(초)입니다.(기본값 1.0)
   타이머는 최대 렌더링된 프레임당 한 번만 방출할 수 있습니다(또는 process_mode가 TIMER_PROCESS_PHYSICS인 경우 물리 프레임당 한 번).
   이는 매우 짧은 대기 시간(0.05초 미만)이 렌더링된 프레임 속도에 따라 상당히 다른 방식으로 작동함을 의미합니다
   대기 시간이 매우 짧은 경우 타이머 노드를 사용하는 대신 스크립트에서 프로세스 루프를 사용하는 것이 좋습니다.
# 메서드
 - bool is_stopped ( ) const : 타이머가 중지되면 true를 반환합니다
 - void start ( float time_sec=-1 ) : 타이머를 시작합니다. time_sec > 0인 경우 wait_time을 time_sec로 설정합니다. 이렇게 하면 남은 시간도 wait_time으로 재설정됩니다.
   참고: 이 메서드는 일시 중지된 타이머를 다시 시작하지 않습니다. paused 프라퍼티를 참조하십시오.
 - void stop ( ) 타이머를 중지합니다. 