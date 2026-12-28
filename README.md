# SEMES Unity 2축 장비 시뮬레이터

SSAFY 15기 자율 프로젝트인 SEMES 기업 연계 비전 기반 2축 로봇 얼라인먼트 자동 보정 시스템에서 만든 **Y와 Θ 2축 장비의 Unity 시뮬레이터**입니다. 하드웨어 부품이 도착하기 전에 제어 코드가 설계한 대로 동작하는지 가상 공간에서 먼저 확인하는 가상 시운전을 목적으로 만들었고, 하드웨어가 갖춰진 뒤에는 같은 프로그램으로 실제 스테이지와 카메라에 연결해 보정 흐름을 확인했습니다. 프로젝트 기간은 2026.10.06부터 2026.11.18까지이며 6인 팀으로 진행했습니다.

## 담당 작업

- Unity 2축 장비 시뮬레이터 구현: 장비 3D 모델, 모의 STM32, 가상 카메라, 자동 보정 흐름 확인 화면
- 실제 파이 연동 중 발견한 사진 수신 시간 제한 문제 수정
- 제어 웹에 Unity WebGL 3D 칸 추가

## 기술 스택

- Unity 6000.6.8f1, C#, Unity WebGL, 장면 파일 없이 코드로 uGUI를 생성하는 구조
- 통신: 115200 8N1 및 CRC16/CCITT-FALSE 기반 STM32 시리얼 프레임, TCP 중계, MJPEG 영상과 사진 수신용 HTTP, SSE
- Python: Raspberry Pi 중계 프로그램, Flask 기반 제어 웹에 3D 탭 추가
- HTML, JavaScript

## 작동 로직

```mermaid
flowchart TB
    U["Unity 시뮬레이터<br/>App.cs"]

    subgraph ST["스테이지 연결: 연결과 설정 탭에서 선택"]
        M["모의 STM32<br/>Stage.cs MockStage"]
        L["실제 STM32 통신<br/>StageLink.cs LinkStage"]
        PB["라즈베리파이 중계<br/>PiBridge/pi_bridge.py"]
        S["STM32 스테이지"]
    end

    subgraph CM["카메라 연결: 연결과 설정 탭에서 선택"]
        SC["가상 카메라<br/>Views.cs SemesView, CameraLink.cs SimCam"]
        PC["파이 카메라 수신<br/>CameraLink.cs PiCam"]
        CAM["파이 카메라"]
    end

    subgraph WEB["제어 웹 3D 칸"]
        VW["제어 웹 verify_web<br/>verify_web_3d/app.py"]
        JS["웹 페이지<br/>viewer3d.js, YTViewer/index.html"]
        WG["Unity WebGL 3D 장비<br/>Viewer.cs"]
    end

    U -->|모의| M
    U -->|"USB COM 직접 또는 TCP"| L
    L -->|"시리얼 프레임 COM"| S
    L -->|"TCP 5555"| PB
    PB -->|"시리얼 115200"| S

    U -->|"렌더링"| SC
    U --> PC
    PC -->|"HTTP 8091 /video /settle"| PB
    PC -->|"HTTP /frame 120초"| PB
    PB -->|"picamera2"| CAM

    VW -->|"SSE /api/events 스테이지 위치"| JS
    JS -->|"SendMessage OnState"| WG
```

### 1. 제작 목적과 장비 모델

관련 파일: `Geo.cs`, `Rig.cs`

- 팀이 만든 스테이지의 웹 3D 도면 좌표를 Unity 좌표로 옮겨 장비 외관부터 구현했습니다.
- 출력 부품 STL 15개와 상자, 원기둥으로 장비 전체를 구성하고, 부품 23종마다 구매품과 출력품 여부, 위치, 고정 방법을 담은 설명 카드를 표시합니다.
- 도면 치수, 카메라 화각, QR 플레이트까지 307.8 mm 작업 거리, 행정 ±25 mm, Y 끝 스위치 ±22.4 mm 값을 상수로 넣어 실제 장비와 대조했습니다.
- 스테이지 위치를 받으면 Y 이동과 Θ 회전을 적용하고 끝 스위치 레버도 함께 움직입니다.
- 일반 PC에서 가볍게 동작하도록 Unity를 선택했습니다.

![실제 장비](docs/images/hardware_stage.jpg)

![Unity 시뮬레이터 보정 확인 화면](docs/images/unity_simulator.jpg)

### 2. 가상 카메라

관련 파일: `Views.cs`의 `SemesView`

- fx 4017.86, fy 4285.71, 해상도 3840×2160인 팀 `verify_web`의 알고리즘 입력 카메라 행렬로 장비 안에 가상 카메라를 배치했습니다.
- 알고리즘 입력 영상은 3840×2160 8bit 흑백으로 생성합니다.

![SEMES 실제 데이터 QR 사진](docs/images/semes_real_photo.jpg)

### 3. 모의 STM32

관련 파일: `Stage.cs`의 `MockStage`

