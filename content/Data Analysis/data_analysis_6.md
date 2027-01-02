---
tags:
  - 데이터분석
  - 데이터전처리
  - 파이썬
  - 판다스
title: 6. 그래프 만들기
created: 2026-09-08
status: Version 1.0
---
> [!abstract] 알아두기
> * 데이터를 그래프로 표현하면 특징을 쉽게 이해 가능 
> * 그래프 만드는 방법 익히기

---
## 1. 파이썬으로 만드는 그래프

- 데이터를 보기 쉽게 그림으포 표현한 것을 그래프
- 데이터 원자료나 통계표는 숫자와 문자로 구성, 내용을 파악하기 어려움
- 데이터를 그래프로 표현하면 추세와 경향성 파악 위해 특징을 쉽게 이해
- 그래프를 만드는 과정에서도 새로운 패턴을 발견 

#### 종류
1. 버블 차트
2. 네트워크 그래프
3. 지도 그래프
4. 3D 그래프

## 2. 산점도 - 변수 간 관계 표현

- 데이터를 x축과 y축에 점으로 표현한 그래프를 산점도
- 산점도는 나이와 소득처럼 연속값으로 된 두 변수의 관계를 표현

#### 산점도 만들기
```python
import pandas as pd
mpg = pd.read_csv('mpg.csv')
```

- `sns.scatterplot()`를 이용하면 산점도 만들 수 있음
- data에 그래프를 그리는 데 사용할 데이터 프레임 입력, x축과 y축에 사용할 변수를 ''를 이용해 문자 형태로 입력

```python
# x축은 displ, y축은 hwy를 나타낸 산점도 만들기
import seaborn as sns
sns.scatterplot(data = mpg, x = 'displ', y = 'hwy')
```

#### 축 범위 설정하기

- 축은 기본적으로 최소값에서 최대값까지 모든 범위의 데이터를 표현하도록 설정
- 데이터 전체가 아니라 일부만 표현하고 싶을 때 축 범위를 설정
- 축 범위는 `sns.set()`의 xlim, ylim을 이용해 설정

![[data_analysis_6-1798446794428.webp]]


```python
# x축 범위 3~6으로 제한
sns.scatterplot(data = mpg, x = 'displ', y = 'hwy').set(xlim = [3, 6])
```

![[data_analysis_6-1798446971898.webp]]

#### 종류별로 표식 색깔 바꾸기
- hue를 이용하면 표식의 색깔을 종류별로 다르게 표현 가능
- drv에 따라 표식의 색깔을 바르게 표현한 산점도 출력

```python
# drv별로 표식 색깔 다르게 표현
sns.scatterplot(data = mpg, x = 'displ', y = 'hwy', hue = 'drv')
```
![[data_analysis_6-1798447186815.webp]]

## 3. 막대 그래프 - 집단 간 표현하기

막대 그래프는 데이터의 크기를 막대 길이로 표현한 그래프, 성별 소득 차이처럼 집단 간 차이를 표현할 때 막대 그래프를 자주 사용

#### 평균 막대 그래프 만들기

평균값의 크기를 막대 길이로 표현한 그래프, 여러 집단의 평균 값을 비교할 때 평균 막대 그래프를 자주 사용한다.

#### 1. 집단별 평균표 만들기
평균 막내 그래프를 만들려면 집단별 평균값을 담은 데이터 프레임이 필요, pandas를 이용해 구동 방식별 고속도로 연비 평균을 담은 데이터 프레임 생성

```python
df_mpg = mpg.groupby('drv').agg(mean_hwy=('hwy', 'mean'))
```

| <br> | mean_hwy  |
| ---- | --------- |
| drv  |           |
| 4    | 19.174757 |
| f    | 28.160377 |
| r    | 21.000000 |

- 앞 코드의 출력 결과를 보면 집단을 나타낸 변수 drv가 인덱스로 바뀌어 mean_hwyㄹ보다 아래에 표시
- seaborn으로 그래프를 만드려면 값이 변수에 담겨 있어야 함
- 변수를 인덱스로 바꾸지 않고 원래대로 유지하려면 `df.groupby()`에 `as_index = False`를 입력

