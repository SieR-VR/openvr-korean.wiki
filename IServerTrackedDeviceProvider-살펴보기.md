`IServerTrackedDeviceProvider`는 vrserver에서 요청됩니다. 또한 추적 기기에 대한 트래킹 혹은 다른 정보들을 vrserver에 제공합니다. 이 클래스는 **무조건** DLL에 구현되어야 합니다.

`HmdError Init( IDriverLog *pDriverLog, vr::IServerDriverHost *pDriverHost, const char *pchUserDriverConfigDir, const char *pchDriverInstallDir )`

드라이버를 초기화합니다. 이 함수는 다른 함수들이 호출되기 전에 가장 먼저 호출되어야 합니다. 만일 Init 함수가 HmdError_None이 아닌 다른 어떤 것을 반환한다면 드라이버 DLL은 언로드됩니다.

- pchUserDriverConfigDir - 드라이버가 유저 컨피그 파일을 저장할 위치의 절대경로입니다.
- pchDriverInstallDir - 드라이버 루트 경로의 절대경로입니다.

`void Cleanup()`

드라이버가 언로드되기 전에 정리합니다.

`uint32_t GetTrackedDeviceCount()`

이 드라이버가 관리하는 물리적으로 연결된 기기들의 숫자를 반환합니다. 처음에 드라이버 추적 기기 리스트를 초기화하는 데 사용됩니다.

`ITrackedDeviceServerDriver *GetTrackedDeviceDriver( uint32_t unWhich )`

한 개의 추적 기기 인터페이스를 반환합니다.

`ITrackedDeviceServerDriver* FindTrackedDeviceDriver( const char *pchId )`

시리얼 넘버로 구분되는 한 개의 추적 기기 인터페이스를 반환합니다.

`void RunFrame()`

서버 메인 루프에서 무엇을 해야 할지를 결정합니다. 이는 드라이버에 메인 스레드가 필요하지 않도록 하는 데 유용할 수 있습니다.