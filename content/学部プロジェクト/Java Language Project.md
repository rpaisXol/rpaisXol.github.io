# [2026] / [개인 포트폴리오] Tess4J와 Java Swing으로 제작한 사진 기반 영어 단어장 (WordLens)

---

## 1. Introduction

영어 공부를 하다 보면 책이나 필기 속 단어를 단어장에 일일이 수동으로 옮겨 적는 과정이 반복됩니다. 또한 Java로 만든 개인 포트폴리오는 흔히 Spring Boot 웹 게시판에 치중되거나, 로컬 실행을 위해 별도 DB 서버와 전역 빌드 도구를 번거롭게 설치해야 하는 경우가 많습니다.

본 프로젝트는 이러한 불편함을 해결하고, **Spring Boot나 별도 DB 서버 없이 Java 21, Swing(FlatLaf), Tess4J, SQLite JDBC만으로 스마트폰 단어장 사진에서 영어 단어와 한국어 뜻을 자동 추출·교정하고 날짜별 관리·간격 복습까지 지원하는 데스크톱 영어 단어장 프로그램(WordLens)**을 개발한 개인 포트폴리오입니다.

설치 스크립트(`setup.ps1`)가 시스템 PATH나 레지스트리를 건드리지 않고 프로젝트 내부에 Maven과 OCR 모델을 해시 검증 후 자동 구성하여 설치 이후 **완전 오프라인으로 실행**할 수 있으며, Windows가 아닌 환경에서도 웹 브라우저로 시연할 수 있도록 **Docker(noVNC) 기반 실행 환경**까지 함께 구성했습니다.

![WordLens 메인 대시보드](images/dashboard.png)

---

## 2. 개발 배경 및 필요성

- **단어장 수기 입력의 반복 작업 해소**
  - 책이나 노트 속 영어 단어와 뜻을 매번 직접 타이핑하는 대신, 스마트폰으로 촬영한 사진을 불러와 한 번에 단어 후보로 추출하고 날짜별로 학습 기록을 쌓을 수 있는 도구가 필요했습니다.
- **OCR 오인식을 전제로 한 '검토·교정 중심' 흐름 설계**
  - OCR은 자동 번역기가 아니며 조명·기울기·글꼴에 따라 오인식이 발생할 수 있습니다.
  - 인식 결과를 곧바로 DB에 넣으면 잘못된 데이터가 쌓이므로, 원문과 후보 표를 나란히 보여주고 사용자가 수정·선택한 항목만 원자적으로 저장하는 워크플로우를 핵심 화면으로 설계했습니다.
- **프레임워크 없는 순수 Java GUI 아키텍처와 간편한 이식성 확보**
  - Swing 이벤트 스레드(EDT)와 `SwingWorker`, JDBC 트랜잭션, SQLite WAL 백업, 정규식 파싱 같은 Java 기본기를 프레임워크 없이 직접 구조화해 보고자 했습니다.
  - 실행 환경 차이로 생기는 설치 부담을 줄이기 위해 로컬 전용 Maven·모델 설치 스크립트와 Docker 브라우저 실행 구성을 함께 마련했습니다.

---

## 3. 사용 기술 및 프로젝트 구조

### 사용 기술 스택

| 구분 | 사용 기술 및 버전 | 역할 |
|---|---|---|
| 언어 | **Java 21** (`maven.compiler.release=21`) | 비즈니스 로직, `record` 모델, JDBC, Swing 이벤트 및 멀티스레딩 |
| GUI / 테마 | **Java Swing + FlatLaf 3.6.2** | 서버 없는 독립 데스크톱 UI, `CardLayout` 화면 전환, `Graphics2D` 차트 |
| OCR 엔진 | **Tess4J 5.18.0** (`tessdata_fast` 4.1.0 `eng+kor`) | 이미지 전처리 후 Tesseract LSTM 네이티브 엔진 호출 |
| 데이터베이스 | **SQLite JDBC 3.49.1.0** | 서버 설치 없는 단일 파일 로컬 DB, 트랜잭션, `VACUUM INTO` 백업 |
| 빌드 / 테스트 | **Maven 3.9.11 / JUnit Jupiter 5.12.2 / SLF4J 2.0.17** | 의존성 고정, 자동화 테스트 12종, 실행 JAR 및 `target/lib` 패키징 |
| 배포 환경 | **Docker (`ubuntu:24.04`) + Xvfb / x11vnc / noVNC** | 컨테이너 가상 화면과 웹소켓을 통한 브라우저 원격 GUI 실행 |