```python
df_mpg = mpg.groupby('drv', as_index = False) \ # drv별 분리
            .agg(mean_hwy = ('hwy', 'mean')) # hwy 평균 구하기
df_mpg
```

|     | drv | mean_hwy  |
| --- | --- | --------- |
| 0   | 4   | 19.174757 |
| 1   | f   | 28.160377 |
| 2   | r   | 21.000000 |
#### 2. 그래프 만들기
- `sns.barplot()`을 하면 막대 그래플플 만들 수 있다. 
- `data`에 데이터 프레임을 지정한 다음 x축에 범주를 나타낸 변수, y축에 평균값을 나타낸 변수 지정

```python
sns.barplot(data = df_mpg, x = 'drv', y = 'mean_hwy')
```

![[data_analysis_6-1798898830400.webp]]

#### 3. 크기순으로 정렬하기
- 막대 정렬 순서는 그래프를 만드는데 사용한 데이터 프레임의 행 순서에따라 정해짐
- 앞에서 출력한 그래프를 보면 drv 막대가 df_mpg와 마찬가지로 4, f, r 순으로 정렬
- 그래프를 만들기 전에 `df.sort_values()`를 이용해 데이터 프레임을 내림차순

```python
# 데이터 프레임 정렬하기
df_mpg = df_mpg.sort_values('mean_hwy', ascending = False)
  
# 막대 그래프 만들기
sns.barplot(data = df_mpg, x = 'drv', y = 'mean_hwy')
```

![[data_analysis_6-1798899314638.webp]]

#### 빈도 막대 그래프 만들기
- 빈도 막대 그래프는 값의 빈도를 막대 길이로 표현한 그래프
- 여러 집단의 빈도 막대 그래프를 자주 사용
- mpg 데이터를 이용해 drv별 빈도를 나타낸 막대 그래프를 만들어 본다.

#### 1. 집단별 빈도표 만들기
- 빈도 막대 그래프를 만드려면 집단별 빈도를 담은 데이터 프레임이 필요
- `df.agg()`에 빈도를 구한 함수 `count()`를 적용

```python
df_mpg = mpg.groupby('drv', as_index = False).agg(n = ('drv', 'count'))
df_mpg
```

| |drv|n|
|---|---|---|
|0|4|103|
|1|f|106|
|2|r|25|
#### 2. 그래프 만들기

- 만든 데이터 프레임을 `sns.barplot()`에 적용해 막대 그래프를 만든다.

```python
# 막대 그래프 만들기
sns.barplot(data = df_mpg, x = 'drv', y = 'n')
```

![[data_analysis_6-1798899923387.webp]]

#### `sns.countplot()`으로 빈도 막대 그래프 만들기
- `sns.barplot()` 대신에 `sns.countplot()`을 이용하면 `df.groupby()와 df.agg()`를 이용해 집단별 빈도표를 만드는 작업을 생략하고 원자료를 이용해 곧바로 빈도 막대 그래프를 만들 수 있다.

```python
# 빈도 막대 그래프를 만들기
sns.countplot(data = mpg, x = 'drv')
```

- `sns.barplot()`로 만든 그래프는 x축 순서가 4, f, r인 반면에 `sns.countplot()`로 만든 그래프는 f, 4, r이다.

- 데이터 프레임ㅇ에서 변수의 값 순서는 데이터 프레임에 입려된 행 순서를 따른다. 
- 변수의 고유값을 출력하는 `unique()`를 이용하면 값의 순서를 알 수 있다.

```python
mpg['drv'].unique()
```

```text
array(['f', '4', 'r'], dtype=object)
```

- 반면 `df_mpg`의 drv는 값의 순서가 알파벳 순으로 되어 있음
- `groupby()`를 이용해 데이터 프레임을 요약하면 값의 의순서가 알파벳순으로 바뀌기 때문

```python
df_mpg['drv'].unique()
```

```text
array(['4', 'f', 'r'], dtype=object)
```