- 펌웨어 0.3.1 동작을 모의 구현했습니다. 조회 명령은 바로 응답하고 `HOME`, `MOVE`, `STOP`, `SET_SPEED`는 `ACK` 또는 `NAK`를 돌려주며, `HOME`과 `MOVE`는 `DONE`으로 완료됩니다.
- 기본 속도 Y 100 µm/s와 Θ 1000 mdeg/s, 범위 Y 0~500 000 µm와 Θ ±10 000 mdeg, 약 1 mm/s 속도로 −Y 스위치를 탐색하는 Y 원점 복귀, Θ 수동 원점, Θ 백래시 0.023°를 반영했습니다.

### 4. 연동 전 절차 검증

관련 파일: `StageLink.cs`의 `RsProto`, `VerifyRunner.cs`, `App.cs`의 자동 점검

- `RsProto.SelfCheck`로 코드가 생성한 프레임이 통신 규약 문서의 예시 프레임과 일치하는지 자체 검사합니다. 대상은 `PING AA 55 01 01 01 00 75 F6`, `MOVE_REL`, CRC16 검사값 `0x29B1`입니다.
- `-ytselftest <폴더>` 옵션으로 실행하는 자동 점검은 자체 검사 → Y 원점 복귀 → Θ 원점 → 랜덤 시작 위치 이동 → 자동 보정 → 기록과 연결 화면 캡처 순서로 진행하고 결과를 해당 폴더에 남깁니다.
- 자동 보정은 흔들림 대기, 촬영, 추론, 보정 이동을 최대 20회 반복합니다. 매 회차에 알고리즘이 추론한 값과 `STATUS` 위치에서 센터를 뺀 스테이지의 실제 오차를 함께 기록하고, 기본값 기준 Y ±0.045 mm, Θ ±0.01° 허용 오차 안에 들어오면 종료합니다.
- 이동은 항상 −쪽 접근점을 거쳐 + 방향으로 진입해 백래시 방향을 통일합니다. 기본값 기준 Y 2 mm, Θ 1°인 한 번 이동 한도를 넘는 명령은 보내지 않고 정지합니다.

```mermaid
flowchart TD
    A["Y 원점 복귀, Θ 지금 자리를 0으로<br/>VerifyRunner HomeJob"] --> C["시작 위치로 이동<br/>랜덤 시작 위치 또는 지정 위치 버튼, −쪽 접근점 경유"]
    C --> B["센터 기준 사진 자동 촬영<br/>기준이 없거나 60분 지났을 때, 끝나면 원래 자리로 복귀"]
    B --> D["흔들림 대기<br/>Settle"]
    D --> E["촬영 3840×2160 흑백<br/>Capture"]
    E --> F["추론: 알고리즘 실행기 또는 모의 추론<br/>Observe"]
    F --> G{"추론값이 허용 오차 안인가<br/>Y ±0.045 mm, Θ ±0.01°"}
    G -->|"안"| H["완료<br/>converged"]
    G -->|"밖"| I{"이동량이 한 번 이동 한도 안인가<br/>Y 2 mm, Θ 1°"}
    I -->|"넘음"| J["이동하지 않고 정지<br/>RunError"]
    I -->|"안"| K["보정 이동<br/>−쪽 접근점 경유 후 + 방향"]
    K --> L{"회차가 최대 20회를 넘었는가"}
    L -->|"아니오"| D
    L -->|"예"| M["수렴하지 못함으로 종료<br/>max_trials"]
```

> 알고리즘 실행기가 없으면 실제 오차에 Y 0.008 mm, Θ 0.002° 잡음을 더한 모의 추론을 사용합니다. 실물 스테이지는 시뮬레이터 카메라로 보정하지 않도록 차단했습니다.

### 5. 실제 파이 연동과 사진 수신 시간 수정

관련 파일: `StageLink.cs`, `CameraLink.cs`, `PiBridge/pi_bridge.py`

- 스테이지는 Windows COM 포트를 통한 USB 직접 연결 또는 파이 경유 TCP 연결을 지원합니다. 응답이 100 ms 안에 없으면 같은 번호로 최대 3회 재전송하고, 이동 명령은 완료 응답이 늦어도 재전송하지 않습니다.
- 파이 카메라는 `pi_bridge.py`가 HTTP로 제공합니다. 영상은 `/video`, 흔들림 판정은 `/settle`, 알고리즘 입력 사진은 `/frame`, 상태 확인과 화면은 `/health`, `/view` 경로를 사용합니다.
- 하드웨어 담당 팀원이 실제 파이로 시험하자 사진 받기 단계가 30초 제한에 걸려 멈췄습니다. 브리지 기록에는 이동 완료가 남아 있어 스테이지 속도가 아니라 사진 전송 시간이 원인임을 확인했고, 실측 전송 시간이 20초에서 89초까지 달라 `/frame` 요청만 `PiCam.FRAME_TIMEOUT_S` 제한을 120초로 늘렸습니다. 나머지 요청은 30초로 유지했습니다.
- 120초를 넘기면 "파이 사진 받기 시간 초과" 안내 문구와 함께 정지합니다.

### 6. 제어 웹 3D 칸

관련 파일: `Viewer.cs`, `Assets/WebGLTemplates/YTViewer/index.html`, `verify_web_3d/`