### 아키텍처 및 모듈 구성

별도의 DI 프레임워크 없이 생성자 주입으로 객체를 연결하고, GUI가 없어도 파서·DB·OCR 로직을 독립 테스트할 수 있도록 **역할별로 9개의 클래스(`kr.wordlens`)**를 분리했습니다.

- **진입 및 화면 계층 (`App`, `MainFrame`, `ImportDialog`)**: FlatLaf 전역 테마 및 한글 글꼴 설정, `CardLayout` 3화면(오늘의 학습·나의 단어장·복습 카드), `SwingWorker` 비동기 OCR 검토 창 제어
- **문자 인식 및 매칭 (`OcrService`, `PairParser`)**: 이미지 크기·포맷 검증, 회색조 전처리, Tess4J 호출, 줄 단위 영한 단어 쌍 추출
- **도메인 모델 (`Word`, `WordPair`)**: Java `record` 기반의 불변 조회 결과(`Word`)와 입력 정규화·길이·형식 검증(`WordPair`) 담당
- **영속 저장 및 내보내기 (`WordRepository`, `CsvExporter`)**: SQLite CRUD·중복 방지·간격 복습 트랜잭션·스냅샷 백업 및 한글 안전 CSV 출력

```text
스마트폰 사진 파일 (JPG / PNG / BMP)
   └─▶ MainFrame.chooseImage() · ImportDialog (SwingWorker 비동기 실행)
          ├─▶ OcrService (2,400만 화소 제한 · 회색조/리사이징 · Tess4J eng+kor)
          ├─▶ PairParser · WordPair (같은 줄/다음 줄 영한 매칭 · 정규화 · 검증)
          └─▶ 사용자 원문·후보 JTable 교정 후 저장
                 ├─▶ WordRepository (단일 트랜잭션 저장 · 날짜별 중복 방지 · 간격 복습)
                 ├─▶ MainFrame (대시보드 7일 차트 · 단어장 필터/정렬 · 복습 카드)
                 └─▶ CsvExporter / VACUUM INTO (UTF-8 BOM CSV · 일관된 DB 백업)
```

![WordLens 워크플로우](images/workflow.png)

---

## 4. 주요 구현 내용

### 1) 이미지 전처리 및 Tess4J 한·영 OCR 파이프라인
- `OcrService.read()`에서 확장자만 믿지 않고 `ImageReader`로 실제 이미지 형식을 판별하며, 디코딩 전에 `가로 × 세로 > 24,000,000px` 초과 이미지를 거부해 과도한 메모리 점유를 차단
- `recognize()`는 긴 변 최대 `2,400px`(확대 최대 `2배`) 비율 유지 bicubic 보간 리사이징을 수행하고, 투명 영역을 흰 배경에 합성한 뒤 `TYPE_BYTE_GRAY` 회색조로 변환해 Tess4J에 전달
- `tessdata_fast` 4.1.0의 `eng+kor` 모델과 LSTM 엔진(`OEM 1`), 단일 텍스트 블록 모드(`PSM 6`)를 적용해 줄 단위 단어장 인식에 최적화

![OCR 입력 샘플](images/ocr-sample.png)

### 2) 줄 단위 영한 단어 매칭과 교정 중심 UI
- `PairParser`는 `1. apple : 사과`, `take off - 이륙하다` 같은 같은 줄 패턴뿐 아니라 `book` 다음 줄에 `책`이 오는 패턴도 `pending` 상태로 추적해 영한 후보를 생성
- 영어만 인식된 경우에도 데이터를 버리지 않고 빈 뜻 후보로 남겨두어 사용자가 직접 뜻을 채울 수 있게 했으며, `WordPair`에서 영문 소문자 정규화·연속 공백 정리·길이 제한(영문 100자, 뜻 300자)을 검사
- `ImportDialog`는 좌측에 OCR 원문, 우측에 체크박스 포함 후보 `JTable`을 배치해 더블클릭으로 수정하고, 원문을 수정한 뒤 **원문에서 후보 다시 만들기**로 재파싱할 수 있도록 구성

![사진에서 단어 추가 및 교정](images/import.png)