#### 막대 정렬하기
- `sns.countplot()`으로 만든 그래프의 막대 정렬하려면 order에 원하는 순서로 값을 입력

```python
# 4, f, r 순으로 막대 정렬
sns.countplot(data = mpg, x = 'drv', order = ['4', 'f', 'r'])
```

![[data_analysis_6-1798900497314.webp]]

- `sns.countplot()`의 order에 `mpg['drv'].value_counts().index`를 입력하면 drv의 빈도가 높은 순으로 막대를 정렬
- `df.value_counts().index`는 빈도가 높은 순으로 변수의 값을 출력하는 기능을 한다. 

```python
# drv의 값을 빈도가 높은 순으로 출력
mpg['drv'].value_counts().index
```

```text
Index(['f', '4', 'r'], dtype='object', name='drv')
```

```python
# drv 빈도 높은 순으로 막대 정렬
sns.countplot(data = mpg, x = 'drv', order = mpg['drv'].value_counts().index)
```

![[data_analysis_6-1798900631008.webp]]

## 4. 선 그래프

- 데이터를 선으로 표현한 그래프를 선 그래프
- 시간에 따라 달라지는 데이터를 표현할 때 선 그래프를 자주 사용
- 환율, 주가지수 등 경제지표가 시가에 따라 변하는 양상을 선 그래프로 표현
- 일별 환율처럼, 일정 시간 간격을 두고 나열된 데이터를 시계열 데이터
- 시계열 데이터를 선으로 표현한 그래프를 시계열 그래프

#### 시계열 그래프 만들기
- `economics` 데이터를 이용해 시계열 그래프플 만든다.
- `economics`는 미국의 여러 경제 지표를 월별로 나타낸 데이터
- `economics`를 이용해 시간에 따라 실업자 지수가 어떻게 변하는지 나타낸 시계열 그래프 생성

```python
# economics 데이터 불러오기
economics = pd.read_csv('economics.csv')
economics.head()
```

|     | date       | pce   | pop      | psavert | uempmed | unemploy |
| --- | ---------- | ----- | -------- | ------- | ------- | -------- |
| 0   | 1967-07-01 | 506.7 | 198712.0 | 12.6    | 4.5     | 2944     |
| 1   | 1967-08-01 | 509.8 | 198911.0 | 12.6    | 4.7     | 2945     |
| 2   | 1967-09-01 | 515.6 | 199113.0 | 11.9    | 4.6     | 2958     |
| 3   | 1967-10-01 | 512.2 | 199311.0 | 12.9    | 4.9     | 3143     |
| 4   | 1967-11-01 | 517.4 | 199498.0 | 12.8    | 4.7     | 3066     |

- `sns.lineplot()`을 이용하면 선 그래프를 생성, x축에는 시간을 나타낸 date, y축에는 실엊바 수를 나타낸 unemploy를 지정해 선 그래프를 생성

```python
sns.lineplot(data = economics, x = 'date', y = 'unemploy')
```

![[data_analysis_6-1798901077471.webp]]


### 결측 처리하기

- 변수에 이상치가 들어 있는 것을 확인했으니, 이상치를 결측치를 바꾸면 된다.
- `np.where()`를 이용해 이상치일 경우 NaN을 부여

```python
# sex가 3이면 NaN
df['sex'] = np.where(df['sex'] == 3, np.nan, df['sex'])
df
```

|     | sex     | score |
| --- | ------- | ----- |
| 0   | 1.0     | 5     |
| 1   | 2.0     | 4     |
| 2   | 1.0     | 3     |
| 3   | **NaN** | 4     |
| 4   | 2.0     | 2     |
| 5   | 1.0     | 6     |

- `score` 변수의 이상치도 결측치로 바꾼다.
- `score`는 1~5점을 지닐 수 있는 값으로 5보다 크면 NaN을 부여

```python
# score가 5보다 크면 NaN 부여
df['score'] = np.where(df['score'] > 5, np.nan, df['score'])
df
```

