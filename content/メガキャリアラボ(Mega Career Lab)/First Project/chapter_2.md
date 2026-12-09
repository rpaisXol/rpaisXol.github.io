---
tags:
  - 데이터분석
  - 파이썬
  - 데이터전처리
title: （日韓の高齢化分析 第2編）収集した日韓のインフラデータの前処理および探索的データ分析（EDA）
aliases:
  - データ分析報告書 第2章
  - データ前処理および探索的データ
created: 2026-09-02
status: Version 1.0
---
## 주제: 지방 소멸 위기와 고령화 인프라 격차

> [!abstract] 배경 및 목적
> * **문제점:** 한국과 일본은 전 세계적으로 고령화 속도가 가장 빠른 국가이나, 지역별 의료 및 돌봄 인프라 대응 수준은 심각한 불균형을 보임
> * **문제의 핵심:** 인프라가 뒷받침되지 않은 채 진행되는 지방의 고령화는 의료 공백과 돌봄 부담을 가중시키며, 궁극적으로 '지방 소멸'을 가속화하는 근본 원인
> * **분석 목표:** 양국의 고령화율, 인구 1만 명당 병상 수 및 요양기관 수, 자체 산출한 '인프라 격차지수'를 실증 데이터로 추적하여, 국가적 고령화 위기 극복을 위한 정책적 대안을 모색

---
## Chapter 2. SQL 기반 데이터 정제·검증 및 ERD 모델링

| 항목           | 내용                                                                                                                                         |
| :----------- | :----------------------------------------------------------------------------------------------------------------------------------------- |
| **정제 범위**    | 원천 CSV 7종(총 **29,198행**) → 최종 분석 마트 **576행** (64개 지역 × 9개년)                                                                                |
| **확정 분석 기간** | **2015년 ~ 2023년 (9개년)** — 한·일 양국 모두 인구·인프라 결측치가 **0건**인 완전 공통 구간                                                                           |
| **최종 산출 모델** | 차원 테이블 **3종**(`Dim_Country`, `Dim_Region`, `Dim_Date`) · 사실 테이블 **1종**(`Fact_RegionStats`) · 주제별 뷰 **2종**(`Fact_Population`, `Fact_Infra`) |

## 2.1 SQL 정제

- 원천 CSV 7종(총 29,198행)을 **18단계의 SQL 스크립트로 데이터 정제·통합·검증
- 데이터 모델(ERD)을 구축한 과정을 보고

## 2.2 전체 SQL 정제 과정

18개의 SQL 스크립트: 4단계 파이프라인으로 순차 실행
1. 원천 적재 틀 생성(`00`)
2. 원천별 1:1 정제(`01~07`)
3. 한·일 병합 및 파생지표 산출(`08~12`) 
4. 최종 ERD 테이블·뷰 구축(`13~17`)

