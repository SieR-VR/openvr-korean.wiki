`steam.exe`에서 구동되는 코드를 만들고 싶다면 `IVRWatchdogProvider`를 구현해야 합니다. 이는 SteamVR이 종료된 상태에서도 워치독 드라이버는 `steam.exe`가 실행되고 있다면 계속 돌아가기 때문입니다. 한가지 예를 들자면 `Init()` 함수 안에 HMD의 Wake-up 이벤트를 듣는 스레드를 구현하여 HMD를 썼을 때 특정한 동작이 실행되게 할 수도 있습니다. 샘플 드라이버에서 예시를 확인해보세요.

이 인터페이스를 구현하는 모든 드라이버는 32비트와 64비트 모두 빌드해야 합니다. 32비트로 동작하는 `steam.exe`가 워치독 드라이버를 로딩하기 때문입니다. (`vrserver.exe`가 로딩하는 것이 아님을 의미합니다.) 드라이버를 빌드할 때 Steam과 SteamVR을 모두 닫아야하는 이유도 여기에 있습니다.

32비트와 64비트 버전을 동시에 빌드하는 트릭으로는 Visual Studio의 **Build -> Batch Duild** 기능이 있습니다.

다음 이슈를 참고한다면 더 많은 정보를 얻을 수 있습니다: https://github.com/ValveSoftware/openvr/issues/1486