|     | sex     | score   |
| --- | ------- | ------- |
| 0   | 1.0     | 5.0     |
| 1   | 2.0     | 4.0     |
| 2   | 1.0     | 3.0     |
| 3   | **NaN** | 4.0     |
| 4   | 2.0     | 2.0     |
| 5   | 1.0     | **NaN** |
- sex, score 변수 모두 이상치를 결측치로 변환했으니, 결측치 제거하고 분석
- `df.dropna()`를 이용해 결측치를 제거한 다음 성별에 score 평균을 구함

```python
df.dropna(subset = ['sex', 'score']) \ # sex, score 결측치 제거
       .groupby('sex') \ # sex별 분리
       .agg(mean_score = ('score', 'mean')) # score 평균 구하기 
```

| <br> | mean_score |
| ---- | ---------- |
| sex  |            |
| 1.0  | 4.0        |
| 2.0  | 3.0        |

#### `np.where()`는 문자와 NaN을 함께 변환할 수 없다.
- `np.where()`는 반환하는 값 중에 문자가 있으면 `np.nan`을 지정하더라도 결측치 `NaN`이 아니라 문자 nan을 반환하므로 주의
- `df.isna()`로 결측치가 있는지 확인해보면 모든 값이 False

```python
df = pd.DataFrame({'x1': [1, 1, 2, 2]})
df['x2'] = np.where(df['x1'] == 1, 'a', np.nan) # 조건에 맞으면 문자 부여
df
```

|     | x1  | x2  |
| --- | --- | --- |
| 0   | 1   | a   |
| 1   | 1   | a   |
| 2   | 2   | nan |
| 3   | 2   | nan |


```python
df.isna()
```

|     | x1    | x2    |
| --- | ----- | ----- |
| 0   | False | False |
| 1   | False | False |
| 2   | False | False |
| 3   | False | False |

다음 절차에 따르면 변수를 문자와 NaN으로 함께 구성 가능
1. `np.where()`를 이용해 결측치로 만들 값에 문자를 부여
2. `df.replace()`를 이용해 결측치로 만들 문자를 np.nan으로 바꿈, `df.replace()`는 입력한 값을 다른 값으로 바꾸는 기능을 한다.

```python
# 결측치로 만들 값에 문자 부여
df['x2'] = np.where(df['x1'] == 1, 'a', 'etc')

# 'etc'를 NaN으로 바꾸기
df['x2'] = df['x2'].replace('etc', np.nan)

df
```

|     | x1  | x2  |
| --- | --- | --- |
| 0   | 1   | a   |
| 1   | 1   | a   |
| 2   | 2   | NaN |
| 3   | 2   | NaN |

```python
df.isna()
```

|     | x1    | x2    |
| --- | ----- | ----- |
| 0   | False | False |
| 1   | False | False |
| 2   | False | True  |
| 3   | False | True  |

### 이상치 제거하기 - 극단적인 값

- 논리적으로 존재하지만, 극단적으로 크거나 작은 값을 극단치(outlier)
- 데이터에 극단치가 있으면 분석 결과가 왜곡되기 때문에 분석 전에 제거하는게 맞음
- 극단치를 제거하려면 어디까지를 정상 범위로 볼 것인지 정해야 함.
- 그에 따라서 2가지 방법이 존재

1. 논리적으로 판단해 정함
2. 통계적인 기준 이용

#### 박스 플롯으로 극단치 기준 정하기

- 박스 플롯을 이용해 중심에서 크게 벗어난 값을 극단값으로 간주하는 방법 존재
- 박스 플롯은 데이터 분포를 직사각형의 상자 모양으로 표현한 그래프

![[data_analysis_5-1798443434083.webp]]

### 1. 상자 그림 살펴보기
- mpg 데이터의 hwy 변수로 박스 플롯 생성
- `seaborn` 패키지의 `boxplot()`을 이용
```python
mpg = pd.read_csv('mpg.csv')

import seaborn as sns
sns.boxplot(data = mpg, y = 'hwy')
```

![[data_analysis_5-1798443560070.webp]]

