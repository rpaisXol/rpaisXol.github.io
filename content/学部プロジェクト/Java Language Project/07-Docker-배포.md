# 07. Docker로 WordLens 배포하기

## 먼저 알아둘 점

WordLens는 Swing 데스크톱 프로그램이라 화면 없이 실행하는 서버 프로그램과 배포 방식이 다릅니다. 컨테이너 안에 가상 화면을 만들고, 그 화면을 브라우저에서 보는 방식으로 구성했습니다. 학습 기능은 기존 Java GUI에서 그대로 동작하며 Spring Boot는 사용하지 않습니다.

**현재 검증 상태:** Windows에서 Java 앱의 자동 테스트와 패키징은 수행했습니다. 이 작업 PC에는 Docker 실행 도구가 없어 실제 Docker 이미지 빌드, Linux 네이티브 문자 인식, 브라우저 연결은 아직 검증하지 못했습니다. 아래 절차에는 배포 환경에서 확인할 항목도 포함했습니다.

## 준비물

- Windows라면 Docker Desktop을 설치하고 Linux 컨테이너 모드를 사용합니다. WSL 2 설정과 재시작이 필요할 수 있으므로 [공식 설치 안내](https://docs.docker.com/desktop/setup/install/windows-install/)를 따릅니다.
- Linux라면 Docker Engine과 Compose 플러그인을 준비합니다.
- 프로젝트 전체 소스와 첫 빌드 때 사용할 인터넷 연결이 필요합니다.
- 스마트폰 사진을 PC로 옮겨 둡니다. 사진은 JPG, PNG, BMP를 사용하고 HEIC는 먼저 변환합니다.

Docker로 빌드할 때는 PC에 Java나 Maven을 설치할 필요가 없습니다. Docker의 빌드 단계가 담당하므로 `setup.ps1`도 실행하지 않아도 됩니다.

```powershell
docker version
docker compose version
```

`docker version`에서 클라이언트뿐 아니라 서버 정보도 나와야 합니다. 서버 연결 오류라면 Docker Desktop 또는 Docker Engine을 먼저 시작합니다.

## 구성 이해하기

```text
PC 브라우저
    │ http://localhost:6080/vnc.html
    ▼
noVNC와 websockify ── x11vnc ── 가상 화면 ── Swing 프로그램
                                                │
                                   Tess4J와 SQLite

PC의 photos 폴더  ── 읽기 전용 ── /photos
PC의 exports 폴더 ── 읽기/쓰기 ── /exports
Docker 데이터 볼륨 ──────────── /opt/wordlens/data
```

브라우저는 원격 화면을 조작합니다. **사진 불러오기 버튼은 컨테이너의 파일 선택 창을 열며, 브라우저에서 PC 파일을 업로드하는 기능이 아닙니다.** 먼저 PC의 `photos` 폴더에 사진을 복사해야 합니다. 스마트폰에서 PC로 사진을 자동 전송하는 기능도 포함하지 않았습니다.

| 파일 | 역할 |
|---|---|
| `Dockerfile` | Maven 빌드와 Ubuntu 실행 환경 구성 |
| `compose.yaml` | 로컬 포트, 사진 폴더, 내보내기 폴더, DB 볼륨 연결 |
| `docker/start.sh` | 가상 화면 준비 후 원격 연결과 Java 실행, 종료 처리 |
| `.dockerignore` | 소스와 필요한 설정만 빌드에 전달 |
| `.gitattributes` | Linux 실행 스크립트의 줄바꿈 유지 |

## 1. 빌드하고 실행하기

프로젝트 폴더에서 실행합니다.

```powershell
cd D:\java_gui_project
New-Item -ItemType Directory -Force photos,exports | Out-Null
docker compose config
docker compose up --build -d
docker compose ps
docker compose logs --tail=100 wordlens
```

Linux에서는 폴더를 만들고 실행 사용자에게 쓰기 권한을 줍니다. 이미지의 앱 사용자는 UID/GID `10001`입니다. 이미 존재하는 개인 파일 전체의 소유권을 변경하지 않고 전용 `exports` 폴더만 준비합니다.

```bash
mkdir -p photos exports
sudo chown 10001:10001 exports
docker compose up --build -d
```

`photos` 안의 사진은 컨테이너 사용자가 읽을 수 있어야 합니다. Docker Desktop에서 폴더 공유 요청이 나오면 이 프로젝트 폴더를 허용합니다. 사용자의 실제 사진, 로컬 DB, `.m2`와 `target`은 `.dockerignore` 때문에 이미지에 포함되지 않습니다.

빌드가 끝나면 [WordLens 원격 화면](http://localhost:6080/vnc.html?autoconnect=true&resize=scale)을 엽니다. 연결이 늦으면 로그와 `docker compose ps`를 확인한 뒤 새로고침합니다.

## 2. 스마트폰 사진 불러오기

1. 스마트폰으로 단어장을 촬영합니다. 영어와 뜻이 같은 줄에 있는 사진이 좋습니다.
2. 사진 파일을 프로젝트의 `photos` 폴더로 복사합니다.
3. 브라우저의 WordLens 창에서 **사진 불러오기**를 누릅니다.
4. 기본 폴더 `/photos`에서 파일을 선택합니다.
5. 인식 후보를 교정하고 저장합니다.

연결된 폴더이므로 실행 후 사진을 추가해도 이미지를 다시 빌드할 필요가 없습니다. 테스트용 샘플을 사용하려면 PC에서 다음 명령으로 복사할 수 있습니다.

```powershell
Copy-Item .\docs\images\ocr-sample.png .\photos\ocr-sample.png
```

사진은 읽기 전용으로 연결했습니다. 앱은 원본을 수정하지 않으며, 인식한 단어와 복습 상태만 DB에 저장합니다.

한글 교정을 위해 컨테이너에 IBus 한글 입력기를 포함했습니다. 브라우저 안의 입력 칸에 초점을 두고 `Shift+Space` 또는 한/영 키로 전환합니다. 호스트의 한글 입력과 겹치면 PC 입력 모드를 영문으로 두고 컨테이너 입력기에서 한글을 조합합니다. 실제 키 전달은 브라우저와 운영체제의 조합에 따라 확인이 필요합니다.

## 3. 단어장과 내보낸 파일 보관

| 데이터 | 보관 위치 | 컨테이너를 삭제하면 |
|---|---|---|
| 원본 사진 | PC의 `photos` | 유지 |
| CSV/DB 백업 | 앱에서 `/exports`에 저장하면 PC의 `exports` | 유지 |
| 학습 단어와 복습 이력 | `wordlens-data`라는 논리 이름의 Docker 볼륨 | 일반 `down`으로는 유지 |

Compose가 만드는 실제 볼륨 이름에는 프로젝트 이름이 앞에 붙습니다. 프로젝트 폴더 이름이나 Compose 프로젝트 이름을 바꾸면 다른 볼륨을 사용하여 단어장이 비어 보일 수 있습니다. `docker volume ls`로 실제 이름을 확인할 수 있습니다.

Windows 앱의 `data/wordlens.db`와 컨테이너 DB는 서로 다릅니다. 기존 Windows 앱 DB가 Docker로 자동 이동하지 않습니다. 같은 DB를 Windows와 Docker에서 동시에 열지 않습니다.

CSV와 백업의 기본 저장 위치는 `/exports`입니다. 다른 컨테이너 내부 폴더에 저장하면 컨테이너 삭제 시 사라질 수 있으므로 공유된 `/exports`를 사용합니다. 브라우저 다운로드 목록에 자동으로 나타나는 방식은 아닙니다.

## 4. 종료, 재시작, 업데이트

```powershell
docker compose stop
docker compose start
```

앱의 닫기 버튼으로 창을 닫으면 컨테이너 안의 관련 프로세스도 종료됩니다. 다시 실행하려면 `docker compose start`를 사용합니다. 브라우저 탭만 닫으면 앱은 계속 실행됩니다.

소스를 수정했을 때는 이미지를 다시 빌드합니다.

```powershell
docker compose up --build -d
```

컨테이너와 네트워크를 정리하되 학습 DB 볼륨은 남기는 명령입니다.

```powershell
docker compose down
```

`down`에 `-v`를 추가하면 학습 DB 볼륨까지 삭제하므로 평소 종료 명령으로 사용하지 않습니다. 중요한 기록은 먼저 앱의 **데이터 백업**으로 `/exports`에 저장합니다.

## 5. 백업에서 복원하기

다음 예시는 `exports/restore.db`라는 백업 파일을 복원합니다. 기존 단어장은 앱에서 먼저 다른 이름으로 백업해 두고 창을 종료한 다음 진행합니다. 일반 볼륨 파일을 직접 만지는 대신 실행을 멈춘 상태에서 복원합니다.

```powershell
docker compose stop
docker compose run --rm --no-deps --entrypoint bash wordlens -lc 'test -s /exports/restore.db && cp /exports/restore.db /opt/wordlens/data/restore.tmp && rm -f /opt/wordlens/data/wordlens.db-wal /opt/wordlens/data/wordlens.db-shm && mv /opt/wordlens/data/restore.tmp /opt/wordlens/data/wordlens.db'
docker compose up -d
```

복원 대상은 앱의 백업 기능으로 만든 정상 SQLite 파일이어야 합니다. 위 명령은 기존 DB를 교체하므로 백업 파일 이름과 기존 기록 보관 여부를 먼저 확인합니다. Windows 앱에서 만든 백업을 컨테이너로 옮길 때도 같은 절차를 사용할 수 있습니다.

## 6. 이미지만 다른 PC에 전달하기

이미지를 빌드한 PC에서 저장합니다.

```powershell
docker build -t wordlens:1.0.0 .
docker image save -o wordlens-1.0.0.tar wordlens:1.0.0
```

받는 PC에는 Docker가 필요합니다. 이미지 파일과 `compose.yaml`, 빈 `photos`·`exports` 폴더를 준비한 뒤 실행합니다.

```powershell
docker image load -i wordlens-1.0.0.tar
docker compose up --no-build -d
```

`--no-build`를 붙이면 소스가 없는 배포 폴더에서도 이미 읽어들인 이미지를 사용합니다. 이미지에는 사용자의 학습 DB가 포함되지 않으므로 기록은 별도 백업으로 전달합니다. 이 구성의 기본 대상은 일반적인 64비트 PC입니다. 다른 CPU 아키텍처는 별도 빌드와 네이티브 OCR 검증이 필요합니다.

레지스트리를 이용한다면 자신이 관리하는 저장소 이름으로 태그한 후 전달할 수 있습니다. 실제 저장소와 계정에 맞게 아래 예시의 이름을 바꿉니다.

```powershell
docker tag wordlens:1.0.0 your-account/wordlens:1.0.0
docker push your-account/wordlens:1.0.0
```

받는 쪽의 `compose.yaml`에서 `image`를 동일한 이름으로 변경한 뒤 `docker compose pull`과 `docker compose up --no-build -d`를 실행합니다. 여기서는 실제 외부 레지스트리에 이미지를 게시하지 않았습니다.

## 7. 접속 범위

Compose는 `127.0.0.1:6080:6080`으로 묶어 해당 PC에서만 접속하도록 설정했습니다. 원격 화면에는 로그인 기능을 추가하지 않았으므로 이 포트를 공용 인터넷에 직접 공개하는 구성은 아닙니다. 같은 PC에서 접속할 수 있는 사용자는 앱을 조작할 수 있습니다.

서버에 배포하고 개인 PC에서 보고 싶다면 기본 로컬 바인딩을 유지한 채 SSH 터널을 사용할 수 있습니다.

```powershell
ssh -L 6080:127.0.0.1:6080 user@your-server
```

그다음 PC 브라우저에서 동일한 localhost 주소를 엽니다. 이때 사진은 서버의 `photos` 폴더에 먼저 옮겨야 합니다. 다중 사용자용 서비스가 아니라 한 사용자의 단어장 화면을 연결하는 배포 방식입니다.

## 8. Dockerfile 읽는 순서

1. `build` 단계가 `pom.xml`로 의존성을 받고 Java 소스를 컴파일합니다. 기본 단위 테스트도 실행합니다. 네이티브 OCR과 GUI 테스트는 명시적인 옵션이 없어 이 단계에서는 건너뜁니다.
2. `runtime` 단계는 Ubuntu에 Java 21, 문자 인식 공유 라이브러리, 한글 글꼴과 화면 연결 도구를 설치합니다.
3. 공식 언어 모델 두 개를 다운로드하고 SHA-256을 검사합니다. Windows 설치 스크립트와 같은 모델을 씁니다.
4. 빌드 결과 JAR와 `lib`만 실행 이미지로 복사합니다.
5. UID 10001의 일반 사용자로 실행하고 데이터 폴더의 쓰기 권한을 준비합니다.
6. 시작 스크립트는 가상 화면과 한글 입력기가 준비되었는지 확인한 뒤 화면 연결과 앱을 실행합니다. 입력기 통신을 위해 전체 실행을 별도 D-Bus 세션으로 묶습니다.
7. 앱이나 필수 화면 프로세스가 끝나면 나머지를 정리합니다. `tini`는 종료 신호 전달과 남은 자식 프로세스 정리를 돕습니다.

상태 확인 명령은 원격 화면 페이지와 가상 화면의 응답을 확인합니다. `healthy`가 실제 OCR 성공까지 보증하지는 않습니다. 문자 인식은 샘플 사진을 열어 별도로 확인해야 합니다.

## 9. 배포 환경 검증

- [ ] `docker compose config`가 오류 없이 설정을 출력한다.
- [ ] `docker compose build`가 테스트·패키징·운영체제 패키지 설치를 완료한다.
- [ ] `docker compose ps`에서 실행 상태와 포트를 확인한다.
- [ ] 브라우저에서 한글 제목·버튼·뜻이 읽힌다.
- [ ] 단어 수정 창에서 한/영 전환과 한국어 조합 입력이 된다.
- [ ] `photos/ocr-sample.png`를 열고 영어와 한국어가 실제로 인식된다.
- [ ] 단어 저장과 복습을 수행한다.
- [ ] `/exports`에 CSV/DB 백업을 저장하고 PC 폴더에서 확인한다.
- [ ] `docker compose down` 후 `up -d`를 해도 기록이 유지된다.
- [ ] 창을 닫으면 컨테이너가 종료되고 `start`로 다시 열 수 있다.

## 10. 자주 발생하는 문제

| 증상 | 확인 |
|---|---|
| Docker 명령을 찾지 못함 | Docker 설치 후 새 터미널을 열기 |
| Docker 서버에 연결하지 못함 | Docker Desktop/Engine 실행 여부와 Linux 컨테이너 모드 |
| 빌드 다운로드 실패 | Docker Hub, Ubuntu 저장소, Maven Central, GitHub 연결 |
| 한글이 네모로 표시됨 | 이미지 재빌드, `docker compose exec wordlens fc-list :lang=ko` 확인 |
| 사진 파일이 안 보임 | PC의 프로젝트 `photos`에 복사했는지와 폴더 공유 권한 확인 |
| 저장 폴더에 쓸 수 없음 | Linux `exports`의 UID 10001 쓰기 권한, 기존 데이터 볼륨 권한 |
| OCR 공유 라이브러리 오류 | `docker compose logs wordlens`, `docker compose exec wordlens tesseract --version` 확인 |
| 브라우저에서 연결 실패 | 6080 포트 충돌, `docker compose ps`, 컨테이너 로그 확인 |
| 키보드에서 한글 조합이 안 됨 | 입력 칸에 초점을 두고 호스트는 영문 모드로 설정한 뒤 `Shift+Space`로 전환; 입력기 시작 오류는 컨테이너 로그 확인 |
| 브라우저의 파일 업로드를 찾을 수 없음 | 업로드 기능이 아니라 연결된 `/photos` 폴더를 선택하는 방식 |

한글 글꼴은 **표시**, 한글 입력기는 **조합 입력**을 담당하므로 둘 다 포함했습니다. 다만 브라우저의 키 전달과 Java 입력기 연결까지 이 PC에서 실제 검증한 것은 아닙니다. 배포 체크리스트의 한국어 교정 항목을 꼭 확인하세요. 현재 검증된 Windows 직접 실행 경로도 함께 제공합니다.

## 공식 참고 자료

- [Docker 다단계 빌드](https://docs.docker.com/build/building/multi-stage/)
- [Docker 바인드 마운트](https://docs.docker.com/engine/storage/bind-mounts/)
- [Docker 볼륨](https://docs.docker.com/engine/storage/volumes/)
- [noVNC 원격 화면](https://github.com/novnc/noVNC)
- [Tess4J 공유 라이브러리 안내](https://tess4j.sourceforge.net/usage.html)
- [IBus 한글 입력기](https://github.com/libhangul/ibus-hangul)