- 하드웨어 없이도 제어 웹의 동작을 확인할 수 있도록 `verify_web` 제어 웹의 카메라 칸에 `3D 시뮬레이터` 탭을 추가했습니다.
- 웹 페이지가 `/api/events`로 받은 스테이지 위치를 Unity WebGL에 넘기면 3D 장비가 해당 위치와 각도에 맞춰 움직입니다. 장비에는 아무 명령도 보내지 않습니다.
- 이동 중에는 축별 이동량과 예상 시간으로 자세를 추정하고 끝나면 보고된 위치로 맞춥니다. `과장 ×10` 버튼으로 센터 대비 움직임을 10배 키워 확인할 수 있습니다.

![제어 웹의 3D 시뮬레이터 탭](docs/images/web_3d_tab.png)

## 폴더 역할

| 경로 | 역할 |
| --- | --- |
| `Assets/Scripts/App.cs` | 시작점, 장비와 카메라 및 화면 생성, 자동 점검, 부품 선택과 분해 보기 |
| `Assets/Scripts/Geo.cs`, `Rig.cs` | 좌표 변환, STL 읽기, 장비 3D 모델과 부품 설명 |
| `Assets/Scripts/Stage.cs` | 스테이지 인터페이스와 모의 STM32 |
| `Assets/Scripts/StageLink.cs` | 실제 STM32 통신 프레임, CRC, USB와 TCP |
| `Assets/Scripts/CameraLink.cs` | 가상 카메라와 파이 영상 수신 |
| `Assets/Scripts/VerifyRunner.cs` | 자동 보정 흐름, 알고리즘 실행기 연결, 설정과 기록 |
| `Assets/Scripts/Shell.cs`, `VerifyPage.cs`, `ConnectPage.cs`, `RefOverlay.cs`, `Ui.cs`, `WebUi.cs` | 보정 확인 화면, 연결과 설정 화면, 영상 위 윤곽 |
| `Assets/Scripts/Views.cs` | 3D 시점 조작, SEMES 카메라 화각 |
| `Assets/Scripts/Viewer.cs` | WebGL 기반 웹 3D 장비 화면 |
| `Assets/Scripts/Files.cs` | StreamingAssets 읽기, 웹 빌드는 미리 내려받기 방식 |
| `Assets/Editor/YTEditor.cs` | 장면 만들기, 화면 캡처, Windows 빌드, 웹 3D 빌드 메뉴 |
| `Assets/StreamingAssets/` | 부품 STL 15개, QR 플레이트 그림, 웹용 파일 목록 |
| `Assets/WebGLTemplates/YTViewer/` | 웹 3D 화면 페이지 |
| `PiBridge/pi_bridge.py` | 파이에서 STM32 시리얼을 TCP로, 카메라를 HTTP로 중계 |
| `verify_web_3d/` | 제어 웹에 3D 탭을 붙인 파일: `app.py`, `__main__.py`, `templates/index.html`, `static/viewer3d.js`, `static/viewer3d.css` |
| `ProjectSettings/`, `Packages/` | Unity 프로젝트 설정 |

## 실행

- **시뮬레이터만 보기**: Unity Hub에서 Unity 6000.6.8f1 버전으로 이 폴더를 열고 재생하면 모의 장비와 가상 카메라로 시작합니다. 시작 시 `App`이 자동으로 생성됩니다.
- **Windows 실행 파일**: `YT/실행 파일 빌드 (Windows)` 메뉴로 빌드합니다. 자동 점검은 `YT_StageSim.exe -ytselftest <결과 폴더>` 명령으로 실행합니다.
- **실제 장비 연결**: `연결과 설정` 탭에서 스테이지 연결 방식으로 모의, USB 직접, 라즈베리파이 경유 중 하나를 고르고, 카메라 연결 방식으로 시뮬레이터와 라즈베리파이 영상 중 하나를 고릅니다. 파이에서는 저장소 루트에서 `python PiBridge/pi_bridge.py --host 0.0.0.0` 명령으로 TCP 5555와 HTTP 8091 중계를 실행합니다. 이 프로그램은 팀 저장소의 `verify_web` 카메라 및 변환 모듈과 `demo_web`을 불러오므로 이 저장소만으로는 실행되지 않습니다. 주소 입력칸의 `YOUR_PI_IP`는 자리표시 값입니다.
- **알고리즘 실행기**: 이 저장소에는 포함하지 않았습니다. 실행기가 없으면 모의 추론으로 동작합니다.
- **웹 3D 칸**: `YT/웹 3D 빌드 (verify_web_3d)` 메뉴로 WebGL 빌드를 만들면 `verify_web_3d/viewer/` 경로로 복사됩니다. 이 폴더의 파일은 팀 `verify_web` 사본에 3D 탭을 붙인 부분이며, 나머지 파일은 팀 저장소의 `verify_web`을 `verify_web_3d` 이름으로 복사한 폴더에 겹쳐 두고 `python -m verify_web_3d serve --mode hardware --host 0.0.0.0` 명령으로 실행합니다. 화면 주소는 `http://<파이 IP>:8090`입니다.