|   단계    | 파일명                                                                                                                 | 입력 테이블 → 생성 테이블                                      |      행 수 변화      | 핵심 처리 내용                                         |
| :-----: | :------------------------------------------------------------------------------------------------------------------ | :--------------------------------------------------- | :--------------: | :----------------------------------------------- |
| **1단계** | [00_create_raw_tables.sql](file:///d:/메가커리어랩_첫번쨰프로젝트/데이터정제_sql_cleaning_최종본/00_create_raw_tables.sql)               | CSV 7종 → `raw_*` (7개) + `map_jp_prefecture`          |  29,198행 + 47행   | 원천 적재용 테이블 7개 및 일본 47도도부현 한글 매핑표 생성              |
| **2단계** | [01_clean_estat_A.sql](file:///d:/메가커리어랩_첫번쨰프로젝트/데이터정제_sql_cleaning_최종본/01_clean_estat_A.sql)                       | `raw_estat_A` → `cleaned_estat_A`                    |  940 → **470행**  | 일본 인구 세로→가로 피벗, `'年度'` 제거, 한글 지명 매핑              |
| **2단계** | [02_clean_estat_I.sql](file:///d:/메가커리어랩_첫번쨰프로젝트/데이터정제_sql_cleaning_최종본/02_clean_estat_I.sql)                       | `raw_estat_I` → `cleaned_estat_I`                    |  846 → **423행**  | 일본 병원·일반진료소 병상수 합산 (`GROUP BY + SUM`)            |
| **2단계** | [03_clean_estat_J.sql](file:///d:/메가커리어랩_첫번쨰프로젝트/데이터정제_sql_cleaning_최종본/03_clean_estat_J.sql)                       | `raw_estat_J` → `cleaned_estat_J`                    |  846 → **423행**  | 일본 정원 수 제외, 개호노인복지시설 수만 선별 (`WHERE`)             |
| **2단계** | [04_clean_kosis_aging.sql](file:///d:/메가커리어랩_첫번쨰프로젝트/데이터정제_sql_cleaning_최종본/04_clean_kosis_aging.sql)               | `raw_kosis_aging` → `cleaned_kosis_aging`            | 7,380 → **170행** | 한국 17개 시·도만 선별, 3개 인구 항목 가로 피벗                   |
| **2단계** | [05_clean_kosis_beds.sql](file:///d:/메가커리어랩_첫번쨰프로젝트/데이터정제_sql_cleaning_최종본/05_clean_kosis_beds.sql)                 | `raw_kosis_beds` → `cleaned_kosis_beds`              | 7,342 → **170행** | 한국 17개 시·도 및 `총병상수(A)` 선별, `'-'` → `NULL` 변환     |
| **2단계** | [06_clean_kosis_care.sql](file:///d:/메가커리어랩_첫번쨰프로젝트/데이터정제_sql_cleaning_최종본/06_clean_kosis_care.sql)                 | `raw_kosis_care` → `cleaned_kosis_care`              | 3,312 → **170행** | 전국 `합계` 제외, 시설유형 합계(`category2 = '계'`)만 선별       |
| **2단계** | [07_clean_kosis_regpop.sql](file:///d:/메가커리어랩_첫번쨰프로젝트/데이터정제_sql_cleaning_최종본/07_clean_kosis_regpop.sql)             | `raw_kosis_regpop` → `cleaned_kosis_regpop`          | 8,532 → **170행** | 주민등록 총인구 정제 이력 보관 _(중복으로 최종 Fact 미사용)_           |
| **3단계** | [08_merge_korea.sql](file:///d:/메가커리어랩_첫번쨰프로젝트/데이터정제_sql_cleaning_최종본/08_merge_korea.sql)                           | 한국 정제 3종 → `merged_korea`                            |     **170행**     | 한국 인구 기준(`LEFT JOIN`)으로 병상수·요양기관수 가로 병합          |
| **3단계** | [09_merge_japan.sql](file:///d:/메가커리어랩_첫번쨰프로젝트/데이터정제_sql_cleaning_최종본/09_merge_japan.sql)                           | 일본 정제 3종 → `merged_japan`                            |     **470행**     | 일본 인구 기준 가로 병합 _(2024년 47행 인프라 NULL 확인)_         |
| **3단계** | [10_combine_and_filter_years.sql](file:///d:/메가커리어랩_첫번쨰프로젝트/데이터정제_sql_cleaning_최종본/10_combine_and_filter_years.sql) | 한·일 병합표 → `combined_all`                             |  640 → **576행**  | `UNION ALL` 세로 통합 + 2015~2023년 통일 _(결측 0건 달성)_   |
| **3단계** | [11_add_derived_columns.sql](file:///d:/메가커리어랩_첫번쨰프로젝트/데이터정제_sql_cleaning_최종본/11_add_derived_columns.sql)           | `combined_all` → `combined_derived`                  |     **576행**     | 고령화율, 인구 1만 명당 병상수·요양기관수 3개 지표 산출                |
| **3단계** | [12_add_pop_change_rate.sql](file:///d:/메가커리어랩_첫번쨰프로젝트/데이터정제_sql_cleaning_최종본/12_add_pop_change_rate.sql)           | `combined_derived` → `combined_final`                |     **576행**     | 자기 조인(`SELF JOIN`, `year - 1`)으로 전년 대비 인구증감률 계산  |
| **4단계** | [13_build_dim_country.sql](file:///d:/메가커리어랩_첫번쨰프로젝트/데이터정제_sql_cleaning_최종본/13_build_dim_country.sql)               | 수동 메타 정의 → `Dim_Country`                             |      **2행**      | 국가 차원표 생성 (`KR`, `JP` 출처·지역수 관리)                 |
| **4단계** | [14_build_dim_region.sql](file:///d:/메가커리어랩_첫번쨰프로젝트/데이터정제_sql_cleaning_최종본/14_build_dim_region.sql)                 | `combined_final` → `Dim_Region`                      |     **64행**      | 64개 광역지역 마스터 생성 (`region_id` 1~64 자동 채번)         |
| **4단계** | [15_build_dim_date.sql](file:///d:/메가커리어랩_첫번쨰프로젝트/데이터정제_sql_cleaning_최종본/15_build_dim_date.sql)                     | `combined_final` → `Dim_Date`                        |      **9행**      | 2015~2023년 연도 기준표 생성 (`date_id` 1~9 자동 채번)       |
| **4단계** | [16_build_fact_regionstats.sql](file:///d:/메가커리어랩_첫번쨰프로젝트/데이터정제_sql_cleaning_최종본/16_build_fact_regionstats.sql)     | `combined_final` + Dim → `Fact_RegionStats`          |     **576행**     | 원천 4지표 + 파생 4지표 집약, `(region_id, date_id)` 복합 PK |
| **4단계** | [17_build_views.sql](file:///d:/메가커리어랩_첫번쨰프로젝트/데이터정제_sql_cleaning_최종본/17_build_views.sql)                           | `Fact_RegionStats` → `Fact_Population`, `Fact_Infra` |    각 **576행**    | 주제별 분석·BI 연동을 위한 가상 테이블(VIEW) 2종 생성              |
## 2.3 단계별 상세 정제 로직 및 SQL문

1. 원천 데이터 안전 적재 및 일본 지명 구축
- 원천 CSV 파일을 데이터베이스에 처음 불러올 때 실무에서 가장 자주 발생하는 오류는 **숫자 열에 섞여 있는 결측 문자(`'-'`)나 서식 기호로 인한 적재 실패** 
- 실제로 한국 원천 데이터를 점검한 결과 `raw_kosis_beds`에 **2건**, `raw_kosis_care`에 **156건**의 `'-'` 문자가 포함
- **안전 적재 원칙:**  모든 `value` 컬럼을 `TEXT`(문자형)로 정의해 원본 29,198행을 단 1건의 오류도 없이 100% 적재한 뒤, 2단계 정제 SQL에서 명시적으로 `NULL` 치환 및 실수(`REAL`) 형 변환을 수행
- **한자 지명 표준화 사전(`map_jp_prefecture`):** 일본 47개 도도부현 한자 표기(`prefecture_local`을 `PRIMARY KEY`로 지정해 중복 방지)와 한글 표기(`region_name_kr`)를 매핑표로 등록해 모든 일본 정제 테이블이 일관된 한글 지역명을 사용하도록 통제했습니다.

```sql
-- 00_create_raw_tables.sql — 원천 안전 적재 테이블(일부) 및 일본 47도도부현 한글 매핑표
CREATE TABLE raw_kosis_care (
    region    TEXT,     -- 17개 시·도 명칭 + 전국 '합계'
    category2 TEXT,     -- 시설유형 세부 분류 ('계', '노인요양시설', '방문요양' 등)
    year      INTEGER,  -- 조사 연도 (2015 ~ 2024)
    item      TEXT,     -- 항목명 ('기관수' 등)
    value     TEXT      -- 결측 문자('-') 156건 안전 수용을 위해 최초 적재 시 TEXT 타입 사용
);

CREATE TABLE map_jp_prefecture (
    prefecture_local TEXT PRIMARY KEY,  -- [PK] 일본어 한자 지명 (중복 불가, 조인 기준 키)
    region_name_kr   TEXT               -- 보고서·Power BI 표시용 한국어 지명
);
-- 예: ('東京都', '도쿄도'), ('北海道', '홋카이도'), ('大阪府', '오사카부') 등 총 47행 적재
```

## 2.4 원천별 5대 데이터 오염 유형 진단 및 1:1 데이터 정제

| 오염·불일치 유형                     | 발생 원천 테이블                               | 방치 시 예상 문제                        | SQL 해결 방식                                                   |
| :---------------------------- | :-------------------------------------- | :-------------------------------- | :---------------------------------------------------------- |
| **① 세로형 다중 항목 구조**            | `raw_estat_A`, `raw_kosis_aging`        | 총인구와 65세이상인구가 다른 행에 있어 비율 계산 불가   | `GROUP BY` + `MAX(CASE WHEN ...)` 가로 피벗                     |
| **② 하위 행정구역 혼재**              | `raw_kosis_aging`, `beds`, `regpop`     | 시·군·구(강남구 등)가 섞여 광역 집계 시 중복·왜곡 발생 | `WHERE region IN (17개 시·도 목록)` 필터링                          |
| **③ 세부 유형 중복 행**              | `raw_kosis_care`, `raw_estat_J`         | 시설유형별·정원수 행이 겹쳐 지역·연도당 다중 행 발생    | `category2 = '계'` / `cat01_name = '介護老人福祉施設数'` 선별           |
| **④ 병상 지표 분리 기록**             | `raw_estat_I`                           | 병원(I5211)과 일반진료소(I5212)가 2행으로 분리됨 | `GROUP BY prefecture, year` + `SUM()` 합산                    |
| **⑤ 비표준 결측 기호(`-`) 및 연도 문자열** | `raw_kosis_beds`, `care`, `raw_estat_*` | 숫자 연산 오류 및 시계열 정렬 불가 (`'2023年度'`) | `CASE WHEN value = '-' THEN NULL`, `REPLACE(..., '年度', '')` |

본 인구 피벗 및 한글 지명 매핑 (`01_clean_estat_A.sql`)

``` sql
-- [핵심 코드 ②] 01_clean_estat_A.sql — 세로->가로 피벗 + 연도 정수 변환 + 한글 지명 결합
CREATE TABLE cleaned_estat_A AS
SELECT
    m.region_name_kr,                                                                -- 한글 지명 (예: 도쿄도)
    r.prefecture AS region_name_local,                                               -- 한자 원문 (예: 東京都)
    CAST(REPLACE(r.time_name, '年度', '') AS INTEGER) AS year,                        -- '2023年度' -> 2023
    MAX(CASE WHEN r.cat01_name = 'A1101_総人口' THEN CAST(r.value AS REAL) END) AS total_pop,
    MAX(CASE WHEN r.cat01_name = 'A1303_65歳以上人口' THEN CAST(r.value AS REAL) END) AS elderly_pop
FROM raw_estat_A AS r
JOIN map_jp_prefecture AS m ON m.prefecture_local = r.prefecture
GROUP BY r.prefecture, year
ORDER BY m.region_name_kr, year;
```

#### 일본 인구 피벗 및 한글 지명 매핑 (`01_clean_estat_A.sql`)
940행(47개 지역 × 2개 항목 × 10개년)을 지역·연도당 1행인 **470행**으로 압축합니다.

```sql
-- [핵심 코드 ②] 01_clean_estat_A.sql — 세로->가로 피벗 + 연도 정수 변환 + 한글 지명 결합
CREATE TABLE cleaned_estat_A AS
SELECT
    m.region_name_kr,                                                                -- 한글 지명 (예: 도쿄도)
    r.prefecture AS region_name_local,                                               -- 한자 원문 (예: 東京都)
    CAST(REPLACE(r.time_name, '年度', '') AS INTEGER) AS year,                        -- '2023年度' -> 2023
    MAX(CASE WHEN r.cat01_name = 'A1101_総人口' THEN CAST(r.value AS REAL) END) AS total_pop,
    MAX(CASE WHEN r.cat01_name = 'A1303_65歳以上人口' THEN CAST(r.value AS REAL) END) AS elderly_pop
FROM raw_estat_A AS r
JOIN map_jp_prefecture AS m ON m.prefecture_local = r.prefecture
GROUP BY r.prefecture, year
ORDER BY m.region_name_kr, year;
```

#### 일본 병상수 2개 항목 합산 (`02_clean_estat_I.sql`)

한국의 `총병상수(A)`와 비교 기준을 맞추기 위해 분리된 2개 병상 행을 합산하여 846행 → **423행**으로 정제합니다.
(2023년 도쿄도 병원 병상 `125,457` + 일반진료소 병상 `3,329` → **`128,786`병상**)

```sql
-- 02_clean_estat_I.sql — 병원 + 일반진료소 병상수 합산
CREATE TABLE cleaned_estat_I AS
SELECT
    m.region_name_kr,
    r.prefecture AS region_name_local,
    CAST(REPLACE(r.time_name, '年度', '') AS INTEGER) AS year,
    SUM(CAST(r.value AS REAL)) AS medical_beds  -- 두 병상 구분 항목을 도도부현·연도별로 합산
FROM raw_estat_I AS r
JOIN map_jp_prefecture AS m ON m.prefecture_local = r.prefecture
GROUP BY r.prefecture, year
ORDER BY m.region_name_kr, year;
```

#### 한국 장기요양기관 중복 제거 및 결측 기호(`'-'`) 표준화 (`06_clean_kosis_care.sql`)

3,312행의 원천 데이터에서 전국 `합계` 행과 방문요양·주야간보호 등 세부 시설유형 행을 제외하고 `category2 = '계'`만 추출해 정확히 **170행(17개 시·도 × 10개년)** 으로 정제

```sql
-- 06_clean_kosis_care.sql — 세부유형 중복 차단 및 '-' 결측 표준화
CREATE TABLE cleaned_kosis_care AS
SELECT
    region AS region_name_kr,
    year,
    CASE WHEN value = '-' THEN NULL ELSE CAST(value AS REAL) END AS care_facility_count
FROM raw_kosis_care
WHERE region != '합계'     -- 전국 총합 행 제외
  AND item = '기관수'      -- 기관 수 항목만 선택
  AND category2 = '계'     -- 세부 시설유형 중복 방지: 지역 전체 합계('계')만 유지
ORDER BY region, year;
```

### 3.  국가별 병합, 공통 기간 확정(2015~2023) 및 파생지표 산출

#### (1) 국가별 가로 병합 및 일본 2024년 인프라 공백 확인 (`08`, `09`)[#](vscode-webview://0sururutelbdre9f90cukb1ekhc102fsm4fotjqmsskngnb4tbjc/index.html?id=72e15f7c-176e-46a9-b5b3-dbcf26db0814&parentId=4&origin=44d79524-4ba2-4edf-beb2-ba3eb8720e57&swVersion=4&extensionId=bowlerr.offline-markdown-preview&platform=electron&vscode-resource-base-authority=vscode-resource.vscode-cdn.net&parentOrigin=vscode-file%3A%2F%2Fvscode-app#1-2024-08-09 "Copy heading link")

- `08_merge_korea.sql`은 한국 3개 정제 테이블을 `region_name_kr + year`로 `LEFT JOIN`하여 `merged_korea`(170행)를 생성하고, `09_merge_japan.sql`은 일본 3개 정제 테이블을 결합해 `merged_japan`(470행)을 생성
- 이 단계의 검증 쿼리를 통해 **일본 2024년 47개 행의 병상수·요양시설수가 전부 `NULL`** 임을 정량적으로 확인하였습니다(일본 의료·복지 통계 공표 시차).

```sql
-- 09_merge_japan.sql — 일본 3개 정제표 가로 병합 및 2024년 NULL 행수 진단
CREATE TABLE merged_japan AS
SELECT
    'JP' AS country, a.region_name_kr, a.region_name_local, a.year,
    a.total_pop, a.elderly_pop, b.medical_beds, c.care_facility_count,
    NULL AS aging_rate_source  -- 일본 원자료에는 기산출 고령화율 없음 -> 11단계에서 직접 계산
FROM cleaned_estat_A AS a
LEFT JOIN cleaned_estat_I AS b ON b.region_name_kr = a.region_name_kr AND b.year = a.year
LEFT JOIN cleaned_estat_J AS c ON c.region_name_kr = a.region_name_kr AND c.year = a.year;

-- 진단 결과: 전체 470행 중 2024년 47행의 medical_beds IS NULL 확인
SELECT COUNT(*) AS NULL인_2024년_행수 FROM merged_japan WHERE year = 2024 AND medical_beds IS NULL;
```

#### (2) 한·일 세로 통합 및 양국 공통 9개년 확정 (`10_combine_and_filter_years.sql`)

`UNION ALL`로 두 국가를 결합하면서 `WHERE year BETWEEN 2015 AND 2023` 조건을 적용해 **총 576행(한국 153행 + 일본 423행), 원천 핵심 지표 결측 0건**의 무결점 통합 테이블을 완성


```sql
-- 10_combine_and_filter_years.sql — 한·일 통합 및 공통 9개년 확정 (결측 0건)
CREATE TABLE combined_all AS
SELECT * FROM merged_korea WHERE year BETWEEN 2015 AND 2023   -- 한국: 17개 시·도 × 9년 = 153행
UNION ALL
SELECT * FROM merged_japan WHERE year BETWEEN 2015 AND 2023;  -- 일본: 47개 도도부현 × 9년 = 423행
```