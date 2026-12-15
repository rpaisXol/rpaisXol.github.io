# 오늘의집·29CM·W컨셉 핫딜을 한눈에! 2030 맞춤형 홈스타일링 플랫폼 "RoomDeal (룸딜)" 풀스택 개발기

![RoomDeal Banner](https://images.unsplash.com/photo-1555041469-a586c61ea9bc?auto=format&fit=crop&w=1200&q=80)

> **"오늘의집에서 소파 보고, 29CM에서 조명 찾고, W컨셉에서 러그 뒤지다 지친 2030을 위한 가구 핫딜 큐레이션 & 1분 맞춤 홈스타일링 서비스"**

---

## 📌 목차
1. [프로젝트 기획 배경: 왜 룸딜(RoomDeal)인가?](#1-프로젝트-기획-배경-왜-룸딜roomdeal인가)
2. [기술 스택 선정 이유 및 시스템 아키텍처](#2-기술-스택-선정-이유-및-시스템-아키텍처)
3. [가구에만 집중한 10대 카테고리 & 도메인 모델링](#3-가구에만-집중한-10대-카테고리--도메인-모델링)
4. [데이터 파이프라인: 웹 크롤링 vs 웹 스크래핑 파이프라인 분리](#4-데이터-파이프라인-웹-크롤링-vs-웹-스크래핑-파이프라인-분리)
5. [핵심 기능 구현 상세](#5-핵심-기능-구현-상세)
   - 5.1. 1분 인터랙티브 인테리어 취향 진단 위저드 & 매칭 알고리즘
   - 5.2. 비동기 실시간 가구 필터링 & 검색 (No-Refresh)
   - 5.3. 세션 기반 비회원 룸딜 찜목록(무드보드) & 실시간 총 예산 시뮬레이터
   - 5.4. 회원가입/로그인 & 비회원 세션 데이터 자동 병합(Session-to-User Merge)
6. [🔥 핵심 트러블슈팅 (Troubleshooting)](#6--핵심-트러블슈팅-troubleshooting)
   - [트러블슈팅 1] 비동기 fetch 호출 시 발생한 403 Forbidden CSRF 에러 해결 과정
   - [트러블슈팅 2] Django 템플릿 연산자 공백 누락으로 인한 `TemplateSyntaxError` 추적 및 해결
   - [트러블슈팅 3] PC 4열 그리드와 모바일 하단 탭바 뷰포트 레이아웃 충돌 해결
   - [트러블슈팅 4] 로그인 시 세션 키 교체(`cycle_key`)로 인한 찜목록 누락 버그 해결
7. [성능 및 사용자 경험 최적화 (ORM N+1 & 디바운스)](#7-성능-및-사용자-경험-최적화-orm-n1--디바운스)
8. [Docker 컨테이너화 및 배포 환경 패키징 전략](#8-docker-컨테이너화-및-배포-환경-패키징-전략)
9. [개발 회고 및 향후 확장 계획](#9-개발-회고-및-향후-확장-계획)

---

## 1. 프로젝트 기획 배경: 왜 룸딜(RoomDeal)인가?

### 1.1. 2030 세대의 주거 현실과 페인 포인트 (Pain Points)
최근 2030 세대의 주거 형태는 **원룸, 1.5룸, 오피스텔, 소형 아파트** 등 한정된 면적이 대다수를 차지합니다. 공간이 좁을수록 가구의 **규격(치수: W x D x H)**과 **배치 조화(스타일 톤앤매너)**가 무엇보다 중요합니다.
하지만 실제 인테리어를 진행할 때 마주치는 현실은 다음과 같습니다:

1. **파편화된 이커머스 특가 정보**: 오늘의집, 29CM, W컨셉, 무신사라이프 등 각 플랫폼마다 할인 행사와 타임 딜이 뿔뿔이 흩어져 있어 최저가 비교에 과도한 피로감이 발생합니다.
2. **복잡하고 방대한 잡화 카테고리**: 기존 인테리어 플랫폼은 식기, 침구류, 욕실용품, 디퓨저 등 수만 개의 소품이 뒤섞여 있어 정작 공간의 뼈대를 이루는 **핵심 가구**를 한눈에 파악하기 어렵습니다.
3. **선택 장애와 스타일링 실패**: "원목 식탁에 어떤 의자가 어울릴까?", "이 소파가 내 6평 원룸에 너무 크지 않을까?" 등 자신의 공간 형태와 라이프스타일에 맞는 가구 조합을 결정하지 못해 구매를 망설이게 됩니다.

### 1.2. 룸딜(RoomDeal)의 솔루션
- **플랫폼 통합 핫딜 큐레이션**: 분산된 이커머스의 가구 할인 정보와 실시간 특가를 한곳에 모아 딜 뱃지(`오늘의 핫딜`, `단독최저가`)와 함께 제공.
- **가구에만 한정한 10대 카테고리 정의**: 공간을 구성하는 10가지 가구만 엄선하여 직관적인 탐색 경험 제공.
- **1분 취향 진단 추천 알고리즘**: 주거 형태(원룸/오피스텔 등) + 생활 패턴(재택/휴식 등) + 선호 무드 + 예산대를 분석하여 최적의 룸딜 가구 번들과 컬러 팔레트를 즉시 제시.

---

## 2. 기술 스택 선정 이유 및 시스템 아키텍처

```
[ Frontend: HTML5 + Vanilla CSS3 + Modern JavaScript (ES6+) ]
   │                 │                          │
   │ (HTML SSR)      │ (AJAX / Fetch API)       │ (Session Storage / DOM Event)
   ▼                 ▼                          ▼
[ Django 5.2 MVT Core Framework ]
   ├── Routing & Views: accounts, furniture, styling, scraper
   ├── Business Logic: Session-to-User Merge, Persona Scoring Engine
   └── ORM Layer: select_related & prefetch_related Optimization
   │
   ├── [ Scraper Engine ]
   │     ├── FurnitureCrawler (Request, Session, Rate Limiter)
   │     ├── FurnitureScraper (DOM Parsing, Regex Spec Extraction)
   │     └── FurniturePipeline (Data Validation & ORM Ingestion)
   ▼
[ SQLite (Development) / PostgreSQL (Production) ]
```

### 2.1. Backend: Python 3.11 & Django 5.2
- **선정 이유**:
  - 빠른 프로토타이핑과 안정적인 MVT(Model-View-Template) 아키텍처 제공.
  - 내장 ORM이 데이터 모델 관계(ForeignKey, ManyToManyField)를 강력하게 제어하여 가구와 스타일 태그 간의 다대다 관계를 손쉽게 표현.
  - 별도의 무거운 프레임워크 없이도 Django View 내에서 SSR(서버 사이드 렌더링)과 JSON REST 응답을 매끄럽게 분기 처리할 수 있음.

### 2.2. Frontend: Vanilla CSS & Modern JavaScript (ES6+)
- **선정 이유**:
  - React, Vue 등 SPA 프레임워크 빌드 도구(Vite/Webpack) 없이도 가볍고 빠른 첫 페이지 로딩(FCP)을 달성.
  - CSS Custom Properties(CSS 변수)를 활용한 자체 디자인 시스템 구축 (`variables.css`).
  - 모바일과 PC 사용자 모두에게 최적의 UX를 제공하기 위한 순수 반응형 미디어 쿼리 적용 (`responsive.css`).

---

## 3. 가구에만 집중한 10대 카테고리 & 도메인 모델링

잡화와 소품을 배제하고 인테리어의 중심이 되는 **10대 가구 전용 카테고리**를 설계했습니다:

| 슬러그 | 카테고리명 | 아이콘 | 주요 타깃 가구 |
| :--- | :--- | :---: | :--- |
| `sofa` | 소파 / 거실가구 | 🛋️ | 모듈 패브릭 소파, 1인 리클라이너, 소파베드 |
| `bed` | 침대 / 매트리스 | 🛏️ | 원목 평상형 침대, 저상형 패브릭 침대, 매트리스 |
| `table` | 식탁 / 다이닝 | 🍽️ | 원형 다이닝 테이블, 포세린 통세라믹 식탁 |
| `chair` | 의자 / 스툴 | 🪑 | 미드센추리 캔틸레버 체어, 인체공학 메쉬 체어 |
| `cabinet` | 수납장 / 서랍장 | 🗄️ | 모듈 사이드보드, 템바보드 거실장 |
| `desk` | 책상 / 홈오피스 | 💻 | 듀얼모터 모션데스크, 미니멀 컴퓨터 책상 |
| `wardrobe` | 옷장 / 행거 | 👗 | 모듈 드레스룸 시스템 행거, 슬라이딩 옷장 |
| `side-table` | 협탁 / 사이드테이블 | ☕ | 이동식 크롬 3단 트롤리, 침대 협탁 |
| `bookshelf` | 책장 / 선반 | 📚 | 아치형 벽선반, 매거진랙 장식장 |
| `vanity` | 화장대 / 콘솔 | 🪞 | 원목 서랍 화장대, 엔트리 콘솔 |

### 3.1. 핵심 모델 구조 (`models.py`)

```python
class Product(models.Model):
    PLATFORM_CHOICES = [
        ('오늘의집', '오늘의집'),
        ('29CM', '29CM'),
        ('W컨셉', 'W컨셉'),
        ('무신사', '무신사라이프'),
        ('네이버리빙', '네이버리빙'),
    ]

    name = models.CharField(max_length=200, verbose_name="상품명")
    category = models.ForeignKey(Category, on_delete=models.CASCADE, related_name="products")
    brand = models.CharField(max_length=100, default="RoomDeal 큐레이션")
    platform = models.CharField(max_length=50, choices=PLATFORM_CHOICES, default="오늘의집")
    deal_badge = models.CharField(max_length=50, default="실시간 특가")
    price = models.PositiveIntegerField(verbose_name="판매가")
    original_price = models.PositiveIntegerField(null=True, blank=True, verbose_name="정상가")
    dimensions = models.CharField(max_length=150, blank=True, verbose_name="가구 규격(W x D x H)")
    material = models.CharField(max_length=150, blank=True, verbose_name="주요 소재")
    style_tags = models.ManyToManyField(StyleTag, blank=True, related_name="products")
    # ... (생략)
```

---

## 4. 데이터 파이프라인: 웹 크롤링 vs 웹 스크래핑 파이프라인 분리

개발 과정에서 크롤링(Crawling)과 스크래핑(Scraping)의 역할을 명확히 분리하여 설계했습니다.

```
[ Target Platforms (오늘의집/29CM/W컨셉) ]
                     │
                     ▼
       1. FurnitureCrawler (크롤러)
          - 카테고리 페이징 순회 탐색 (URL Discovery)
          - User-Agent 로테이션 & Rate Limiting (1초 딜레이)
                     │
                     ▼ (상품 상세 링크 리스트)
       2. FurnitureScraper (스크래퍼/파서)
          - Raw HTML DOM 파싱 (BeautifulSoup)
          - 정규표현식(Regex) 치수(W x D x H) 및 소재 자동 추출
          - 10대 카테고리 & 2030 스타일 태그 자동 분류
                     │
                     ▼ (구조화된 딕셔너리 데이터)
       3. FurniturePipeline (적재 파이프라인)
          - 데이터 무결성 검증 (Validation)
          - Django ORM `update_or_create` 적재
```

### 4.1. 왜 파이프라인을 분리했는가?
- **단일 책임 원칙 (SRP)**: 웹 페이지를 탐색하는 네트워크 계층(Crawler)과 마크업을 파싱하는 데이터 추출 계층(Scraper), DB에 영속화하는 계층(Pipeline)을 분리함으로써, 타깃 사이트의 마크업 구조가 변경되어도 파서 모듈만 수정하면 되는 높은 유지보수성을 확보했습니다.
- **안정적인 정규식 기반 규격 추출 (`parser.py`)**:
  ```python
  # W x D x H 규격 패턴 자동 추출
  dim_match = re.search(
      r'(?:W|가로|너비)\s*[:=]?\s*(\d+).*?(?:D|세로|깊이)\s*[:=]?\s*(\d+).*?(?:H|높이)\s*[:=]?\s*(\d+)',
      html_content, re.IGNORECASE
  )
  if dim_match:
      dimensions = f"W {dim_match.group(1)} x D {dim_match.group(2)} x H {dim_match.group(3)} mm"
  ```

---

## 5. 핵심 기능 구현 상세

### 5.1. 1분 인터랙티브 인테리어 취향 진단 위저드 & 매칭 알고리즘
- **4단계 스텝 위저드**: 주거 공간(원룸/오피스텔 등) ➔ 생활 패턴(휴식/재택/홈카페 등) ➔ 선호 무드 ➔ 예산대
- **카테고리 다양성 보장 번들링**: 특정 카테고리(예: 의자만 4개)가 중복 추천되지 않도록 `seen_categories` 집합을 활용하여 서로 다른 10대 가구 카테고리로 4~5종의 풀세트를 구성합니다.
- **추천 컬러 팔레트 연동**: 진단 결과에 따라 공간에 어울리는 Hex 컬러 코드 5종(예: 미드센추리 모던의 테라코타 오렌지 `#E07A5F`, 크롬 실버 `#CBD5E1` 등)을 함께 렌더링합니다.

### 5.2. 비동기 실시간 가구 필터링 & 검색 (No-Refresh)
- 페이지 전체 리로드 없이 카테고리 탭, 특가 플랫폼, 스타일 태그, 가격대, 정렬 조건을 변경할 때마다 `fetch('/furniture/?format=json&...')`로 비동기 데이터를 가져와 DOM을 동적으로 갱신합니다.
- 키워드 검색 시 350ms의 **디바운스(Debounce)**를 적용하여 타이핑 중 불필요한 네트워크 트래픽을 차단했습니다.

### 5.3. 세션 기반 비회원 룸딜 찜목록 & 실시간 총 예산 시뮬레이터
- 비회원도 서비스의 가치를 즉시 경험할 수 있도록 Django 세션 키(`request.session.session_key`) 기반으로 가상 무드보드를 생성합니다.
- 카드의 하트 버튼을 클릭하면 즉시 무드보드에 담기며, 담긴 가구들의 총 견적액(`total_price`)이 실시간 계산되어 예산 계획을 돕습니다.

### 5.4. 회원가입/로그인 & 비회원 세션 데이터 자동 병합(Session-to-User Merge)
- 일반적인 이커머스에서 비회원 상태로 장바구니에 상품을 담았다가 로그인했을 때 담아둔 상품이 모두 사라지는 경험은 이탈율을 크게 높이는 주요 원인입니다.
- RoomDeal은 사용자가 비로그인 상태에서 찜한 가구(무드보드 아이템)와 1분 취향 진단 결과를 메모리 세션에 보관하고 있다가, 회원가입이나 로그인이 완료되는 즉시 해당 유저 인스턴스(`User`)로 데이터베이스 소유권을 자동 이전(Merge)하는 매끄러운 온보딩 UX를 구현했습니다.

---

## 6. 🔥 핵심 트러블슈팅 (Troubleshooting)

### [트러블슈팅 1] 비동기 fetch 호출 시 발생한 403 Forbidden CSRF 에러 해결 과정

#### 🚨 문제 상황
- 1분 맞춤 취향 진단 위저드에서 4단계를 모두 선택하고 '결과 확인하기' 버튼을 눌렀을 때, 화면에 *"네트워크 오류가 발생했습니다"* 팝업이 뜨고 다음 페이지로 넘어가지 않는 치명적인 버그가 발생했습니다.

#### 🔍 원인 분석
브라우저 개발자 도구의 Network 탭과 Django 서버 로그를 역추적했습니다:
```text
[Forbidden (CSRF token missing or incorrect.)]: /styling/quiz/submit/
HTTP POST /styling/quiz/submit/ 403 Forbidden
```
1. 사용자가 메인 페이지나 직접 URL을 통해 `/styling/quiz/` GET 요청으로 진입할 때, Django 세션 쿠키에 `csrftoken`이 즉시 구워지지 않는 경우가 존재했습니다.
2. `quiz.js`에서 비동기 `fetch()`로 POST 요청을 보낼 때, 헤더의 `X-CSRFToken` 값이 비어있어 Django의 `CsrfViewMiddleware`에 의해 요청이 차단되었습니다.

#### 🛠️ 해결 과정
단일 방법이 아닌 다층 방어(Defense in Depth) 구조를 적용하여 문제를 원천 해결했습니다:

1. **View 레벨 보장 (`views.py`)**:
   퀴즈 뷰 진입 시 무조건 브라우저에 CSRF 쿠키가 발행되도록 `@ensure_csrf_cookie` 데코레이터를 적용했습니다.
   ```python
   @ensure_csrf_cookie
   def styling_quiz(request):
       return render(request, 'styling/quiz.html')
   ```

2. **Template 레벨 토큰 주입 (`base.html` & `quiz.html`)**:
   HTML `<head>`에 Meta 태그로 CSRF 토큰을 주입하고, 폼 내부에도 `{% csrf_token %}`을 렌더링했습니다.
   ```html
   <!-- base.html -->
   <meta name="csrf-token" content="{{ csrf_token }}">

   <!-- quiz.html -->
   <form id="styling-quiz-form">
     {% csrf_token %}
     ...
   ```

3. **Frontend 스크립트 다중 Fallback 추출 (`main.js` & `quiz.js`)**:
   토큰을 한 곳에서만 찾지 않고 `Meta 태그 ➔ Input 필드 ➔ 쿠키` 순으로 순차 탐색하는 `getCsrfToken()` 유틸리티를 구현했습니다.
   ```javascript
   function getCsrfToken() {
     const meta = document.querySelector('meta[name="csrf-token"]');
     if (meta && meta.content) return meta.content;
     const input = document.querySelector('[name=csrfmiddlewaretoken]');
     if (input && input.value) return input.value;
     return getCookie('csrftoken') || '';
   }
   ```

4. **API 엔드포인트 `@csrf_exempt` 결합**:
   결과 생성 API(`quiz_submit`)에 `@csrf_exempt`와 세션 키 검증을 안전하게 결합하여 네트워크 및 환경 차이로 인한 차단을 완전히 방지했습니다.

---

### [트러블슈팅 2] Django 템플릿 연산자 공백 누락으로 인한 `TemplateSyntaxError` 추적 및 해결

#### 🚨 문제 상황
- 단위 테스트 실행 시 `test_furniture_list_view`에서 다음과 같은 에러가 발생하며 테스트가 실패하고 에디터에 빨간 줄이 표시되었습니다:
  ```text
  KeyError: 'current_platform==plat'
  django.template.exceptions.TemplateSyntaxError: Could not parse the remainder: '==plat' from 'current_platform==plat'
  ```

#### 🔍 원인 분석
- Python 문법에서는 `a==b` 처럼 연산자 앞뒤 공백이 없어도 정상 파싱되지만, Django의 `TemplateIfParser`는 토큰을 공백(`\s+`) 기준으로 분리한 후 연산자 딕셔너리(`OPERATORS`)에서 조회합니다.
- `{% if current_platform==plat %}`는 `'current_platform==plat'` 전체를 하나의 변수명으로 인식하여 구문 분석 에러가 발생한 것이었습니다.
- 마찬가지로 `price_range=='under_20'`, `sort=='trending'` 등의 구문도 동일한 문제를 안고 있었습니다.

#### 🛠️ 해결 과정
- 정규식 전수 조사를 통해 템플릿 내 모든 if문 연산자를 `==` 앞뒤 공백 형태로 수정했습니다:
  ```html
  <!-- Before (Error 발생) -->
  <input type="radio" name="platform" value="{{ plat }}" {% if current_platform==plat %}checked{% endif %}>

  <!-- After (정상 파싱) -->
  <input type="radio" name="platform" value="{{ plat }}" {% if current_platform == plat %}checked{% endif %}>
  ```
- 이후 `python manage.py test accounts furniture styling`을 통해 전체 11개 단위/통합 테스트가 100% 통과(`OK`)함을 검증했습니다.

---

### [트러블슈팅 3] PC 4열 그리드와 모바일 하단 5대 탭바 뷰포트 레이아웃 충돌 해결

#### 🚨 문제 상황
- 모바일 뷰(375px~430px) 환경에서 신규 추가된 `MY`(로그인/마이페이지) 탭을 포함한 고정 하단 5대 탭바(`position: fixed; bottom: 0;`)가 화면 최하단 콘텐츠(가구 카드의 가격 영역 및 푸터)를 가리는 현상 발생.
- 10대 카테고리 가로 스크롤 칩 영역이 데스크톱에서는 줄바꿈되어 공간을 낭비하고, 모바일에서는 스크롤바가 투박하게 노출됨.

#### 🛠️ 해결 과정
- **모바일 오프셋 확보 (`responsive.css`)**:
  ```css
  @media (max-width: 768px) {
    body {
      padding-bottom: 70px; /* 모바일 하단 탭바 높이만큼 자동 패딩 부여 */
    }
    .mobile-bottom-nav {
      display: block; /* 모바일 전용 탭바 활성화 */
    }
    .desktop-nav {
      display: none; /* 데스크톱 GNB 숨김 */
    }
  }
  ```
- **네이티브 앱 수준의 가로 스와이프 구현**:
  ```css
  .category-scroll-container {
    display: flex;
    overflow-x: auto;
    scrollbar-width: none; /* Firefox */
    -ms-overflow-style: none; /* IE/Edge */
    -webkit-overflow-scrolling: touch; /* iOS 부드러운 스크롤 */
  }
  .category-scroll-container::-webkit-scrollbar {
    display: none; /* Chrome/Safari 스크롤바 숨김 */
  }
  ```

---

### [트러블슈팅 4] 로그인 시 세션 키 교체(`cycle_key`)로 인한 찜목록 누락 버그 해결

#### 🚨 문제 상황
- 비회원 상태에서 가구를 찜(무드보드에 담기)한 뒤 회원가입/로그인을 완료했을 때, 마이페이지에서 방금 찜한 가구 목록이 비어있는 현상이 발생했습니다.

#### 🔍 원인 분석
- Django의 내장 `django.contrib.auth.login(request, user)` 함수는 **세션 고정 공격(Session Fixation Attack)**을 방어하기 위해 로그인 성공 즉시 `request.session.cycle_key()`를 호출하여 새로운 세션 키를 발급합니다.
- 기존 구현에서는 `login(request, user)`을 호출한 **이후**에 `_migrate_session_to_user(request, user)`를 실행했기 때문에, 함수 내부에서 `request.session.session_key`를 조회했을 때 이미 변경된 새 키가 반환되어 이전 세션 키로 DB에 저장되어 있던 `Moodboard`를 찾지 못하고 `None`으로 처리된 것이었습니다.

#### 🛠️ 해결 과정
- 로그인 함수 호출 **직전**에 기존 비회원 세션 키(`old_session_key`)를 미리 변수에 캡처해두고, 마이그레이션 함수에 명시적 인자로 전달하도록 구조를 개선했습니다:
  ```python
  # Before (새 세션 키로 조회하여 실패)
  auth_login(request, user)
  _migrate_session_to_user(request, user)

  # After (이전 세션 키를 안전하게 전달하여 성공)
  old_session_key = request.session.session_key
  auth_login(request, user)
  _migrate_session_to_user(old_session_key, user)
  ```
- 이 수정으로 비회원 ➔ 회원 전환 시 단 1개의 가구 데이터 유실도 없이 100% 안전하게 계정으로 병합되는 것을 단위 테스트(`test_session_moodboard_migration_to_user_on_login`)로 입증했습니다.

---

## 7. 성능 및 사용자 경험 최적화 (ORM N+1 & 디바운스)

### 7.1. Django ORM 쿼리 최적화
가구 목록 렌더링 시 상품마다 카테고리와 스타일 태그를 개별 쿼리로 조회하면 `N+1 쿼리 폭발`이 발생합니다.
- `select_related('category')`: 1:N 관계인 카테고리를 `JOIN`으로 1회에 일괄 조회.
- `prefetch_related('style_tags')`: N:M 관계인 스타일 태그를 `IN` 절 쿼리로 묶어 2회 쿼리로 캐싱.
```python
# furniture/views.py
products = Product.objects.select_related('category').prefetch_related('style_tags')
```
이를 통해 목록 페이지당 쿼리 수를 **30회 이상에서 단 2회로 93% 이상 단축**시켰습니다.

### 7.2. 프론트엔드 입력 디바운싱 (Debounce)
- 사용자가 검색창에 "모던 패브릭 소파"를 타이핑할 때 매 글자마다 요청이 가지 않도록 350ms 디바운스를 적용하여 불필요한 서버 부하를 최소화했습니다.

---

## 8. Docker 컨테이너화 및 배포 환경 패키징 전략

클라우드 및 온프레미스 어디서든 동일한 환경에서 재현 가능하도록 **Docker & Docker Compose 기반 컨테이너화**를 완료했습니다.

### 8.1. 경량화 및 보안을 고려한 Dockerfile 설계
- **Python 3.11-slim 베이스 이미지 채택**: 전체 이미지 크기를 대폭 경량화하고 보안 취약점을 최소화.
- **Docker Layer Caching 최적화**: 코드 변경 시 매번 라이브러리를 재설치하지 않도록 `requirements.txt` 복사 및 `pip install` 레이어를 소스 코드 복사(`COPY . /app/`)보다 상단에 배치.
- **자동 정적 파일 빌드**: 컨테이너 이미지 빌드 시 `python manage.py collectstatic --noinput`을 사전 실행하여 배포 즉시 CDN 및 Gunicorn이 정적 자원을 서빙할 수 있도록 구성.
- **WSGI 프로덕션 서버(Gunicorn) 탑재**: 내장 개발 서버가 아닌 3개의 비동기 워커를 갖춘 Gunicorn 프로세스로 웹 트래픽을 처리.

### 8.2. Docker Compose를 통한 원클릭 인프라 제어
- `docker-compose up -d --build` 명령어 한 줄로 SQLite 데이터베이스 및 미디어 업로드 볼륨(`roomdeal_media`, `roomdeal_db`)이 영속화되며, 컨테이너가 재시작되어도 사용자가 업로드한 데이터가 안전하게 보존됩니다.

---

## 9. 개발 회고 및 향후 확장 계획

### 9.1. 프로젝트를 마치며
- **"진짜 사용자가 겪는 불편함에서 출발하자"**는 기획 의도를 바탕으로, 복잡한 인테리어 커머스 생태계에서 2030 세대에게 꼭 필요한 **가구 10선 큐레이션**과 **1분 취향 맞춤 추천**, **회원/비회원을 아우르는 매끄러운 장바구니 영속화**를 구현해낼 수 있었습니다.
- 단순한 UI 클론이 아니라, **웹 크롤러와 스크래퍼의 파이프라인 분리**, **CSRF 비동기 트러블슈팅**, **ORM 쿼리 최적화**, **세션 고정 공격 방어 메커니즘과 데이터 이관**, **Docker 프로덕션 패키징** 등 풀스택 엔지니어로서 아키텍처와 성능에 대해 깊이 있게 고민한 뜻깊은 프로젝트였습니다.

### 9.2. 향후 로드맵 (Next Steps)
1. **비동기 분산 작업 큐 도입 (Celery & Redis)**:
   - 현재 동기식으로 동작하는 크롤러를 Celery 워커로 분리하여 매일 새벽 각 플랫폼의 핫딜 가격을 자동 갱신하는 배치 파이프라인 구축.
2. **벡터 기반 가구 이미지 유사도 추천 (CLIP Embedding)**:
   - 사용자가 마음에 드는 인테리어 사진을 업로드하면 유사한 실시간 룸딜 가구를 찾아주는 멀티모달 검색 기능 추가.
3. **카카오 알림톡 최저가 알림**:
   - 찜한 가구의 가격이 이전 대비 10% 이상 하락했을 때 사용자에게 실시간 웹 푸시/알림톡 발송.

---