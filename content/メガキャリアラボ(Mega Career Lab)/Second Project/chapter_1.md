---
tags:
  - 파이썬
  - 데이터분석
  - 데이터전처리
title: （日韓の高齢化分析 第1編）地域別の高齢化問題の定義、および医療・介護インフラに関するデータ収集
aliases:
  - データ分析レポート 第1章
  - 問題の定義およびデータ収集
created: 2026-09-02
status: Version 1.0
---
## 주제: 지방 소멸 위기와 고령화 인프라 격차

> [!abstract] 배경 및 목적
> * **문제점:** 한국과 일본은 전 세계적으로 고령화 속도가 가장 빠른 국가이나, 지역별 의료 및 돌봄 인프라 대응 수준은 심각한 불균형을 보임
> * **문제의 핵심:** 인프라가 뒷받침되지 않은 채 진행되는 지방의 고령화는 의료 공백과 돌봄 부담을 가중시키며, 궁극적으로 '지방 소멸'을 가속화하는 근본 원인
> * **분석 목표:** 양국의 고령화율, 인구 1만 명당 병상 수 및 요양기관 수, 자체 산출한 '인프라 격차지수'를 실증 데이터로 추적하여, 국가적 고령화 위기 극복을 위한 정책적 대안을 모색

---
## Chapter 1. 데이터 수집 및 전처리 파이프라인

| 항목        | 내용                                                                |
| :-------- | :---------------------------------------------------------------- |
| **분석 대상** | 대한민국 17개 시·도 및 일본 47개 도도부현 (총 **64개 광역자치단체**)                     |
| **분석 기간** | **2015년 ~ 2024년** (10개년 시계열, 양국 공통 인프라 비교 기준 연도: **2023년**)       |
| **공식 출처** | 한국 통계청 국가통계포털(KOSIS Open API) · 일본 총무성 통계국(e-Stat API)            |
| **구현 환경** | Python 3 (`requests`, `pandas`, `sqlite3`, `matplotlib`) · SQLite |

## 0. 요약

본 챕터에서는 한국과 일본 64개 지역의 10년 치 고령화 및 의료, 돌봄 인프라 데이터를 자동으로 수집, 정제하기 위해 구축 및 **서로 형식이 다른 원천 CSV 6종을 단일 RDMS로 통합하는 과정**을 기술

1. 데이터 수집: 한국(KOSIS)과 일본(e-stat) 공식 통계 서버에 직접 연동하여 원천 데이터 6종(총 20,666행)을 확보
2. 데이터 표준화 및 비교 체계 구축: 한국과 일본의 각기 다른 행정구역, 단위, 언어, 조사 양식이 다른 데이터를 동일한 기준(64개 광역 지역 * 연도)으로 통합하고, 지역 간 인구 규모 차이를 보정하기 위해서 인구 1만 명당 병상 수, 요양기관 수 및 전년 대비 인구 증감률을 산출
3. 단일 DB: 데이터 정제 결과를 RDBMS로 적재 후 `aging_infra.db` 생성

## 1. 전체 데이터 처리 파이프라인

- 전체 시스템은 총 3개의 파이썬 파일로 구성됩니다.
- 각 파일은 독립적으로 실행 및 유지보수 할 수 있도록 역할 분리

**① 한국 데이터 수집 → ② 일본 데이터 수집 → ③ 원천 CSV 6종 통합 및 DB 적재**

##### 전체 데이터 처리 흐름
단순히 CSV를 합치는게 아니라, 한국과 다른 서로 다른 원본 통계구조를 동일한 지역-연도 분석 구조로 변환하는 과정

