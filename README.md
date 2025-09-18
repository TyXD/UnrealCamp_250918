---

# 🎮 [내일배움캠프 언리얼엔진] 게임의 지휘자, GameMode와 Character 구현

> ## **학습 키워드**
>
> *   `GameMode`: 게임의 규칙과 흐름을 총괄하는 컨트롤 타워.
> *   `Pawn` vs `Character`: 조종 가능한 액터의 기본형과 인간형 특화 클래스.
> *   `DefaultPawnClass`: 게임 시작 시 스폰될 기본 플레이어 캐릭터 지정.
> *   `Skeletal Mesh`: 뼈대(Skeleton)를 가진 3D 모델로, 애니메이션에 필수적.
> *   `SpringArmComponent`: 3인칭 카메라의 거리와 충돌을 관리하는 카메라 암.
> *   `CameraComponent`: 플레이어의 시점을 결정하는 실제 카메라.

<br>

---

## **1. GameMode : 게임 관리자**

---

### 1️⃣ **GameMode란?**

**GameMode**는 게임의 전반적인 규칙과 흐름을 관리하는, 보이지 않는 **컨트롤 타워**와 같은 핵심 클래스입니다. 

싱글 플레이 게임에서는 이 GameMode가 서버와 클라이언트의 구분 없이 게임 전체를 제어합니다.

> **GameMode의 주요 책임**
> *   **플레이어 스폰**: 어떤 캐릭터(`Pawn` 또는 `Character`)를 플레이어에게 할당하고 월드에 스폰할지 결정합니다.
> *   **컨트롤러 지정**: 플레이어의 입력(키보드, 마우스 등)을 처리할 `PlayerController`를 지정합니다.
> *   **게임 규칙 정의**: 점수 계산, 승패 조건, 타이머 등 게임 플레이의 핵심 규칙을 관리합니다.

각 레벨마다 다른 규칙을 적용하고 싶다면, 레벨별로 다른 GameMode를 지정하여 유연하게 게임을 설계할 수 있습니다.

### 2️⃣ **GameMode 클래스 생성 및 적용**

*   **GameMode vs GameModeBase**
    > `GameModeBase`는 가장 기본적인 기능만 담고 있는 경량화된 클래스입니다.
    >
    > 반면 `GameMode`는 `GameModeBase`를 상속받아 멀티플레이 매치 상태 관리 등 더 많은 기능을 내장하고 있습니다.
    >
    > 복잡한 기능이 필요 없다면 `GameModeBase`로 시작하는 것이 좋은 방법입니다.

*   **C++ 클래스 생성 및 블루프린트화**
    1.  언리얼 에디터의 **Tools > New C++ Class** 메뉴에서 `GameMode`를 부모 클래스로 선택하고,
      
        `MyGameMode`와 같은 이름으로 클래스를 생성합니다.
        
    2.  생성된 C++ 클래스를 콘텐츠 브라우저에서 우클릭하여 **Create Blueprint class based on...** 메뉴로 

        `BP_MyGameMode`라는 블루프린트 클래스를 만듭니다. 

        C++로 뼈대를 만들고 블루프린트로 세부 설정을 관리하는 것이 일반적인 방식입니다.

*   **GameMode 적용하기**
    > **프로젝트 전역 설정**: **Project Settings > Maps & Modes**에서
    >
    >  `Default GameMode`를 `BP_MyGameMode`로 지정하면, 모든 레벨의 기본 게임 모드가 됩니다.
    >
    > **레벨별 설정**: **World Settings** 창의 `GameMode Override`에서
    >
    > 특정 레벨에만 적용할 게임 모드를 지정할 수 있습니다.
    >
    > 이 설정은 전역 설정보다 우선순위가 높습니다.

<br>

---

## **2. Pawn과 Character: 플레이어의 아바타**

---

### 1️⃣ **Pawn 클래스란?**

**Pawn**은 플레이어나 AI에 의해 **"소유(Possess)"**될 수 있는 가장 기본적인 액터입니다. 

즉, 월드 내에서 조종 가능한 모든 것의 시초가 되는 클래스입니다.

> Pawn은 이동, 충돌, 중력과 같은 기능이 기본적으로 포함되어 있지 않습니다.
>
> 이 때문에 비행기, 드론, 혹은 자유롭게 움직이는 관전 카메라처럼
>
> 기존의 걷는 방식에서 완전히 벗어난 특별한 움직임을 구현할 때 매우 유용합니다.

### 2️⃣ **Character 클래스란?**

**Character**는 Pawn을 상속받아 **'이족보행'**에 특화된 기능을 미리 구현해놓은 매우 편리한 클래스입니다.

> `CharacterMovementComponent`라는 핵심 컴포넌트가 내장되어 있어,
>
> 걷기, 달리기, 점프, 경사로 이동, 네트워크 동기화 등 인간형 캐릭터에 필요한 대부분의 기능이 이미 준비되어 있습니다.
>
> 그래서 일반적인 플레이어 캐릭터를 만들 때는 Character 클래스를 사용하는 것이 개발 시간을 크게 단축시켜 줍니다.

<br>

---

## **3. Character 클래스 구현하기**

---

### 1️⃣ **Character 클래스 생성 및 기본 컴포넌트**

`Character`를 부모로 하는 `MyCharacter` C++ 클래스를 생성하고, 이를 기반으로 `BP_MyCharacter` 블루프린트를 만듭니다. 

