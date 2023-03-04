CanvasItemMaterial 클래스 설명
# 링크
 - https://docs.godotengine.org/en/3.5/classes/class_canvasitemmaterial.html#class-canvasitemmaterial
# 상속
 - Material < Resource < Reference < Object

# 설명
 - CanvasItem 들을 위한 머티리얼
 - CanvasItemMaterials는 CanvasItem과 관련된 텍스처를 수정하는 수단을 제공합니다.
   텍스처의 블렌드 및 조명 동작을 설명하는 데 특화되어 있습니다. ShaderMaterial을 사용하여 CanvasItem과 머티리얼의 상호 작용을 보다 완전하게 customize 가능합니다.
   
# 프라퍼티
 - BlendMode blend_mode : 머티리얼의 렌더링이 기본 텍스처에 적용되는 방식입니다. 기본값 0
   BLEND_MODE_MIX = 0  : Mix 블렌딩 모드. 색상은 알파(불투명도) 값과 무관하다고 가정합니다.
   BLEND_MODE_ADD = 1 : Additive 블렌딩 모드. 
   BLEND_MODE_SUB = 2 : Subtractive 블렌딩 모드.
   BLEND_MODE_MUL = 3 : Multiplicative 블렌딩 모드
   BLEND_MODE_PREMULT_ALPHA = 4 :  Mix 블렌딩 모드. 색상은 알파(불투명도) 값으로 미리 곱해지는 것으로 간주됩니다.
 - LightMode light_mode : 머티리얼이 라이팅에 반응하는 방식. 기본값 0
   LIGHT_MODE_NORMAL = 0 :  빛과 빛에 민감하지 않은 머티리얼 속성을 모두 사용하여 머티리얼을 렌더링합니다.
   LIGHT_MODE_UNSHADED = 1 : 빛이 없는 것처럼 머티리얼(재질)을 렌더링합니다
   LIGHT_MODE_LIGHT_ONLY = 2 : 빛만 있는 것처럼 재료를 렌더링합니다.
 - int particles_anim_h_frames : Particles2D 또는 CPUParticles2D의 텍스처로 할당된 스프라이트 시트의 열 수입니다.
   참고: 이 속성은 particle_animation이 true인 경우에만 에디터에서 사용되고 표시됩니다.
 - bool particles_anim_loop : 참이면 파티클 애니메이션이 반복됩니다. 
   참고: 이 속성은 particle_animation이 true인 경우에만 에디터에서 사용되고 표시됩니다.
 - int particles_anim_v_frames : Particles2D 또는 CPUParticles2D의 텍스처로 할당된 스프라이트 시트의 행 수입니다.
   참고: 이 속성은 particle_animation이 true인 경우에만 에디터에서 사용되고 표시됩니다.
 - bool particles_animation : true인 경우 Particles2D 및 CPUParticles2D 노드에 할당될 때 스프라이트 시트 기반 애니메이션 기능을 활성화합니다. (기본값 false)
   애니메이션을 재생하려면 ParticlesMaterial.anim_speed 또는 CPUParticles2D.anim_speed도 양수 값으로 설정해야 합니다.
   이 속성(및 이에 의존하는 다른 particle_anim_* 속성)은 다른 유형의 노드에 영향을 주지 않습니다.