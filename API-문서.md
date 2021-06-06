# 둘러보기
OpenVR API는 특정 하드웨어 업체의 SDK에 의존하지 않고 가상 현실 세계와 상호 작용 할 수 있는 방법을 게임에 제공합니다. 또한 게임과 별개로 새로운 하드웨어나 소프트웨어의 지원을 추가할 수도 있습니다.

즉, 하나의 API만으로 모든 헤드셋(직접 만든 헤드셋도 마찬가지)에서 작동하게 만들 수 있습니다!

API는 순수 가상 함수만으로 이루어진 C++ 인터페이스 클래스들로 구성되어져 있습니다. 응용 프로그램이 초기화될 때 SDK의 헤더에 해당하는 인터페이스가 반환됩니다. 인터페이스 버전이 올라가도 이후 버전에서 모두 지원되므로 프로그램을 새 SDK로 업데이트 할 필요가 없습니다.

## 구체적인 실제 예시
OpenVR은 응용 프로그램과 드라이버의 두 계층으로 나뉩니다. OpenVR 응용 프로그램은 SteamVR과 통신합니다. 
또한 SteamVR은 OpenVR 드라이버와 통신합니다. (OpenVR 응용 프로그램은 OpenVR 드라이버보다 높은 수준에서 작동하게 됩니다.) 
따라서 프로그래머들은 OpenVR 응용 프로그램이나 OpenVR 드라이버를 만들어 SteamVR과 통신할 수 있습니다. (따라서 SteamVR이 오픈소스가 아니더라도 작동할 수 있습니다.)

### OpenVR 응용 프로그램
응용 프로그램의 실제 예로는 Unity로 만든 게임들이 있습니다.
Unity에서는 OpenVR API를 호출하여 컴퓨터에 연결된 VR 헤드셋의 위치와 방향 정보를 가져와 메인 카메라에 적용하고, 카메라 이미지를 OpenVR로 보내면 OpenVR에서 보정을 거친 후 헤드셋 화면에 표시해줍니다.
(Unity가 사용중인 헤드셋에 관계없이 대부분의 VR 헤드셋에서 작동하는 이유를 설명할 수 있습니다.) (SteamVR을 지원한다면 말이죠)

간단하고 직관적인 실험을 해보자면, 헤드셋의 위치를 콘솔로 출력하는 간단한 응용 프로그램을 만들 수도 있습니다.
응용 프로그램은 일반적으로 `vr::VR_Init()` 함수 호출로 시작합니다.

### OpenVR 드라이버
OpenVR 드라이버는 VR 장치를 SteamVR 시스템에 연결하는 소프트웨어입니다. 
헤드셋이나 컨트롤러와 같은 새 하드웨어 (또는 가상 하드웨어, 대표적으로 LIV)를 만들 때 드라이버를 만들어야합니다.
드라이버를 만들려면 `HmdDriverFactory()` 함수를 구현하고 `openvr_driver.h`를 포함해야합니다.

# 초기 설정
OpenVR API를 통해 게임이 VR 하드웨어에 연결되므로 자동으로 초기화되지 않습니다. API를 초기화하고 `vr::IVRSystem` 인터페이스에 엑세스하려면 `vr::VR_Init` 함수를 호출하세요.
하드웨어의 연결을 끊고 싶거나 `vr::IVRSystem` 인터페이스가 더 이상 필요하지 않다면 `vr::VR_Shutdown`을 호출하세요.

`vr::IVRSystem *vr::VR_Init(vr::HmdError *peError, vr::EVRApplicationType eApplicationType)`

`eApplicationType`은 다음과 같은 enum입니다.