| 박스 플롯     | 값      | 설명                      |
| --------- | ------ | ----------------------- |
| 상자 아래 세로선 | 아랫수염   | 하위 0 ~ 25%              |
| 상자 밑면     | 1사분위수  | 하위 25% 위치 값             |
| 상자 내 굵은 선 | 2사분위수  | 하위 50% 위치 값 (중앙 값)      |
| 상자 윗면     | 3사분위수  | 하위 75% 위치 값             |
| 상자 위 세로선  | 윗수염    | 하위 75 ~ 100% 내에 해당하는 값  |
| 상자 밖 가로선  | 극단치 경계 | Q1, Q3 밖 1.5 IQR 내 최대값  |
| 상자 밖 점 표식 | 극단치    | Q1, Q3 밖 1.5 IQR을 벗어난 값 |

### 2. 극단치 기준값 구하기

1. 1사분위수, 3사분위수 구하기
`df.quantile()`을 이용하면 분위수를 구할 수 있다. 
하위 25%에 해당하는 1사분위수와 75%에 해당하는 3사분위수를 구한다.

```python
pct25 = mpg['hwy'].quantile(.25)
pct25
```

```text
18.0
```

```python
pct75 = mpg['hwy'].quantile(.75)
pct75
```

2. IQR 구하기
앞에서 구한pct25와 pct75를 이용해 1사분위수와 3사분위수의 거리를 나타낸 IQR을 구한다.

```python
iqr = pct75 - pct25
iqr
```

```text
9.0
```

3. 하한, 상한 구하기
- 하한: 1사분위수보다 IQR의 1.5배만큼 더 작은 값
- 상한: 3사분위수보다 IQR의 1.5배만큼 더 큰 값

```python
pct25 - 1.5 * iqr  # 하한
```

```text
4.5
```

```python
pct75 + 1.5 * iqr  # 상한
```

```text
40.5
```

### 3. 극단치를 결측 처리하기

- 박스 플롯의 극단치 기준값을 구했으니 np.where()를 이용해 기준값을 벗어나면 결측 처리
- np.where()에 여러 조건을 입력할 때 각 조건을 괄호로 감싸야 하니 주의

```python
# 4.5 ~ 40.5 벗어나면 NaN 부여
mpg['hwy'] = np.where((mpg['hwy'] < 4.5) | (mpg['hwy'] > 40.5), np.nan, mpg['hwy'])
  
# 결측치 빈도 확인
mpg['hwy'].isna().sum()
```

```text
3
```

### 4. 결측치 제거하고 분석하기

- 극단치를 결측 처리했으니 분석하기 전에 결측치를 제거
- `drv`에 따라 `hwy`평균이 다르다.

```python
mpg.dropna(subset = 'hwy') \ # hwy 결측치 제거
   .groupby('drv') \ # drv별 분리
   .agg(mean_hwy = ('hwy', 'mean')) # hwy 평균 구하기
```

| <br> | mean_hwy  |
| ---- | --------- |
| drv  |           |
| 4    | 19.174757 |
| f    | 27.728155 |
| r    | 21.000000 |

### 정리하기

```python
## 1. 결측치 정제하기
pd.isna(df).sum()                                 # 결측치 확인
df_nomiss = df.dropna(subset = ['score'])         # 결측치 제거
df_nomiss = df.dropna(subset = ['score', 'sex'])  # 여러 변수 동시에 결측치 제거
  
  
## 2. 이상치 정제하기
  
# 이상치 확인
df['sex'].value_counts(sort = False)
  
# 이상치 결측 처리
df['sex'] = np.where(df['sex'] == 3, np.nan, df['sex'])
  
# 상자 그림으로 극단치 기준값 찾기
pct25 = mpg['hwy'].quantile(.25)  # 1사분위수
pct75 = mpg['hwy'].quantile(.75)  # 3사분위수
iqr = pct75 - pct25               # IQR
pct25 - 1.5 * iqr                 # 하한
pct75 + 1.5 * iqr                 # 상한
  
# 극단치 결측 처리
mpg['hwy'] = np.where((mpg['hwy'] < 4.5) | (mpg['hwy'] > 40.5), np.nan, mpg['hwy'])
```