### 3) SwingWorker 비동기 처리와 FlatLaf 기반 3화면 구성
- `App.main()`에서 `SwingUtilities.invokeLater()`로 EDT 위에서 UI를 초기화하고, FlatLaf와 OS별 한글 글꼴(`맑은 고딕 → 본고딕 → 나눔고딕`)을 적용해 일관된 화면을 구성
- 사진 파일 로딩과 OCR 수행을 `SwingWorker`의 `doInBackground()`로 분리하고, 작업 중 저장·재인식·표 편집을 잠가 화면 멈춤과 결과 혼선을 방지
- `MainFrame`은 `CardLayout`으로 `오늘의 학습`(요약 카드·최근 단어·`Graphics2D` 최근 7일 저장 그래프), `나의 단어장`(영문/한글 검색·날짜 필터·즐겨찾기·정렬·수정/삭제), `복습 카드` 3개 화면을 즉시 전환

![나의 단어장](images/library.png)

### 4) 날짜별 중복 방지 및 트랜잭션 기반 SQLite 저장
- `words`와 `reviews` 두 테이블로 스키마를 구성하고, `UNIQUE(english, added_on)` 제약과 `INSERT ... ON CONFLICT(english, added_on) DO NOTHING`을 사용해 같은 날 동일 단어가 중복 저장되더라도 기존 뜻을 덮어쓰지 않고 건너뛴 건수를 안내
- 저장 시작 전 모든 `WordPair.validate()`를 선검사하고, 통과 시에만 `setAutoCommit(false)` 단일 트랜잭션으로 저장·커밋(오류 시 `rollback`)하여 일부 행만 조용히 저장되는 문제를 막음
- 모든 쿼리에 `PreparedStatement`를 사용하고, 연결마다 `PRAGMA foreign_keys=ON`과 `busy_timeout=5000`을 지정해 단어 삭제 시 연결된 복습 이력(`ON DELETE CASCADE`)도 함께 정리

### 5) 1·3·7·14·30일 간격 복습 및 안전한 CSV·DB 백업
- **오늘의 복습 시작** 시 `due_on <= 오늘`인 단어를 무작위 큐로 구성하며, **뜻 확인** 후 자기 평가(`기억했어요` / `다시 볼래요`)에 따라 연속 기억 횟수별 `1 → 3 → 7 → 14 → 30일` 뒤로 다음 복습일을 계산
- 채점 시 DB의 최신 `streak`를 다시 읽어 `words` 갱신과 `reviews` 이력 기록을 하나의 트랜잭션으로 처리해 상태 불일치를 차단
- `CsvExporter`는 현재 필터된 단어 목록을 **UTF-8 BOM + CRLF**로 출력하고, `=`, `+`, `-`, `@`로 시작하는 셀 앞에 작은따옴표를 붙여 스프레드시트 수식 실행 위험을 줄였습니다. 전체 DB 백업은 `VACUUM INTO ?` 명령으로 안전하게 생성

![복습 카드](images/review.png)

### 6) SHA-256 검증 자동 설치 및 Docker 브라우저 원격 실행
- `setup.ps1`은 Maven 3.9.11과 `eng`/`kor` 모델 파일을 내려받은 뒤 SHA-256 해시를 검증하고 프로젝트 내부(`.tools`, `.m2`, `tessdata`)에 설치하므로, 시스템 전역 설정을 바꾸지 않고 `run.cmd`로 바로 실행할 수 있습니다.
- Linux·macOS 등에서도 동일한 Swing 화면을 시연할 수 있도록 다단계 빌드 `Dockerfile`과 `compose.yaml`을 작성해, 컨테이너 가상 화면(`Xvfb` + `Openbox`)을 `x11vnc`와 `noVNC`(포트 `6080`)로 브라우저에 연결하고 `photos`(읽기 전용)·`exports`(쓰기 공유)·학습 DB 볼륨을 분리했습니다.

---

## 5. 트러블슈팅

- **OCR 실행 중 Swing UI 멈춤(EDT 블로킹)과 창 종료 후 갱신 충돌**
  - 버튼 이벤트에서 OCR이나 대용량 이미지 읽기를 직접 호출하면 Swing EDT가 멈춰 창이 응답하지 않는 문제가 발생했습니다.
  - 파일 로딩과 OCR을 모두 `SwingWorker` 백그라운드 스레드로 분리하고, 작업 중에는 저장·재인식·편집을 비활성화하며 창이 이미 닫힌 뒤 도착한 결과는 화면에 반영하지 않도록 방어했습니다.

- **`JTable` 정렬 상태에서 엉뚱한 단어가 수정·삭제되는 인덱스 불일치**
  - 단어장 표를 열 기준으로 정렬하면 화면에 보이는 행 번호(View Index)와 내부 데이터 행 번호(Model Index)가 달라져 다른 단어가 수정·삭제될 위험이 있었습니다.
  - 선택 행 처리 시 `convertRowIndexToModel()`로 원본 모델 인덱스를 변환하도록 통일하고, 날짜 콤보박스 갱신 중 중복 이벤트가 연쇄 호출되지 않도록 `refreshing` 플래그로 제어했습니다.

