# [2017] C 언어로 제작한 2인용 대전 테트리스 (2-Player Versus Tetris)

> **작성자**: RpaisXol 
> **태그**: `#C언어` `#게임개발` `#Raylib` `#자료구조` `#물리엔진` `#절차적사운드` `#Docker` `#포트폴리오`  
> **프로젝트 소스 코드**: [GitHub Repository / Local Project](file:///d:/C_project_2_Player_Tetris)

---
## 1. Introduction

C 언어로 만든 개인 프로젝트는 흔히 검은 콘솔 창에서 글자만 주고받는 과제 수준에 머무르는 경우가 많습니다. 또한 그래픽이나 효과음을 넣더라도, 다른 PC로 옮기면 DLL 파일이나 오디오 파일이 빠져 실행되지 않는 불편함이 자주 발생합니다.

본 프로젝트는 이러한 한계를 해결하고, **C 언어(C99)와 Raylib 6.0만으로 친구와 한 키보드에서 바로 대결할 수 있는 2인용 실시간 대전 테트리스**를 개발한 개인 프로젝트이다.

외부 라이브러리 설치나 별도 사운드 파일 없이 **2.1MB짜리 실행 파일(`tetris_2player.exe`) 하나만으로 즉시 실행**할 수 있으며, Windows가 아닌 환경에서도 웹 브라우저로 시연할 수 있도록 **Docker(noVNC) 기반 실행 환경**까지 함께 구성했습니다.

![[C Language Project-1797834169264.webp]]

---

## 2. 개발 배경 및 필요성

1. C언어의 문법을 전반적으로 사용
- 구조체, 포인터, 2차원 배열, 메모리 관리, 바이너리 파일 입출력 같은 C언어 개념을 전반적으 로 사용해 실제 동작하는 2D 그래픽 게임 구조 안에서 게임 구현

2.  배포 시 발생하는 파일 누락 문제 해결
-  `raylib.dll`이나 `.wav` 파일 경로 문제로 실행이 막히는 일을 없애기 위해, 라이브러리 정적 링크 제공

---
## 3. 전체 아키텍처 및 파일 구성 (Project Structure)

```
d:/C_project_2_Player_Tetris/
├── src/
│   ├── main.c              # 메인 루프, 상태 머신(State Machine), 이벤트 라우팅
│   ├── common.h            # 공통 상수, 해상도(1280x720), 색상 팔레트, 열거형 정의
│   ├── piece.h / piece.c   # 7가지 테트로미노 모양, 7-Bag 무작위 셔플, SRS 벽차기 오프셋
│   ├── board.h / board.c   # 10x20 보드 충돌 검사, 고스트 피스, 라인 삭제, 가비지 처리
│   ├── player.h / player.c # 1P/2P 독립 상태, DAS/ARR 키 입력, 스코어/레벨/공격력 계산
│   ├── particles.h / .c    # 인게임 파티클 시스템 (하드드롭 충격 먼지, 라인 삭제 스파크)
│   ├── fireworks.h / .c    # 승리 축하 다단계 폭죽 물리 시뮬레이션 (로켓, 폭발, 컨페티)
│   ├── sound.h / sound.c   # 순수 C 절차적 오디오 합성 (11가지 사운드 이펙트 자체 생성)
│   ├── records.h / .c      # 누적 승리 수, 총 경기 수 바이너리 파일 영구 저장/로드
│   └── ui.h / ui.c         # 3D 베벨 블록 렌더링, HUD, 승리 배너, 재도전 모달
├── tests/
│   └── test_tetris.c       # 자동화 단위/통합 테스트 (38개 전 항목 통과)
├── vendor/
│   └── raylib-6.0_win64_mingw-w64/  # 정적 링크용 Raylib 헤더 및 라이브러리
├── Dockerfile              # noVNC 기반 웹 브라우저 스트리밍 Docker 빌드 파일
├── docker-compose.yml      # 원클릭 컨테이너 실행 설정
├── Makefile                # GCC MinGW 빌드용 Makefile
├── build.bat               # 원클릭 Windows 빌드 배치 파일
├── run.bat                 # 원클릭 게임 실행 배치 파일
├── README.md               # 프로젝트 기술서
└── tetris_2player.exe      # 최종 단독 배포용 실행 파일 (2.1MB)
```

### 시스템 데이터 흐름도 (Data Flow Diagram)

```mermaid
flowchart TD
    UserInput["키보드 입력 (1P: WASD / 2P: 방향키)"] --> PlayerModule["Player 모듈 (player.c)"]
    PlayerModule -->|"DAS / ARR 가속"| Movement["이동 및 SRS 회전"]
    Movement -->|"충돌 검사"| BoardModule["Board 모듈 (board.c)"]
    
    BoardModule -->|"라인 완성 감지"| LineClear["라인 삭제 & 스코어 갱신"]
    LineClear -->|"공격 라인 발생"| GarbageRoute{"가비지 라우팅"}
    
    GarbageRoute -->|"내 대기 가비지 존재 시"| Counter["내 가비지 상쇄 (Cancel)"]
    GarbageRoute -->|"잉여 공격 라인"| OpponentBoard["상대방 보드 가비지 추가"]
    
    LineClear -->|"스파크 효과"| ParticleModule["Particles 모듈 (particles.c)"]
    LineClear -->|"효과음 재생"| SoundModule["Sound 모듈 (sound.c)"]
    
    BoardModule -->|"천장 도달 (Top Out)"| GameOver["라운드 종료 판정"]
    GameOver -->|"전적 누적"| RecordsModule["Records 모듈 (records.c) -> records.dat"]
    GameOver -->|"축하 모드 전환"| FireworksModule["Fireworks 모듈 (fireworks.c)"]
    GameOver -->|"대화형 모달"| UIModule["UI 모달 (ui.c) -> Yes/No 선택"]
```

---
## 3. 사용 기술 및 프로젝트 구조
### 사용 기술 스택

| 구분    | 사용 기술 및 버전                                  | 역할                                    |
| ----- | ------------------------------------------- | ------------------------------------- |
| 언어    | **C (ISO C99)**                             | 게임 전체 규칙, 물리 연산, 오디오 생성, 파일 입출력       |
| 프레임워크 | **Raylib 6.0.0** (`win64_mingw-w64`)        | 2D 화면 렌더링(OpenGL), 키보드/마우스 입력, 오디오 재생 |
| 컴파일러  | **MSYS2 UCRT64 GCC 15.2.0**                 | 64비트 Windows 단일 실행 파일 정적 링크 빌드        |
| 배포 환경 | **Docker (`debian:bookworm-slim`) + noVNC** | Xvfb 가상 화면과 웹소켓을 통한 브라우저 원격 실행        |
| 개발 도구 | **VS Code** (`.vscode/` 빌드·GDB 디버깅 연동)      | 단축키(`F5`) 원클릭 컴파일 및 중단점 디버깅           |

### 아키텍처 및 모듈 구성

C 언어에는 클래스(`class`) 문법이 없기 때문에, 한 파일에 코드를 몰아넣지 않고 **역할별로 10개의 모듈(`.h` / `.c`)**로 분리했습니다.

- **게임 규칙 (`piece`, `board`, `records`)**: 화면 렌더링과 완전히 분리하여, 창을 띄우지 않고도 단위 테스트를 자동으로 실행할 수 있는 구조로 설계

- **플레이어 조율 (`player`)**: `Player` 구조체 하나로 1P와 2P의 보드·키 설정·점수를 중복 코드 없이 독립 관리

- **화면 및 연출 (`ui`, `particles`, `fireworks`, `sound`)**: 계산된 게임 상태를 받아 2D 보드, 스파크, 폭죽, 효과음 출력

- **메인 루프 (`main`)**: 60FPS 고정 루프와 상태 머신(`카운트다운 → 대전 중 → 승리 폭죽 및 재도전`) 제어

```text

키보드 입력 (1P: WASD / 2P: 방향키)

   └─▶ player.c (DAS/ARR 이동 · SRS 회전 · 공격력 계산)

          ├─▶ board.c (충돌 검사 · 줄 삭제 · 방해 줄 상쇄)

          ├─▶ particles.c / sound.c (스파크 효과 · 코드 생성 효과음)

          └─▶ 한쪽 천장 도달 (Top Out)

                 ├─▶ records.c (records.dat 누적 승수 저장)

                 ├─▶ fireworks.c (승리 축하 폭죽 · 꽃가루 연출)

                 └─▶ ui.c (승리 배너 · [Y] 다시 하기 / [N] 종료)

```

---
## 4. 주요 구현 내용

### 1) 공정하고 쾌적한 현대 테트리스 규칙 구현

- **7-Bag 랜덤 주머니**: 7종류 블록을 한 주머니에 넣고 피셔-예이츠(Fisher-Yates) 방식으로 섞어 차례대로 꺼내, 특정 블록만 연속으로 나오는 불공정함을 제거
- **SRS 5단계 벽차기(Wall Kick)**: 블록이 벽이나 다른 블록에 붙어 있을 때 최대 5가지 보정 좌표를 순서대로 검사해 자연스럽게 회전하도록 구현
- **DAS / ARR 고속 조작과 락 딜레이**: 방향키를 누른 뒤 `0.14초` 후부터 `0.03초` 간격으로 미끄러지듯 이동하게 설계했고, 바닥에 닿아도 `0.5초`(최대 15회 조작 제한) 동안 미세 조정이 가능

### 2) 2인 실시간 대전 공방 및 방해 줄 상쇄

- 2줄(1줄 공격), 3줄(2줄 공격), 4줄 테트리스(4줄 공격), 연속 테트리스(+1줄), 연속 콤보 보너스에 따라 상대방에게 회색 방해 줄(가비지)을 전송
- 날아온 공격은 바로 올라오지 않고 보드 옆 경고 막대에 잠시 대기하며, 이때 내가 줄을 지우면 내 공격력으로 **상대의 공격을 먼저 상쇄(Counter)**할 수 있음
- 방해 줄이 올라올 때는 매 줄마다 무작위 위치에 정확히 1칸의 빈 구멍을 뚫어 역전 기회를 보장했습니다.

### 3) 외부 파일 없이 코드로 직접 만든 11가지 효과음
- `.wav`나 `.mp3` 파일 대신 `src/sound.c`에서 C 수학 함수(`sinf`, `expf`, `rand`)로 16비트 오디오 파형을 메모리에서 직접 계산해 재생
- 블록 이동, 회전, 하드 드롭, 줄 삭제, 테트리스 4화음, 공격 발사, 카운트다운, 폭죽 발사·폭발, 승리 팡파르까지 **총 11가지 효과음**을 외부 파일 0개로 구현

### 4) 메모리 풀(Pool) 기반의 승리 축하 폭죽 물리 엔진
- 한쪽이 승리하면 밤하늘에 로켓이 솟구쳤다가 정점에서 **국화형·링형·황금 버들형** 중 하나로 100여 개의 불꽃이 터지고, 공기 저항·반짝임·꽃가루 효과가 함께 연출
- 승리 화면에서 **마우스 좌클릭이나 `Space` 키**를 누르면 원하는 위치에 폭죽을 추가로 쏠 수 있음
- 매 프레임 `malloc`/`free`를 반복할 때 생기는 메모리 조각화와 프레임 저하를 막기 위해, 파티클 `1,024개`·로켓 `32개`·불꽃 `2,048개` 크기의 **고정 배열(메모리 풀)**을 미리 확보해 재사용

### 5) 누적 승수 영구 저장 및 재도전 대화창
- `MatchRecord` 구조체에 1P/2P 누적 승수, 총 경기 수, 삭제 줄 수, 최고 콤보를 기록하고 `records.dat` 바이너리 파일로 영구 저장
- 파일 맨 앞 4바이트에 매직 넘버(`TET2`, `0x54455432`)를 넣어 파일이 손상되었을 때도 오류 없이 안전하게 초기화되도록 보호
- 라운드 종료 시 `[Y] 다시 하기`(승수 유지 후 새 판)와 `[N] 종료`를 키보드나 마우스로 바로 선택

![[C Language Project-1797836198970.webp]]

### 6) 무설치 단일 실행 파일 및 Docker 웹 배포

- Windows에서는 `libraylib.a`를 정적 링크해 별도 DLL 없이 실행되는 단일 `.exe`를 생성
- 다른 OS에서도 시연할 수 있도록 `Dockerfile`과 `docker-compose.yml`을 작성해, 컨테이너 내부의 가상 화면(`Xvfb` + `Openbox`)을 `x11vnc`와 `noVNC`(포트 `8080`)로 웹 브라우저에 스트리밍하도록 구성

---
## 5. 트러블슈팅 (문제 해결 과정)  

- **구형 MinGW GCC 컴파일러 경로 충돌 (`cc1.exe` 오류)**
  - 기존 PATH에 있던 `C:\MinGW\bin\gcc.exe`로 빌드 시 내부 컴파일러 호출 실패가 발생
  - 64비트 환경인 **MSYS2 UCRT64 GCC 15.2.0**(`C:\msys64\ucrt64\bin\gcc.exe`)으로 빌드 스크립트(`build.bat`, `Makefile`)와 VS Code 설정을 통일해 해결

- **Windows 배치 파일(`build.bat`) 한글 및 줄바꿈(`^`) 깨짐**
  - 한국어 Windows `cmd.exe`가 UTF-8 배치 파일을 CP949로 읽으면서 한글과 `^` 줄바꿈이 꼬여 명령어가 분리되는 문제가 발생
  - 출력 메시지를 영문으로 정리하고 GCC 명령을 한 줄로 통합해 어떤 Windows 환경에서도 안정적으로 빌드되도록 수정

- **Raylib 6.0 API 시그니처 변경으로 인한 컴파일 오류**
  - 둥근 사각형 테두리 두께를 지정할 때 `DrawRectangleRoundedLines`에 인자 5개를 전달해 오류가 발생
  - Raylib 6.0 헤더(`raylib.h`)를 직접 확인해 선 두께 지원 함수인`DrawRectangleRoundedLinesEx`로 교체하여 경고 0건으로 해결

- **PowerShell `-I` 경로 파싱 오류 및 VS Code 작업 폴더(`cwd`) 문제**
  - PowerShell에서 `-Ivendor/...` 옵션을 따옴표 없이 넘기면 `raylib.h`를 찾지 못하는 현상 발생
  - PowerShell 명령에서는 경로 인자를 큰따옴표로 감싸도록 정리하고, `.vscode/tasks.json`에 `"cwd": "${workspaceFolder}"`를 명시해 어디서든 동일하게 빌드되도록 보완

---
## 6. 실행 방법 및 아쉬운 점

- **Windows 바로 실행**: 프로젝트 폴더의 `tetris_2player.exe` 또는 `run.bat` 더블클릭 (1P: `WASD` / `Q,E,Left Shift` / `C`, 2P: `방향키` / `K,L,Num2` / `Right Shift`)
- **Docker 웹 브라우저 실행**: `docker compose up --build -d` 실행 후 `http://localhost:8080/vnc.html?autoconnect=true` 접속

### 아쉬운 점 및 향후 개선 방향

- 현재는 로컬 2인 전용이며, 혼자 연습할 수 있는 **AI 대전 모드**와 **배경음악(BGM) 합성 기능**, **게임패드 지원**을 추가하면 완성도를 한 단계 더 높일 수 있음.
- Docker 구성은 파일 작성 및 구조 점검을 마쳤으며, 향후 실제 Linux 서버 환경에서 브라우저 입력 지연과 Raylib 버전 호환성을 추가 검증할 예정

---