```text
[한국 KOSIS API]
        │
        ▼
collect_kosis_korea.py
        │
        ├─ 고령인구비율
        ├─ 의료기관병상수
        └─ 장기요양기관현황
        │
        ▼
data/raw/*.csv
        │
        │
        ├───────────────────────────────┐
        │                               │
        │                               │
[e-Stat API]                            │
        │                               │
        ▼                               │
collect_estat_japan.py                  │
        │                               │
        ├─ 총인구 / 65세 이상 인구        │
        ├─ 의료 병상 수                  │
        └─ 개호노인복지시설 수            │
        │                               │
        ▼                               │
data/raw/*.csv                          │
        │                               │
        └───────────────┬───────────────┘
                        ▼
             preprocess_and_load.py
                        │
                        ├─ 한국 17개 시도 필터링
                        ├─ 일본 47개 도도부현 정리
                        ├─ 항목명 표준화
                        ├─ Long → Wide 변환
                        ├─ 국가별 데이터 병합
                        ├─ 파생지표 계산
                        │
                        ▼
                aging_infra.db
                        │
             ┌──────────┼──────────┐
             ▼          ▼          ▼
        Dim_Region   Dim_Date   Fact_RegionStats
```

## 2. 전체 데이터 수집

### 2.1. 주요 지표 및 수집 출처
한일 양국의 정부 공식 통계 포털 원천 데이터를 직접 수집 혹은 API 호출을 진행.
* **한국 (KOSIS 국가데이터처):** 
  * 고령인구비율(한국, 시도) [LINK](https://kosis.kr/statHtml/statHtml.do?orgId=101&tblId=DT_1YL20631)
  * 시도별 장기요양기관 현황(한국, 시도) [LINK](https://kosis.kr/statHtml/statHtml.do?orgId=350&tblId=DT_35006_N019)
  * 인구 천 명당 의료기관 병상수(한국, 시도) [LINK](https://kosis.kr/visual/eRegionJipyo (themaId=A_01_03))
* **일본 (e-Stat 정부통계포털):** 
  * 인구추계(일본, 도도부현) [LINK](https://e-stat.go.jp/stat-search/files?toukei=00200502)
  * 사회·인구통계체계의 의료 및 복지 분야 지표(일본, 도도부현)[LINK](https://e-stat.go.jp/stat-search/files?toukei=00200502)

### 2.2. 데이터 수집 파이프라인

* 사전준비 (1): 파이썬 설치 및 라이브러리 설치
1. 파이썬 및 아나콘다 설치
2. 파이썬 `requests`,`pandas` 라이브러리를 설치

```bash
pip install requests pandas
```

사전준비 (2): e-stat 회원가입
1. https://www.e-stat.go.jp 회원가입 (이메일 인증)
2. 마이페이지 > API機能 에서 appId 발급
3. 프로젝트 루트(고령화/)에 .env 파일을 만들고 아래처럼 채워넣기: ESTAT_APP_ID=발급받은_appId 

사전준비 (3): kosis 회원가입
1. https://kosis.kr 회원가입
2. 로그인 후 Open API > 활용신청 > 인증키 발급 (자동승인, 즉시 발급)

#### 2.2.1 e-Stat API로 일본 도도부현별 고령화·의료·복지 데이터 수집

- **수집 범위:** 2015~2024년 일본 47개 도도부현별 인구추계(총인구·65세 이상 인구), 의료 병상수(병원·일반진료소), 복지 시설수(개호노인복지시설).

- 데이터 전처리
1. **연속 시계열 확보:** 5년 주기 국세조사 대신 매년 발표되는 **인구추계(統計表010)** 두 시리즈(2015~2019년, 2020~2024년)를 결합하고, '천 명(千人)' 단위에 `1,000`을 곱해 실제 인원수로 맞췄습니다.
2. **대용량 누락 방지(페이지네이션):** e-Stat API의 1회 10만 건 상한 때문에 데이터가 잘리는 문제를 막기 위해 `NEXT_KEY` 기준으로 끝까지 반복 수신합니다.
3. **이중 집계 방지 및 조사양식 통일:** 시·정·촌(레벨 2)과 하위 구(레벨 3)가 섞여 있어 **레벨 2 행만 선별**한 뒤 도도부현 단위로 합산하고, 2018년 전후 조사 양식 변경(`詳細票`→`基本票`)으로 갈라진 복지 항목명을 하나로 통일했습니다.

##### 파이썬 소스코드
```python
# collect_estat_japan.py — 레벨 2만 선별하여 도도부현 단위로 합산 (이중 집계 방지)
def aggregate_to_prefecture(df: pd.DataFrame, area_levels: dict) -> pd.DataFrame:
    df = df.copy()
    # 각 지역 코드의 행정구역 단계(1=도도부현, 2=시·정·촌, 3=구) 매핑
    df["area_level"] = df["@area"].map(area_levels)
    # 레벨 3('구')은 상위 레벨 2('시')에 이미 포함되므로 레벨 2만 추출
    muni = df[df["area_level"] == "2"].copy()

    # "北海道 札幌市"에서 앞부분("北海道")만 분리해 도도부현 이름으로 사용
    muni["prefecture"] = muni["area_name"].str.split(" ", n=1).str[0]
    muni["value"] = pd.to_numeric(muni["$"], errors="coerce")
    # 조사양식 차이(상세표/기본표)로 나뉜 복지 항목명을 단일 명칭으로 통일
    muni["cat01_name"] = muni["cat01_name"].replace(CAT01_NAME_UNIFY)

    # 같은 도도부현 · 항목 · 연도끼리 합산
    return muni.groupby(["prefecture", "cat01_name", "time_name"], as_index=False)["value"].sum()
```

#### 2.2.2 KOSIS Open API로 한국 시도별 고령화·인구·인프라 데이터 수집

* **수집 범위:** 2015~2024년 전국 시·도별 고령인구비율(`DT_1YL20631`), 의료기관병상수(`DT_1YL20971`), 장기요양기관현황(`DT_35006_N019`).

* 보안 관리를 위해 인증키(`KOSIS_API_KEY`)를 코드에서 분리하여 `.env` 파일에서 로드

- 통계표별 분류축 개수(`objL1`, `objL2`)에 맞춰 요청 파라미터를 자동 구성하며, 장기요양기관 표의 세부 시설유형 열(`C2_NM` → `category2`)을 보존하고 불필요한 HTML 줄바꿈 태그(`<br>`)를 즉시 제거

##### 파이썬 소스코드
```python
# collect_kosis_korea.py — 수집할 3개 통계표 설정 및 응답 열 정제
KOSIS_TABLES = {
    "고령인구비율": ("101", "DT_1YL20631", 1),      # 총인구·65세이상·고령화율 포함
    "장기요양기관현황": ("350", "DT_35006_N019", 2), # 지역(objL1) + 시설유형(objL2) 2개 축 필요
    "의료기관병상수": ("101", "DT_1YL20971", 1),    # 총병상수 포함
}

# 분류 기준 개수만큼 objL1="ALL", objL2="ALL"... 자동 생성
for i in range(1, obj_l_count + 1):
    params[f"objL{i}"] = "ALL"

# 필요한 5개 열만 추려 이해하기 쉬운 영문 컬럼명으로 변경 (C2_NM 유지가 핵심)
keep_cols = [c for c in ["C1_NM", "C2_NM", "PRD_DE", "ITM_NM", "DT"] if c in df.columns]
df = df[keep_cols].rename(columns={
    "C1_NM": "region", "C2_NM": "category2", "PRD_DE": "year", "ITM_NM": "item", "DT": "value"
})

# 항목명에 섞여 있는 HTML 줄바꿈 태그 제거
df["item"] = df["item"].str.replace("＜br＞", "", regex=False).str.replace("<br>", "", regex=False)
```

#### 2.2.3 원시 데이터 CSV 파일 6종 데이터 통합 및 적재

- 한국 CSV 3종류 데이터와 일본 CSV 3종류 데이터를 동일한 스키마로 데이터 정제 및 병합하고 파생 지표 계산 및 파생 변수 생성

## 한국 및 일본 원천 데이터 6종류 수집 현황

| 국가  | 원천 파일명 (`data/raw/`)          | 원천 행 수 | 주요 포함 항목            | 전처리 핵심 조치                          |
| :-: | :---------------------------- | -----: | :------------------ | :--------------------------------- |
| 한국  | `kosis_고령인구비율.csv`            | 7,380행 | 전체인구, 65세이상인구, 고령화율 | 17개 시·도만 선별 후 가로 펼침(`pivot`)       |
| 한국  | `kosis_의료기관병상수.csv`           | 7,342행 | 총병상수(A) 등           | 17개 시·도 및 `총병상수(A)` 행만 선별          |
| 한국  | `kosis_장기요양기관현황.csv`          | 3,312행 | 시설유형별 기관수           | 전국 `합계` 제외, `category2 == "계"`만 선별 |
| 일본  | `estat_A_인구세대_prefecture.csv` |   940행 | 총인구, 65세이상인구 (10년)  | `"年度"` 제거 후 가로 펼침, 고령화율 직접 계산      |
| 일본  | `estat_I_의료_prefecture.csv`   |   846행 | 병원·일반진료소 병상수 (9년)   | 도도부현·연도별 2개 병상 항목 합산               |
| 일본  | `estat_J_복지_prefecture.csv`   |   846행 | 개호노인복지시설 수·정원 (9년)  | 정원 제외, `介護老人福祉施設数`(시설 수)만 선별       |

**서로 다른 CSV 파일 6개를 하나의 분석용 DB로 합치는 과정**

1. 엑셀 필터링: 불필요한 하위 행정구역 중복 행 제거
2. 가로 펼치기: 세로 항목을 가로 열로 피벗
3. 가로 결합: 국가별 3개 표를 지역 + 연도로 결합
4. 세로 결합: 한국의 17개 지역, 일본의 47개의 지역 결합
5. 파생 지표 및 파생 변수 계산: 인구증감률, 1만 명 당 병상 및 요양
6. DB 정규화 적재: 총 3개의 스키마 생성(Dim_Region, Dim_Date, Fact_RegionStats)


#### 1, 2. 분석 대상 필터링 및 세로 → 가로 재구조화 (pivot_table)

원천 파일에 섞여 있는 하위 시, 군, 구나 세부 시설 행을 먼저 걸러내고, 세로로 쌓여 있던 인구 항목들을 가로 열(Wide Format)로 펼처 지역 및 연도 당 1행으로 정리

```python
# preprocess_and_load.py — 한국 데이터 필터링 및 가로 펼치기(pivot_table)
pop = pd.read_csv(os.path.join(RAW_DIR, "kosis_고령인구비율.csv"))
pop["value"] = pd.to_numeric(pop["value"], errors="coerce")
pop = pop[pop["region"].isin(KR_REGIONS_17)]  # 시·군·구 제외, 17개 시·도만 선별

# 세로로 쌓인 3개 항목(전체인구·65세이상·고령화율)을 가로 열로 펼치기
pop = pop.pivot_table(index=["region", "year"], columns="item", values="value", aggfunc="first").reset_index()

pop = pop.rename(columns={
    "65세이상인구(A)": "elderly_pop",
    "전체인구(B)": "total_pop",
    "고령인구비율(A÷B×100)": "aging_rate",
})

# 장기요양기관은 세부 시설유형 중복을 막기 위해 전체 합계("계") 행만 추출
care = care[(care["region"] != "합계") & (care["item"] == "기관수") & (care["category2"] == "계")]
```

**변환 전: `kosis_고령인구비율.csv` 실제 서울 2023년 원천 데이터**

| region | year | item            |     value |
| :----- | :--: | :-------------- | --------: |
| 서울특별시  | 2023 | 전체인구(B)         | 9,386,034 |
| 서울특별시  | 2023 | 65세이상인구(A)      | 1,733,580 |
| 서울특별시  | 2023 | 고령인구비율(A÷B×100) |      18.5 |

**변환 후: `pivot_table` 적용 결과**

| region | year | total_pop | elderly_pop | aging_rate |
| :----- | :--: | --------: | ----------: | ---------: |
| 서울특별시  | 2023 | 9,386,034 |   1,733,580 |       18.5 |

#### 3. 국가별 CSV 3종 가로 병합 → pivot_table의 merge

각 국가 내부에서 따로 관리되던 인구 테이블 + 병상수 테이블 + 요양기관 테이블 3개를 지역 및 연도를 기준 키(Key)로 삼아 왼쪽 기준 병합(how='left')으로 옆으로 이어 붙임

```python
# preprocess_and_load.py — 지역+연도 기준으로 3개 표 가로 병합 (VLOOKUP 원리)
df = (
    pop # 인구 테이블 존재
    .merge(beds, on=["region", "year"], how="left")  # 병상수 왼쪽으로 붙이기
    .merge(care, on=["region", "year"], how="left")  # 요양기관수 왼쪽으로 붙이기
)
```

**한국 3개 표 병합 결과 예시: 서울특별시 2023년**

| region | year | total_pop | elderly_pop | aging_rate | medical_beds _(병상수 CSV)_ | care_facility_count _(요양 CSV)_ |
| :----- | :--: | --------: | ----------: | ---------: | -----------------------: | -----------------------------: |
| 서울특별시  | 2023 | 9,386,034 |   1,733,580 |       18.5 |                   90,338 |                          3,711 |

일본도 동일한 방식으로 `prefeature + year` 기준으로 3장을 결합
(2023년 도쿄도 기준: 병원 병상 수: 125,457 + 일반진료소 병상수: 3,329 = 총 128,786병상, 기호노인복지시설 587)

#### 4. 한국과 일본 스키마 통일 및 세로 통합 (pd.concat)

두 나라의 표를 하나의 통합 테이블로 쌓기 전에 연도 형식·언어·지표 유무를 완전히 통일한 뒤 한국 표(17개 시·도) 아래에 일본 표(47개 도도부현)를 세로로 결합

```python
# preprocess_and_load.py — 일본 표 표준화 후 한·일 세로 통합
# 1) 일본 표에 없는 고령화율 직접 계산 + 한자 지명을 한글로 변환
df["aging_rate"] = df["elderly_pop"] / df["total_pop"] * 100
df["region_name_kr"] = df["prefecture"].map(JP_PREF_KR)  # 예: "東京都" -> "도쿄도"
df["region_name_local"] = df["prefecture"]
df["country"] = "JP"

# 2) 열 순서를 통일한 한국(kr)과 일본(jp) 표를 세로로 하나로 이어 붙이기
combined = pd.concat([kr, jp], ignore_index=True)
```

**한·일 세로 통합 결과 예시: 2023년 서울 vs 도쿄**

| country | region_name_kr | region_name_local | year |  total_pop | elderly_pop | aging_rate | medical_beds | care_facility_count |
| :-----: | :------------- | :---------------- | :--: | ---------: | ----------: | ---------: | -----------: | ------------------: |
|   KR    | 서울특별시          | _(NULL)_          | 2023 |  9,386,034 |   1,733,580 |      18.50 |       90,338 |               3,711 |
|   JP    | 도쿄도            | 東京都               | 2023 | 14,086,000 |   3,205,000 |      22.75 |      128,786 |                 587 |

#### 5. 공정 비교를 위한 파생지표 3종 산출

지역마다 전체 인구 규모가 크게 다르므로(예: 도쿄도 약 1,409만 명 vs 소규모 지방 약 50~60만 명), 단순 총량이 아닌 **인구 비례 밀도 지표와 변화율** 3가지를 추가 계산

```python
# preprocess_and_load.py — 전년 대비 인구증감률 및 인구 1만 명당 인프라 산출
def add_derived_columns(df: pd.DataFrame) -> pd.DataFrame:
    df = df.sort_values(["country", "region_name_kr", "year"]).copy()
    # 같은 지역 안에서 바로 윗줄(작년)의 총인구 가져오기
    prev_pop = df.groupby(["country", "region_name_kr"])["total_pop"].shift(1)
    df["pop_change_rate"] = (df["total_pop"] - prev_pop) / prev_pop * 100
    # 인구 1만 명당 병상 수 및 요양기관 수 계산
    df["medical_beds_per_10k"] = df["medical_beds"] / (df["total_pop"] / 10_000)
    df["care_facility_per_10k"] = df["care_facility_count"] / (df["total_pop"] / 10_000)
    return df
```

| 파생 변수명                  | 계산 수식                              | 도입 목적                      | 서울(2023) | 도쿄(2023) |
| :---------------------- | :--------------------------------- | :------------------------- | -------: | -------: |
| `pop_change_rate`       | `(당해 총인구 - 전년 총인구) ÷ 전년 총인구 × 100` | 지역별 인구 유입·유출 추세 파악         | `-0.45%` | `+0.34%` |
| `medical_beds_per_10k`  | `총 병상 수 ÷ (총인구 ÷ 10,000)`          | 인구 규모 차이를 제거한 의료 인프라 밀도 비교 |  `96.25` |  `91.43` |
| `care_facility_per_10k` | `요양기관 수 ÷ (총인구 ÷ 10,000)`          | 인구 규모 차이를 제거한 돌봄 인프라 밀도 비교 |   `3.95` |   `0.42` |

#### 6. 데이터베이스 정규화 적재 (스타 스키마 구성)

최종 통합 데이터는 중복 텍스트 저장을 줄이고 데이터 조회 성능을 높이기 위해 **차원 테이블(Dim) 2개와 사실 테이블(Fact) 1개**로 분리하여 SQLite(`aging_infra.db`)에 적재

```python
# preprocess_and_load.py — 지역·연도 ID 매핑 후 SQLite DB 3개 테이블 적재
def build_fact(df: pd.DataFrame, dim_region: pd.DataFrame, dim_date: pd.DataFrame) -> pd.DataFrame:
    fact = df.merge(dim_region, on=["country", "region_name_kr", "region_name_local"], how="left")
    fact = fact.merge(dim_date, on="year", how="left")
    return fact[["region_id", "date_id", "aging_rate", "pop_change_rate",
                 "medical_beds_per_10k", "care_facility_per_10k"]]

# 설계도(create_tables.sql)대로 빈 테이블 생성 후 pandas 표 3개를 DB에 일괄 저장
conn = sqlite3.connect(DB_PATH)
with open(DDL_PATH, encoding="utf-8") as f:
    conn.executescript(f.read())

dim_region.to_sql("Dim_Region", conn, if_exists="append", index=False)
dim_date.to_sql("Dim_Date", conn, if_exists="append", index=False)
fact.to_sql("Fact_RegionStats", conn, if_exists="append", index=False)
conn.commit()
```

| DB 테이블명            |   구분   | 행 수  | 주요 컬럼                                                                                                    | 설계 의의                             |
| :----------------- | :----: | :--: | :------------------------------------------------------------------------------------------------------- | :-------------------------------- |
| `Dim_Region`       | 지역 차원표 | 64행  | `region_id`, `country`, `region_name_kr`, `region_name_local`                                            | 한국 17 + 일본 47개 지역에 고유 ID(1~64) 부여 |
| `Dim_Date`         | 연도 차원표 | 10행  | `date_id`, `year`                                                                                        | 2015~2024년 시계열 기준 ID(1~10) 관리     |
| `Fact_RegionStats` | 핵심 수치표 | 640행 | `region_id`, `date_id`, `aging_rate`, `pop_change_rate`, `medical_beds_per_10k`, `care_facility_per_10k` | 지역·연도 ID와 4대 핵심 분석 지표만 경량 저장      |
