### 6.1.4 조작 순서

스폿팩이 포함된 정식 버전에서는 별도 설치 없이 아래 순서로 용접기 인터페이스를 설정합니다.

1. 로봇 제어기와 용접기 사이의 **DeviceNet 통신**을 설정합니다. 자세한 내용은 [산업용 통신 기능 설명서](https://hrbook-hrc.web.app/#/view/doc-industrial-communication/ko-${cont_model}/README?cont_model=${cont_model})를 참고하십시오.
2. 제어기의 스폿용접 설정에서 건에 사용할 **용접기 인터페이스**를 설정합니다.
3. <strong>시스템 → 응용 파라미터 → 스폿용접 → 용접기 인터페이스 (SPOTPAK)</strong>로 이동합니다. [설정 파일 가져오기](../6-2-spotpak-functions/6-2-1-data-management/1-specfile.md)에서 해당 용접기의 통신 상태를 확인하고 특성정보를 가져옵니다.
4. [프로그램](../6-2-spotpak-functions/6-2-2-data-setting-monitoring/1-program.md)에서 필요한 용접조건을 조회하거나 변경합니다. 설정을 변경하기 전에 로봇과 용접 작업을 정지하십시오.
5. 필요한 경우 제어기의 **용접기 신호 입출력**에서 신호를 설정하고, 타이머 사양에 맞게 PLC 프로그램과 로봇 프로그램(JOB)을 작성합니다.

용접기 에러 이력을 사용하려면 [에러 감지 및 이력](../6-3-spotpak-error/1-error-history.md)을 참고하여 용접기별 에러 감지 주소를 설정하십시오.