블루프린트를 열어보면 다음과 같은 기본 컴포넌트들이 이미 구성되어 있습니다.

*   **`CapsuleComponent`**: 캐릭터의 충돌 범위를 담당하는 캡슐 모양의 콜리전입니다.
*   **`SkeletalMeshComponent`**: 뼈대(Skeleton)가 내장된 3D 모델과 애니메이션을 담당합니다.
*   **`CharacterMovementComponent`**: 캐릭터의 모든 물리적인 이동 로직을 처리하는 핵심 컴포넌트입니다.

### 2️⃣ **스켈레탈 메시 설정 및 조정**

캐릭터의 외형을 담당하는 **Skeletal Mesh**를 설정하는 것은 매우 중요합니다.

1.  `BP_MyCharacter` 블루프린트에서 `Mesh` 컴포넌트를 선택하고, 

    **Details** 패널에서 원하는 **Skeletal Mesh** 애셋(예: `SKM_Manny`)을 할당합니다.

2.  **방향 조정**: 언리얼 엔진의 기본 '앞' 방향은 **X축(빨간색 화살표)**입니다. 

    메시가 다른 방향을 보고 있다면, 메시 컴포넌트의 **Rotation Z(Yaw)** 값을 `-90`으로 조정하여 정면을 바라보게 합니다.

3.  **위치 및 크기 조정**: 캐릭터의 발이 `CapsuleComponent`의 바닥에 맞도록 메시의 **Location Z** 값을 내리고, 

    캡슐의 크기(`Half Height`, `Radius`)를 캐릭터 모델에 맞게 조절하여 충돌이 자연스럽게 발생하도록 합니다.

### 3️⃣ **3인칭 카메라 추가하기**

3인칭 시점을 위해 캐릭터 뒤를 따라다니는 카메라를 추가합니다.

*   **`MyCharacter.h` (헤더 파일)**
    ```cpp
    #pragma once
    
    #include "CoreMinimal.h"
    #include "GameFramework/Character.h"
    #include "MyCharacter.generated.h"
    
    // 헤더 파일의 의존성을 줄이기 위해 전방 선언을 사용합니다.
    class USpringArmComponent;
    class UCameraComponent;
    
    UCLASS()
    class MYPROJECT_API AMyCharacter : public ACharacter
    {
    	GENERATED_BODY()
    
    public:
    	AMyCharacter();
    
    protected:
    	// 카메라를 캐릭터에 고정하고 거리를 유지하는 '카메라 암'
    	UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "Camera")
    	USpringArmComponent* SpringArmComp;
    
    	// 플레이어의 시점이 되는 실제 카메라
    	UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "Camera")
    	UCameraComponent* CameraComp;
    };
    ```

*   **`MyCharacter.cpp` (소스 파일)**
    ```cpp
    #include "MyCharacter.h"
    #include "Camera/CameraComponent.h"
    #include "GameFramework/SpringArmComponent.h"
    
    AMyCharacter::AMyCharacter()
    {
    	// 스프링 암 생성 및 설정
    	SpringArmComp = CreateDefaultSubobject<USpringArmComponent>(TEXT("SpringArm"));
    	SpringArmComp->SetupAttachment(RootComponent); // 루트(캡슐)에 부착
    	SpringArmComp->TargetArmLength = 300.0f; // 카메라와의 거리
    	SpringArmComp->bUsePawnControlRotation = true; // 컨트롤러 회전에 따라 암이 회전하도록 설정
    
    	// 카메라 생성 및 설정
    	CameraComp = CreateDefaultSubobject<UCameraComponent>(TEXT("Camera"));
    	CameraComp->SetupAttachment(SpringArmComp); // 스프링 암의 끝에 부착
    	CameraComp->bUsePawnControlRotation = false; // 카메라는 암의 회전을 따르므로 자체 회전은 비활성화
    }
    ```

### 4️⃣ **GameMode와 Character 연결하기**

마지막으로, 게임이 시작될 때 우리가 만든 `MyCharacter`가 자동으로 스폰되도록 `MyGameMode`에 설정합니다.

*   **`MyGameMode.cpp` (소스 파일)**
    ```cpp
    #include "MyGameMode.h"
    #include "MyCharacter.h" // 생성할 캐릭터 클래스 헤더 포함
    
    AMyGameMode::AMyGameMode()
    {
        // DefaultPawnClass를 우리가 만든 캐릭터 클래스로 지정합니다.
        // 실제 게임에서는 BP 클래스를 지정하는 것이 더 유연합니다.
        // DefaultPawnClass = AMyCharacter::StaticClass(); 
    }
    ```
>
>
> C++ 코드에서 `DefaultPawnClass`를 직접 지정하는 것보다, 비워두고 `BP_MyGameMode` 블루프린트의 **Details** 패널에서
>
> `BP_MyCharacter`를 지정하는 것이 더 유연하고 좋습니다.
>
> 이렇게 하면 코드 수정 없이도 기본 캐릭터를 쉽게 교체할 수 있습니다.

이제 레벨에 **Player Start** 액터를 배치하고 게임을 실행하면, 

설정한 메시와 카메라를 가진 3인칭 캐릭터가 스폰되는 것을 확인할 수 있습니다. 

입력 설정이 없어 카메라가 움직이지는 않지만, 게임의 주인공을 월드에 등장시키는 첫 단계를 완료 하였습니다.

---

#언리얼엔진 #GameMode #Character #CPP #내일배움캠프