- **SQLite WAL 모드 파일 복사 백업 불일치 및 부분 저장 문제**
  - WAL 모드에서는 실행 중 `-wal`, `-shm` 보조 파일에 최신 변경이 머물 수 있어, `wordlens.db` 파일만 단순 복사하면 최근 기록이 누락되거나 손상될 수 있었습니다.
  - 백업 기능을 SQLite 전용 스냅샷 명령인 `VACUUM INTO ?`로 구현하고, 단어 저장 전 전체 행 `validate()` 선검사 + 단일 트랜잭션 `commit`/`rollback`으로 원자성을 확보했습니다.

- **Excel 한글 CSV 깨짐 및 수식 주입(CSV Injection) 방지**
  - 일반 UTF-8 CSV를 Excel에서 열면 한글이 깨지거나, 뜻에 쉼표·줄바꿈·`=`, `+`, `-`, `@` 문자가 있을 때 열이 밀리거나 수식으로 해석될 수 있었습니다.
  - UTF-8 BOM 헤더, CRLF 줄바꿈, 큰따옴표 이스케이프 및 위험 접두 문자 앞 작은따옴표 처리를 `CsvExporter`에 적용하고 단위 테스트로 검증했습니다.

- **단일 Fat JAR 네이티브 리소스 충돌 및 Docker Linux 한글 표시·입력 문제**
  - Tess4J와 의존성을 단일 Fat JAR로 합치면 네이티브 라이브러리와 서비스 설정 파일이 덮어써질 수 있어, `target/wordlens-1.0.0.jar`와 `target/lib/` 분리 + manifest `Class-Path` 구성으로 패키징했습니다.
  - Docker Linux 환경에서 Swing 한글이 네모로 깨지거나 교정 입력이 안 되는 문제를 막기 위해 실행 이미지에 한글 글꼴과 IBus 한글 입력기·D-Bus 세션 구성을 포함했습니다.

---
## 6. 결과 및 실행 방법

### 자동화 테스트 검증 결과
JUnit 5 테스트 스위트를 작성해 핵심 파싱·DB·CSV·실제 Tess4J OCR·Swing UI 동작 **12개 항목 전체 통과(12 Passed, 0 Failed, 0 Skipped)**를 확인 (검증 환경: Windows, JDK 21.0.10, Maven 3.9.11)

### 실행 방법 요약

- **Windows 바로 실행**: 프로젝트 폴더의 `run.cmd` 더블클릭 (Java 21 이상 필요; 새 PC에서는 최초 1회 `powershell -NoProfile -ExecutionPolicy Bypass -File .\setup.ps1` 실행)
- **전체 테스트 및 패키징**: `.\mvnw.cmd '-Dwordlens.ocrTest=true' '-Dwordlens.uiTest=true' verify` 후 `.\mvnw.cmd package`
- **Docker 웹 브라우저 실행**: `docker compose up --build -d` 실행 후 `http://localhost:6080/vnc.html?autoconnect=true&resize=scale` 접속 (`photos` 폴더에 사진 복사 후 앱에서 `/photos` 선택)

### 아쉬운 점 및 향후 개선 방향
- 현재 OCR 및 파서는 한 줄 한 쌍의 인쇄체 단어장을 주 대상으로 하며, 다단 표·손글씨·기울어진 실물 사진 대응을 위해 **실제 촬영 사진 테스트셋 구축, 영역 자르기/회전 전처리, 좌표 기반 행 매칭**으로 확장할 계획입니다.
- Docker 구성은 파일 작성과 셸 문법 검사(`bash -n docker/start.sh`)까지 완료했으나, 현재 작업 PC에 Docker 실행 도구가 없어 실제 이미지 빌드·Linux 네이티브 OCR·브라우저 한글 입력 연동은 향후 Docker 환경에서 최종 검증할 예정입니다.
- 향후 수만 건 이상 대용량 단어장을 위한 비동기 검색, SQLite 스키마 버전 마이그레이션, 발음 재생 및 사전 연동 기능을 추가하면 실사용 완성도를 한 단계 더 높일 수 있습니다.

---

### 시연 영상 및 저장소

- **GitHub**: *(본인 GitHub 저장소 링크를 입력하세요)*