- `VRApplication_Scene` - VR 환경을 그릴 3D 응용 프로그램
- `VRApplication_Overlay` - 오버레이 또는 대시보드 오버레이와만 상호 작용하는 응용 프로그램
- `VRApplication_Background` - 백그라운드에서 동작하는 응용 프로그램. 프로그램이 SteamVR을 실행하지 않으며, 다른 응용 프로그램에서 VR_Init을 호출하지 않으면 실패합니다.
- `VRApplication_Utility` - 위와 비슷하지만 하드웨어 없이도 응용 프로그램을 시작할 수 있습니다. 또한 IVRSettings 및 IVRApplications 인터페이스만 작동합니다. 이 응용 프로그램 유형은 설치 프로그램과 같은 프로그램 유형에 적합합니다.

이 호출은 게임이 다른 OpenVR API 메소드를 호출할 수 있도록 `vr::IVRSystem` 포인터를 반환합니다. 무언가 실패했을 경우에는 NULL을 반환하며 peError는 문제가 무엇인지를 나타내는 오류 코드로 설정됩니다. 발생한 오류가 없는 경우엔 `vr::VRInitError_None`을 반환하며 발생한 오류 코드에 대해서는 `vr::HmdError(vr)` Enum을 참조하세요.

`void vr::VR_Shutdown()`

VR 하드웨어에 대한 연결을 종료하고 OpenVR API를 정리합니다. `vr::VR_Init`에 의해 반환된 `vr::IVRSystem` 포인터는 이 함수 호출 이후엔 유효하지 않습니다.

# 인터페이스

API는 vr 네임스페이스 안에 정의된 6개의 기본 인터페이스로 분류됩니다.

- IVRSystem - 디스플레이, 왜곡, 트래킹, 컨트롤러, 이벤트에 엑세스를 위한 메인 인터페이스
- IVRChaperone - 샤프론 및 소프트 & 하드 바운드에 대한 엑세스를 제공합니다.
- IVRCompositor - 응용 프로그램이 VR 컴포지터를 통해 3D 컨텐츠를 렌더링할 수 있도록 합니다.
- IVROverlay - 응용 프로그램이 VR 오버레이를 통해 2D 컨텐트를 렌더링할 수 있도록 합니다.
- IVRRenderModels - 응용 프로그램이 모델을 렌더링 할 수 있도록 합니다.
- IVRScreenshots - 응용 프로그램이 스크린 샷을 요청하고 제출할 수 있게 합니다.
- IVRInput - 응용 프로그램이 호출 가능한 입력(및 입력 세트) 를 정의하고 접근할 수 있도록 하여 사용할 수 있는 디바이스와 사용자 정의 바인딩을 작성, 편집 및 공유할 수 있습니다.

# 추가 기능

`bool vr::VR_IsHmdPresent()`

시스템에 HMD가 있다고 판단하는 경우 true를 리턴합니다. 이 기능은 HMD가 있는지 확인하기 위에 VR_Init을 호출하는 것 보다 훨씬 빠릅니다. HMD를 가진 사용자에게만 사용하려는 UI가 있는 경우 이 함수를 사용하세요.

`bool vr::VR_IsRuntimeInstalled()`

OpenVR 런타임이 시스템에 설치되어 있으면 true를 리턴합니다.

`char *vr::VR_RuntimePath()`

OpenVR 런타임이 설치된 위치를 반환합니다.

`const char *VR_GetVRInitErrorAsSymbol( vr::EVRInitError error )`

이 함수는 vr :: EVRInitError 열거형 값을 문자열로 반환합니다. VR_Init() 호출 여부에 관계없이 언제든지 호출 할 수 있습니다. 

`void *VR_GetGenericInterface( const char *pchInterfaceVersion, vr::EVRInitError *peError )`

OpenVR에서 이름으로 인터페이스를 요청합니다. 인터페이스를 찾을 수 없다면 NULL을 반환하고 peError에서 오류를 전달합니다. vr::VR_Init()이 호출되지 않았다면 항상 NULL을 리턴합니다.

`bool VR_IsInterfaceVersionValid( const char *pchInterfaceVersion )`

설치된 런타임에서 인터페이스 이름과 버전을 지원하면 true를 반환합니다.