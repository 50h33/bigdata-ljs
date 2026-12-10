# 공부 기록 모음 (2026-12-09 ~ 12-10 기말 대비)

STUDY_SESSION.md에 썼던 내용을 순서대로 모아 둔 파일.


---

<!-- 2026-12-09 19:49 -->

# 1단계: wk9형 — 수익률

원문: `ds3_stockAnalysis.ipynb`

## 용어 (숫자 예시)

종가(Close, 그날 마지막 거래 가격)가 3일 동안 100 → 110 → 99였다고 해 보자.

| 용어 | 뜻 | 예시 |
|---|---|---|
| 일별 단순수익률 | 전날보다 몇 % 변했나 | 둘째 날 110/100 − 1 = 0.10, 셋째 날 99/110 − 1 = −0.10 |
| 일별 로그수익률 | 같은 변화를 로그로 표현 | 둘째 날 ln(110/100) = 0.0953 |
| 이동평균 | 최근 N일 종가의 평균 | 3일 이동평균의 셋째 날 = (100+110+99)/3 = 103 |
| 기간 수익률 | 첫날 대비 마지막 날 변화, **값 하나** | 99/100 − 1 = −0.01 |

기간 수익률은 일별 수익률을 누적해도 똑같이 나온다.

- 단순수익률은 **곱해서** 누적: (1+0.10) × (1−0.10) − 1 = −0.01
- 로그수익률은 **더해서** 누적: ln(110/100) + ln(99/110) = ln(99/100)

## 원문 위치

| 할 일 | 코드 검색 | 한국어 검색 |
|---|---|---|
| 주가 수집 | `fdr.DataReader('005930', '20230101', '20231231')` | `한국주가를 읽어오자` |
| 단순·로그수익률 | `_df10.Close.pct_change()` | `일별수익률, 로그수익률을 계산해보자` |
| 이동평균 | `_df10['mean']=_df10.Close.rolling(window=3).mean()` | `이동, 누적` |
| 누적 (곱) | `(1 + _df10.returnsDaily).cumprod() - 1` | `cumprod()는 일정 기간` |
| 누적 (합) | `_df10.returnsDaily.cumsum()` | `cumsum()은 앞에서부터` |
| 첫 번째 값 꺼내기 | `closeFirst = _df.Close.iloc[0]` | `5.3 벡터 백테스팅` |

검색어는 모두 원문에 한 번씩만 나온다.

## 문제 1 (wk9형)

시험 환경과 똑같이 Jupyter를 켜고, 원문만 보면서 푼다.

현대차(종목코드 `005380`)의 2026-11-01 ~ 2026-11-30 일간 주가를 FinanceDataReader로 받아 `hmc`에 저장한다.

1. `hmc`에 컬럼 세 개를 추가한다.
   - `MA5`: 종가의 5일 이동평균
   - `ret`: 일별 단순수익률
   - `logret`: 일별 로그수익률
2. 컬럼이 추가된 `hmc`를 출력한다.
3. 첫 거래일 종가와 마지막 거래일 종가만 써서 기간 단순수익률 `simple_total`, 기간 로그수익률 `log_total`을 구한다 (각각 값 하나).
4. `ret`, `logret` 컬럼을 누적해서 같은 값을 `simple_col`, `log_col`에 구한다 (각각 값 하나). 네 값을 `print`로 출력한다.

**답하는 방법:** 작성한 코드와 4번에서 출력된 네 숫자를 터미널에 붙여 넣는다.


---

<!-- 2026-12-09 20:19 (형식 변경: 용어와 코드를 함께) -->

# 1단계: wk9형 — 수익률

원문: `ds3_stockAnalysis.ipynb`

예시 데이터: 종가(Close, 그날 마지막 거래 가격)가 3일 동안 **100 → 110 → 99**였다고 하자.
아래 코드는 모두 원문에 있는 그대로다(원문의 데이터프레임 이름은 `_df10`). 코드 줄을 그대로 Ctrl+F 하면 그 위치가 나온다.

## 1. 주가 수집

종목코드와 시작일·끝일을 주면 날짜별 시가·고가·저가·종가·거래량 표를 받는다. 끝일도 포함된다.

```python
sse2023=fdr.DataReader('005930', '20230101', '20231231')
```

한국어 검색: `한국주가를 읽어오자`

## 2. 이동평균

최근 N일 종가의 평균. 3일 이동평균의 셋째 날 = (100+110+99)/3 = 103. 앞의 N−1일은 값이 모자라서 NaN.

```python
_df10['mean']=_df10.Close.rolling(window=3).mean()
```

한국어 검색: `이동, 누적`

## 3. 일별 단순수익률 · 일별 로그수익률

- 단순수익률: 전날보다 몇 % 변했나. 둘째 날 110/100 − 1 = **0.10**, 셋째 날 99/110 − 1 = **−0.10**
- 로그수익률: 같은 변화를 로그로 쓴 것. 둘째 날 ln(110/100) = **0.0953**
- 둘 다 첫날은 전날이 없어서 NaN.

```python
_df10['returnsDaily']=_df10.Close.pct_change()
_df10['returnsLogDaily'] = np.log(_df10['Close'] / _df10['Close'].shift(1))
```

한국어 검색: `일별수익률, 로그수익률을 계산해보자`

## 4. 기간 수익률 (값 하나) — 첫 종가와 마지막 종가로

기간 전체에서 얼마나 변했나. 단순 99/100 − 1 = **−0.01**, 로그 ln(99/100) = **−0.01005**.
첫 번째 값은 `iloc[0]`, 마지막 값은 `iloc[-1]`로 꺼낸다.

```python
closeFirst = _df.Close.iloc[0]
```

한국어 검색: `5.3 벡터 백테스팅`

## 5. 기간 수익률 (값 하나) — 일별 수익률을 누적해서

일별 수익률을 끝까지 누적하면 4번과 같은 값이 나온다. 누적 결과는 날짜마다 값이 있는 **컬럼**이므로, 기간 수익률은 그 **마지막 값**이다.

- 단순수익률은 **곱해서** 누적: (1+0.10) × (1−0.10) − 1 = **−0.01**

```python
_df10['cumprod'] = (1 + _df10.returnsDaily).cumprod() - 1
```

한국어 검색: `cumprod()는 일정 기간`

- 로그수익률은 **더해서** 누적: ln(110/100) + ln(99/110) = ln(99/100) = **−0.01005**

```python
_df10['cumsum'] = _df10.returnsDaily.cumsum()
```

한국어 검색: `cumsum()은 앞에서부터` (원문은 단순수익률에 `cumsum`을 썼다. 로그수익률 컬럼에 쓰면 위 계산이 된다.)

검색어는 모두 원문에 한 번씩만 나온다.

---

## 문제 1 (wk9형)

시험 환경과 똑같이 Jupyter를 켜고, 원문만 보면서 푼다.

현대차(종목코드 `005380`)의 2026-11-01 ~ 2026-11-30 일간 주가를 FinanceDataReader로 받아 `hmc`에 저장한다.

1. `hmc`에 컬럼 세 개를 추가한다.
   - `MA5`: 종가의 5일 이동평균
   - `ret`: 일별 단순수익률
   - `logret`: 일별 로그수익률
2. 컬럼이 추가된 `hmc`를 출력한다.
3. 첫 거래일 종가와 마지막 거래일 종가만 써서 기간 단순수익률 `simple_total`, 기간 로그수익률 `log_total`을 구한다 (각각 값 하나).
4. `ret`, `logret` 컬럼을 누적해서 같은 값을 `simple_col`, `log_col`에 구한다 (각각 값 하나). 네 값을 `print`로 출력한다.

**답하는 방법:** 작성한 코드와 4번에서 출력된 네 숫자를 터미널에 붙여 넣는다.


---

<!-- 2026-12-09 20:36 (4번 기간 수익률 설명 보강) -->

## 4. 기간 수익률 (값 하나) — 첫 종가와 마지막 종가로

"11월 한 달 동안 이 주식은 몇 % 올랐나(내렸나)?"에 대한 답이다. 중간 날짜는 보지 않고 **첫날 종가와 마지막 날 종가 두 숫자만** 쓴다. 결과는 컬럼이 아니라 **숫자 하나**다.

**1단계: 두 숫자 꺼내기.** `Close` 컬럼에서 첫 번째 값은 `iloc[0]`, 마지막 값은 `iloc[-1]`이다. 예시 데이터라면 `closeFirst`는 100, `closeLast`는 99가 된다.

```python
closeFirst = _df.Close.iloc[0]
closeLast = _df.Close.iloc[-1]
```

한국어 검색: `초기 종가` (`5.3 벡터 백테스팅` 절 안)

**2단계: 두 숫자로 계산하기.** 3번의 일별 수익률 식과 모양이 같다. "전날 종가" 자리에 첫 종가, "오늘 종가" 자리에 마지막 종가를 넣으면 된다.

| | 일별 (3번) | 기간 (4번) | 예시 |
|---|---|---|---|
| 단순수익률 | 오늘 / 전날 − 1 | 마지막 / 처음 − 1 | 99 / 100 − 1 = **−0.01** (1% 하락) |
| 로그수익률 | ln(오늘 / 전날) | ln(마지막 / 처음) | ln(99 / 100) = **−0.01005** |

```python
closeLast / closeFirst - 1       # 기간 단순수익률
np.log(closeLast / closeFirst)   # 기간 로그수익률
```

이 두 줄은 원문에 코드로는 없다. 원문에는 같은 식이 출력 문구 안에 글자로만 적혀 있다: `({closeLast}-{closeFirst})/{closeFirst}`, 즉 (마지막 − 처음) / 처음이고, 이는 마지막 / 처음 − 1과 같은 값이다. 한국어 검색: `Buy&Hold 최종 누적단순수익률`. 로그 쪽은 3번의 `np.log(...)` 줄을 보고 바꿔 쓰면 된다.

## 5. 기간 수익률 (값 하나) — 일별 수익률을 누적해서

일별 수익률을 끝까지 누적하면 4번과 같은 값이 나온다. 누적 결과는 날짜마다 값이 있는 **컬럼**이므로, 기간 수익률은 그 **마지막 값**이다. 그래서 누적한 뒤 4번처럼 `.iloc[-1]`을 붙여 숫자 하나를 꺼낸다.

- 단순수익률은 **곱해서** 누적: (1+0.10) × (1−0.10) − 1 = **−0.01**

```python
_df10['cumprod'] = (1 + _df10.returnsDaily).cumprod() - 1
```

한국어 검색: `cumprod()는 일정 기간`

- 로그수익률은 **더해서** 누적: ln(110/100) + ln(99/110) = ln(99/100) = **−0.01005**

```python
_df10['cumsum'] = _df10.returnsDaily.cumsum()
```

한국어 검색: `cumsum()은 앞에서부터` (원문은 단순수익률에 `cumsum`을 썼다. 로그수익률 컬럼에 쓰면 위 계산이 된다.)

검색어는 모두 원문에 한 번씩만 나온다.


---

<!-- 2026-12-09 20:39 -->

# 1단계: wk9형 — 문제 1 채점

## 결과

| 부분 | 제출한 코드 | 판정 |
|---|---|---|
| 수집 | `fdr.DataReader('005380', '20261101', '20261201')` | ✗ 끝 날짜 (①) |
| `ret`, `logret`, `MA5` 컬럼 | `pct_change()`, `np.log(Close / Close.shift(1))`, `rolling(window=5).mean()` | ○ |
| `hmc` 출력 | `hmc` | ○ |
| `simple_total` | `closeFirst = hmc.Close.iloc[-1]`, `closeLast = hmc.Close.iloc[0]`, `(closeFirst / closeLast) - 1` | △ 값은 맞지만 이름이 반대 (②) |
| `log_total` | `np.log(hmc.Close.iloc[-1] - hmc.Close.iloc[0])` | ✗ 빼기를 씀, 결과 NaN (③) |
| `simple_col`, `log_col` | `(1 + hmc['ret'].fillna(0)).cumprod() - 1`, `hmc['logret'].cumsum()` | ✗ 값 하나가 아니라 컬럼 전체 (④) |
| 네 값 `print` | 없음 | ✗ (⑤) |

컬럼 세 개는 전부 맞았다. 틀린 곳은 모두 "기간 수익률을 숫자 하나로 구하기" 쪽이다.

## 정답 코드 (문제 전체)

```python
import FinanceDataReader as fdr
import numpy as np

hmc = fdr.DataReader('005380', '20261101', '20261130')

hmc['MA5'] = hmc.Close.rolling(window=5).mean()
hmc['ret'] = hmc.Close.pct_change()
hmc['logret'] = np.log(hmc['Close'] / hmc['Close'].shift(1))
hmc
```

```python
closeFirst = hmc.Close.iloc[0]
closeLast = hmc.Close.iloc[-1]

simple_total = closeLast / closeFirst - 1
log_total = np.log(closeLast / closeFirst)

simple_col = ((1 + hmc['ret']).cumprod() - 1).iloc[-1]
log_col = hmc['logret'].cumsum().iloc[-1]

print(simple_total, simple_col, log_total, log_col)
```

출력: `-0.019197 -0.019197 -0.019384 -0.019384` (단순끼리 같고, 로그끼리 같다)

## 틀린 부분 설명

### ① 끝 날짜: FinanceDataReader는 끝 날짜를 포함한다

"11-01 ~ 11-30"인데 `'20261201'`을 써서 12월 1일 행이 하나 더 들어왔다(22행, 정답은 21행).

| 라이브러리 | 끝 날짜 | 11-30까지 받으려면 |
|---|---|---|
| FinanceDataReader `fdr.DataReader` | **포함** | `'20261130'` |
| yfinance `yf.download` | 미포함 | `end='2026-12-01'` |

하루를 더하는 것은 yfinance에서만 한다.

### ② 이름이 반대: 처음은 `iloc[0]`, 마지막은 `iloc[-1]`

`closeFirst`에 마지막 값을, `closeLast`에 처음 값을 넣었다. 그러고 나서 나눗셈도 반대로 써서 값은 우연히 맞았다. 시험에서는 이름과 내용이 맞아야 실수가 안 난다.

```python
closeFirst = hmc.Close.iloc[0]    # 0 = 맨 앞
closeLast = hmc.Close.iloc[-1]    # -1 = 맨 뒤
```

### ③ 로그수익률은 빼기가 아니라 나누기

`np.log(마지막 - 처음)`이라고 썼다. 281000 − 286500 = −5500이고, 음수의 로그는 계산할 수 없어서 NaN과 경고가 나왔다.

수익률은 항상 **비율(나누기)** 이다. 일별 로그수익률을 맞게 쓴 것과 같은 모양이다.

```python
np.log(hmc['Close'] / hmc['Close'].shift(1))   # 일별: 오늘 / 전날
np.log(closeLast / closeFirst)                 # 기간: 마지막 / 처음
```

### ④ 누적한 결과는 컬럼이다. 값 하나는 `.iloc[-1]`

`cumprod()`, `cumsum()`의 결과는 날짜마다 값이 있는 컬럼(22줄)이다. 제출한 출력에서도 날짜별 값이 줄줄이 나왔다. 기간 수익률은 그 **마지막 줄** 하나다.

```python
simple_col = ((1 + hmc['ret']).cumprod() - 1).iloc[-1]
log_col = hmc['logret'].cumsum().iloc[-1]
```

`cumprod() - 1` 전체를 괄호로 감싼 뒤 `.iloc[-1]`을 붙인다. 괄호가 없으면 `1`에 `.iloc[-1]`이 붙어 에러가 난다. `fillna(0)`은 없어도 된다(`cumprod`와 `cumsum`은 NaN을 건너뛴다).

### ⑤ 문제에서 출력하라고 한 것은 반드시 `print`

네 값을 `print`하지 않았다. 시험 답안은 소스코드와 실행 결과가 함께 있어야 한다.

---

## 복습 문제 1-2

같은 개념을 종목과 기간만 바꿔서 다시 푼다. 원문과 위 설명을 봐도 된다.

기아(종목코드 `000270`)의 2026-10-01 ~ 2026-10-31 일간 주가를 FinanceDataReader로 받아 `kia`에 저장한다.

1. `kia`에 `ret`(일별 단순수익률), `logret`(일별 로그수익률) 컬럼을 추가한다.
2. 첫 거래일·마지막 거래일 종가만으로 `simple_total`, `log_total`을 구한다 (각각 값 하나).
3. `ret`, `logret` 컬럼을 누적해서 `simple_col`, `log_col`을 구한다 (각각 값 하나).
4. 네 값을 `print`로 출력한다.

**답하는 방법:** `practice.ipynb`에 풀고 저장한 뒤 터미널에 "확인해줘"라고 하면 된다.


---

<!-- 2026-12-09 20:54 -->

**복습 문제 1-2에 제출한 답** (실행은 안 된 상태)

```python
kia = fdr.DataReader('000270', '20261001', '20261031')
kia['ret'] = kia.Close.pct_change()
kia['logret'] = np.log(kia['Close'] / kia['Close'].shift(1))
closeFirst = kia.Close.iloc[0]
closeLast = kia.Close.iloc[-1]
simple_total = closeLast / closeFirst - 1
log_total = np.log(closeLast / closeFirst)
simple_col = ((1 + kia['ret']).cumprod() - 1).iloc[-1]
log_col = kia['logret'].cumsum().iloc[-1]
print(simple_total, simple_col, log_total, log_col)
```

# 복습 문제 1-2 채점: 정답

`kia` 코드는 전부 맞았다(끝 날짜 `'20261031'`, `iloc[0]`/`iloc[-1]`, 나누기, `.iloc[-1]`, `print`).

한 가지만: 이 셀은 **실행되지 않은 채** 저장돼 있었다(출력이 없음). 시험 답안은 소스코드와 실행 결과가 함께 있어야 하므로, 제출 전에 모든 셀을 실행했는지 확인한다. 실행하면 `-0.163283 -0.163283 -0.178270 -0.178270`이 나온다.

---

# 2단계: wk10형 — 이동평균 crossover와 차트

원문: `ds3_stockAnalysis.ipynb`

과제 문제는 이랬다: 두 달 주가를 받아 ① 5일 이동평균 ② 20일 이동평균 ③ 둘을 비교한 값(크면 1, 같으면 0, 작으면 −1) ④ 비교 값이 1인 날의 수익률만 합산해 가는 컬럼을 추가하고, 표를 출력하고, 주가·ma5·ma20 세 선을 차트로 그린다.

아래 코드는 모두 원문 그대로다. 코드 줄을 Ctrl+F 하면 그 위치가 나온다. 검색어는 모두 원문에 한 번씩만 나온다.

## 1. 이동평균 두 개 (단기·장기)

5일 이동평균(`ma5`)은 최근 일주일의 흐름, 20일 이동평균(`ma20`)은 최근 한 달의 흐름이다. 만드는 방법은 1단계와 같고 `window` 숫자만 다르다. `ma20`은 앞의 19일이 NaN이다.

```python
_df10['mean']=_df10.Close.rolling(window=3).mean()
```

한국어 검색: `이동, 누적`

참고: 원문 뒤쪽(`5.3 벡터 백테스팅`)은 `import pandas_ta as ta`의 `ta.sma(...)`로 이동평균을 만드는데, 시험 환경에는 `pandas_ta`가 없어서 그 줄은 에러가 난다. 이동평균은 위의 `rolling(...).mean()`으로 만든다.

## 2. 포지션: 두 이동평균을 비교한 값

포지션(position)은 "지금 이 주식을 들고 있을지"를 나타내는 숫자다. 단기 평균이 장기 평균보다 위에 있으면 최근 가격이 오르는 중이라고 보고 1(매수), 아래에 있으면 −1(매도), 같으면 0으로 둔다.

| 날 | ma5 | ma20 | position |
|---|---|---|---|
| A | 105 | 100 | 1 |
| B | 100 | 100 | 0 |
| C | 95 | 100 | −1 |

`np.where(조건, 참일 때 값, 거짓일 때 값)`을 두 번 겹쳐 쓴다. 바깥에서 "크다"를 먼저 묻고, 아니면 안쪽에서 "작다"를 묻고, 그것도 아니면 0이다.

```python
_df['position'] = np.where(_df['SMA1'] > _df['SMA2'], 1,
                          np.where(_df['SMA1'] < _df['SMA2'], -1, 0))
```

한국어 검색: `포지션 계산`

`ma20`이 NaN인 앞의 19일은 "크다"도 "작다"도 거짓이라 0이 된다.

## 3. 조건부 누적합: position이 1인 날의 수익률만 더해 가기

"주식을 들고 있던 날(position이 1)에 번 수익률만 모으면 얼마인가"를 날짜별로 쌓아 가는 컬럼이다. 세 단계를 한 줄로 잇는다.

| 날 | ret | position | `.where(position 조건)` | `.fillna(0)` | `.cumsum()` |
|---|---|---|---|---|---|
| 1 | 0.01 | 1 | 0.01 | 0.01 | 0.01 |
| 2 | −0.02 | −1 | NaN | 0 | 0.01 |
| 3 | 0.03 | 1 | 0.03 | 0.03 | 0.04 |

- `.where(조건)`: 조건이 참인 날의 값만 남기고 나머지는 NaN으로 바꾼다.
- `.fillna(0)`: NaN을 0으로 바꾼다. 0을 더하면 누적값이 그대로 유지된다.
- `.cumsum()`: 위에서부터 차례로 더해 간다.

```python
_df['earnDiffOnlyP1'] = _df['earnDiffDaily'].where(_df['position']>0).fillna(0).cumsum() # 전략의 누적 수익
```

한국어 검색: `(2-4) 수익률 계산`

원문과 과제의 차이 두 가지를 바꿔 써야 한다.

- 원문의 `earnDiffDaily`는 `Close.diff()`, 즉 **원 단위 차액**이다. 과제는 **수익률**을 합산하라고 했으므로 `pct_change()`로 만든 수익률 컬럼에 같은 방법을 쓴다.
- 원문 조건은 `> 0`이다. 과제는 "비교 값이 1일 경우"이므로 `== 1`로 쓴다(같다는 `=`가 아니라 `==`).

## 4. 차트: 선 세 개와 범례

선마다 `plt.plot(컬럼, label='이름')`을 한 줄씩 쓰고, `plt.legend()`를 불러야 범례(어느 선이 무엇인지 표시)가 나온다. `figsize`는 그림 크기(가로, 세로)다.

```python
plt.figure(figsize=(12, 6))
plt.plot(df['Price'], label='Price')
plt.plot(df['Short_SMA'], label='Short SMA', alpha=0.8)
plt.plot(df['Long_SMA'], label='Long SMA', alpha=0.8)
plt.title("Simulated Price with SMA Strategy")
plt.legend()
plt.show()
```

한국어 검색: `11. 시각화` (그 셀 위쪽에 `import matplotlib.pyplot as plt`가 있다)

---

## 문제 2 (wk10형)

원문만 보면서 `practice.ipynb`에 푼다.

셀트리온(종목코드 `068270`)의 2026-09-01 ~ 2026-10-31 일간 주가를 FinanceDataReader로 받아 `cel`에 저장한다.

1. `cel`에 컬럼을 추가한다.
   - `ma5`: 종가의 5일 이동평균
   - `ma20`: 종가의 20일 이동평균
   - `position`: `ma5`가 `ma20`보다 크면 1, 같으면 0, 작으면 −1
   - `ret`: 일별 단순수익률
   - `retCum`: `position`이 1인 날의 `ret`만 누적해서 더한 값. 1이 아닌 날은 이전 누적값을 유지하고 NaN이 없어야 한다.
2. 컬럼이 추가된 `cel`을 출력한다.
3. 종가, `ma5`, `ma20` 세 선을 한 차트에 그린다. 그림 크기 (12, 6), 범례 표시, 제목 `"Celltrion Sep-Oct 2026"`.

**답하는 방법:** 모든 셀을 실행하고 저장한 뒤 터미널에 "확인해줘"라고 하면 된다.


---

<!-- 2026-12-09 21:04 -->

# 2단계: wk10형 — 문제 2 채점

## 결과

| 부분 | 제출한 코드 | 판정 |
|---|---|---|
| 수집 | `fdr.DataReader('068270', '20260901', '20261031')` | ○ |
| `ma5`, `ma20` | `cel.Close.rolling(window=5).mean()`, `window=20` | ○ |
| `position` | `np.where(cel['ma5'] > cel['ma20'], 1, np.where(cel['ma5'] < cel['ma20'], -1, 0))` | ○ |
| `ret` | `cel.Close.pct_change()` | ○ |
| `retCum` | `cel['ret'].where(cel['position']==1).fillna(0).cumsum()` | ○ |
| `cel` 출력 | 셀 중간에 `cel` 한 줄 | ✗ 표가 출력되지 않음 |
| 차트 | `figsize=(12, 6)`, 세 선, 제목, `plt.legend()` | ○ |

계산과 차트는 전부 맞았다. 예전에 틀렸던 `pct_change`, `==`, 조건부 누적합도 모두 맞게 썼다. 틀린 곳은 출력 한 군데다.

## 틀린 부분: 셀 중간의 `cel`은 출력되지 않는다

Jupyter는 **셀의 맨 마지막 줄**에 있는 값만 자동으로 보여 준다. 제출한 셀에서는 `cel` 뒤에 차트 코드가 이어져서, 표는 나오지 않고 차트만 나왔다. 과제 문제의 "데이터프레임을 출력한다"가 빠진 답안이 된다.

고치는 방법은 **셀을 나누는 것**이다. 원문도 표를 보여 줄 때는 항상 셀 마지막 줄에 이름만 적는다.

## 정답 코드 (문제 전체)

셀 1: 수집과 컬럼 추가, 마지막 줄에 `cel`

```python
import FinanceDataReader as fdr
import numpy as np

cel = fdr.DataReader('068270', '20260901', '20261031')
cel['ma5'] = cel.Close.rolling(window=5).mean()
cel['ma20'] = cel.Close.rolling(window=20).mean()
cel['position'] = np.where(cel['ma5'] > cel['ma20'], 1,
                           np.where(cel['ma5'] < cel['ma20'], -1, 0))
cel['ret'] = cel.Close.pct_change()
cel['retCum'] = cel['ret'].where(cel['position'] == 1).fillna(0).cumsum()
cel
```

셀 2: 차트

```python
import matplotlib.pyplot as plt

plt.figure(figsize=(12, 6))
plt.plot(cel['Close'], label='Close')
plt.plot(cel['ma5'], label='ma5')
plt.plot(cel['ma20'], label='ma20')
plt.title("Celltrion Sep-Oct 2026")
plt.legend()
plt.show()
```

확인용 값: 40행, `retCum`의 마지막 값은 0.043851.

---

# 이웃 기능: 캔들차트와 csv 저장

중간고사에서 과제 바로 옆에 있는 수업 자료 기능이 나왔으므로, wk10 옆의 두 가지를 짚는다. 원문은 같은 `ds3_stockAnalysis.ipynb`다.

## 1. 캔들차트 (mplfinance)

캔들(봉) 하나가 하루다. 몸통은 시가(Open)와 종가(Close) 사이, 위아래 꼬리는 그날 최고가(High)와 최저가(Low)다. 예: 시가 100, 고가 108, 저가 97, 종가 105인 날은 몸통이 100~105, 꼬리가 97~108이고, 종가가 시가보다 높으니 "오른 날" 색으로 칠해진다.

`mpf.plot(데이터프레임, 옵션들)` 한 번으로 그린다. 옵션은 모두 `이름=값` 꼴이다.

| 옵션 | 뜻 |
|---|---|
| `type='candle'` | 캔들 모양 (`'ohlc'`는 막대 모양, `'line'`은 종가 선) |
| `volume=True` | 아래에 거래량 막대를 함께 그림 |
| `mav=(5,20)` | 5일·20일 이동평균선을 얹음 |
| `title="..."` | 제목 (한글은 깨지므로 영어로) |

```python
import mplfinance as mpf

mpf.plot(sse1,
         type='ohlc',
         style = 'charles',
         volume = True,
         mav=(5,20),
         title="Samsung Electronics", #한글출력은 한글폰트 필요
         ylabel='Price (KRW)'
)
```

코드 검색: `mav=(5,20),` / 한국어 검색: `ohlc 시계열 그래프` (옵션 설명이 있는 곳)

- 일부 날짜만 그릴 때는 데이터프레임을 잘라서 넣는다. 처음 10일은 `sse1[:10]`, 최근 10일은 `sse1[-10:]`.
- 데이터프레임에는 `Open`, `High`, `Low`, `Close`, `Volume` 컬럼이 있어야 한다. FinanceDataReader로 받은 표는 그대로 넣으면 된다.

## 2. csv 파일로 저장하고 다시 읽기

표를 파일로 저장한다. 날짜 인덱스도 첫 번째 열로 함께 저장된다.

```python
sse2023.to_csv('data/sse2023.csv')
```

코드 검색: `sse2023.to_csv('data/sse2023.csv')` / 한국어 검색: `csv 파일로 저장할 수 있다`

`'data/...'`는 `data` 폴더 안에 저장한다는 뜻이다. 폴더 없이 `'이름.csv'`만 쓰면 노트북과 같은 폴더에 저장된다.

다시 읽는 코드는 이 노트북에는 없고 `ds3_stockQuantBacktest.ipynb`에 주석으로 있다. `index_col=0`은 첫 번째 열(날짜)을 인덱스로 쓴다는 뜻이고, `parse_dates=True`는 그 날짜를 글자가 아닌 날짜로 읽는다는 뜻이다.

```python
#ohlcv = pd.read_csv(os.path.join('data','my.csv'), index_col=0, parse_dates=True)
```

코드 검색(`ds3_stockQuantBacktest.ipynb`): `index_col=0, parse_dates=True` (두 번 나오며 둘 다 같은 꼴이다. `import pandas as pd`가 필요하다)

---

## 문제 2-2 (출력 복습 + 이웃 기능)

`practice.ipynb`에서 문제 2의 `cel`을 그대로 이어서 쓴다.

1. 문제 2의 셀을 고쳐서 `cel` 표와 차트가 **둘 다** 출력되게 한다.
2. `cel`의 최근 20거래일을 캔들 모양으로 그린다. 거래량을 함께 그리고, 5일·10일 이동평균선을 얹고, 제목은 `"Celltrion"`으로 한다.
3. `cel`을 `cel.csv`로 저장한 뒤, 그 파일을 다시 읽어 `cel2`에 저장한다. 날짜가 인덱스가 되어야 한다. `cel2`의 앞 5행을 출력한다.

**답하는 방법:** 모든 셀을 실행하고 저장한 뒤 터미널에 "확인해줘"라고 하면 된다.


---

<!-- 2026-12-09 21:44 -->

# 문제 2-2 채점

| 부분 | 제출한 코드 | 판정 |
|---|---|---|
| 표와 차트 둘 다 출력 | 셀을 둘로 나눔 | ○ |
| 캔들차트 | `mpf.plot(cel[:20], type='candle', volume=True, mav=(5,10), title="Celltrion", ...)` | ✗ `cel[:20]`은 **처음** 20일 |
| csv 저장·읽기 | `cel.to_csv('data/cel.csv')`, `pd.read_csv(..., index_col=0, parse_dates=True)`, `print(cel2[:5])` | ○ |

정답: 캔들차트의 첫 인자만 `cel[-20:]`로 바꾸면 된다.

```python
mpf.plot(cel[-20:], type='candle', volume=True, mav=(5,10), title="Celltrion")
```

## 틀린 부분: "최근 N일"은 `[-N:]`

대괄호 안의 `:`를 기준으로 왼쪽이 시작, 오른쪽이 끝이다. 음수는 뒤에서부터 센다.

| 쓰는 법 | 뜻 | 행이 40개일 때 |
|---|---|---|
| `cel[:20]` | 처음부터 20개 | 9월 1일부터 20일치 |
| `cel[-20:]` | 뒤에서 20번째부터 끝까지 | **최근** 20일치 |

## 복습 2-3 (코드 두 줄)

1. `cel`의 최근 5거래일을 `last5`에 저장하라.
2. `cel`의 처음 3거래일의 `Close`만 `first3`에 저장하라.

아래 문제 3과 함께 `practice.ipynb`에 풀면 된다.

---

# 3단계: wk11형 — 백테스트

원문: `ds3_stockQuantBacktest.ipynb` (전략·실행), `ds3_stockAnalysis.ipynb` (표 만들기)

과제 문제는 이랬다: 삼성전자 일봉으로 두 전략을 백테스트하고 비교한다. 전략 A는 시작일에 사서 끝까지 보유(Buy & Hold), 전략 B는 이동평균 (12, 26) crossover로 상향 돌파 시 매수, 하향 이탈 시 매도(Cash). 두 전략의 누적 수익률, MDD, 샤프 지수를 표로 출력한다.

## 1. 백테스트란

과거 주가에 매매 규칙을 적용해서 "그때 이 규칙대로 했다면 얼마를 벌었을까"를 계산하는 것이다. 예: 1000만 원으로 시작해 규칙대로 사고팔았더니 마지막에 1500만 원이 됐다면 수익률 50%.

`backtesting` 라이브러리는 부품 세 개로 돌아간다.

| 부품 | 역할 |
|---|---|
| 주가 데이터프레임 | `Open`, `High`, `Low`, `Close`, `Volume` 컬럼이 있는 표. FinanceDataReader로 받은 표를 그대로 쓴다 |
| 전략 클래스 (`Strategy`를 상속) | 언제 사고팔지 규칙을 적는다 |
| `Backtest(...)` | 데이터와 전략을 받아 실행하고 결과를 낸다 |

## 2. 전략 클래스와 crossover

전략 클래스에는 함수 두 개를 쓴다.

- `init()`: 시작할 때 한 번 실행. 이동평균 같은 지표를 준비한다. `self.I(SMA, close, 기간)`이 "종가의 N일 이동평균"이다.
- `next()`: 날짜마다 한 번씩 실행. 그날 살지 팔지 결정한다.

`crossover(a, b)`는 **a가 b를 아래에서 위로 뚫고 올라간 바로 그날만** 참이다.

| 날 | ma1 (단기) | ma2 (장기) | `crossover(self.ma1, self.ma2)` |
|---|---|---|---|
| 어제 | 98 | 100 | 거짓 |
| 오늘 | 101 | 100 | **참** (상향 돌파 → 매수 신호) |
| 내일 | 103 | 100 | 거짓 (이미 위에 있음) |

반대로 `crossover(self.ma2, self.ma1)`은 장기선이 단기선 위로 올라간 날, 즉 단기선이 아래로 내려간 날(하향 이탈)이다.

원문 코드(중간의 `print` 두 줄은 생략했다):

```python
from backtesting import Backtest, Strategy
from backtesting.lib import crossover

from backtesting.test import SMA, GOOG
import os

class SmaCross(Strategy):
    n1 = 30 #20
    n2 = 200 #50

    def init(self):
        close = self.data.Close #데이터프레임 df['Close'].values
        self.ma1 = self.I(SMA, close, self.n1) # n1기간의 이동평균을 계산
        self.ma2 = self.I(SMA, close, self.n2)

    def next(self):
        if crossover(self.ma1, self.ma2):
            self.buy() # 기본값 1, 전량

        elif crossover(self.ma2, self.ma1):
            self.sell()
```

코드 검색: `from backtesting.test import SMA, GOOG` / 한국어 검색: `첫 시도: MA 투자전략`

- `n1`, `n2` 숫자를 바꾸면 이동평균 기간이 바뀐다. 과제의 (12, 26)은 `n1 = 12`, `n2 = 26`이다.
- `self.buy()`는 가진 현금 전부로 주식을 산다(매수).

## 3. 매도(Cash): `self.position.close()`

"매도(Cash)"는 가진 주식을 전부 팔고 **현금만 들고 있는 상태**로 돌아간다는 뜻이다.

원문 `SmaCross`의 `self.sell()`은 다르게 동작한다. 주식이 없는 상태에서 `sell()`을 하면 공매도(주식을 빌려서 먼저 파는 것, 주가가 내려야 이익)가 된다. 과제처럼 "현금으로 돌아간다"면 `self.sell()` 대신 아래를 쓴다.

```python
            self.position.close() #self.close() -> Error
```

코드 검색: `self.position.close() #self.close() -> Error` / 한국어 검색: `RSI가 적정구간 이하` (그 아래 코드 안에 있다)

## 4. Buy & Hold 전략

첫날 사서 끝까지 한 번도 팔지 않는 전략이다. 다른 전략이 "그냥 들고 있기"보다 나은지 비교하는 기준으로 쓴다.

원문에 이 클래스는 통째로 없다. 원문의 두 조각을 합쳐서 만든다. `if not self.position:`은 "지금 가진 주식이 없으면"이라는 뜻이라, 첫날 한 번만 사고 그 뒤로는 아무것도 하지 않게 된다.

```python
class BuyHold(Strategy):
    def init(self):
        pass

    def next(self):
        if not self.position:
            self.buy()
```

코드 검색: `if not self.position:` (네 번 나오며 어느 것이든 같은 뜻) / 한국어 검색: `포지션이 없는지 확인`

`pass`는 "할 일 없음"이다. `init`은 비워 둘 수 없어서 적는다.

## 5. 실행: `Backtest(...)`와 `run()`

```python
bt = Backtest(sse2010_2024df, SmaCross, commission=.002, cash=1000000, exclusive_orders=True)
stats = bt.run() # stats: 백테스트 결과를 저장 (수익률, 최대 낙폭, 거래 횟수 등 다양한 성과 지표가 포함된다).
print(stats)
```

코드 검색: `bt = Backtest(sse2010_2024df, SmaCross, commission=.002, cash=1000000, exclusive_orders=True)` / 한국어 검색: `백테스트 run!`

| 인자 | 뜻 |
|---|---|
| 첫 번째 | 주가 데이터프레임 |
| 두 번째 | 전략 클래스 이름 (괄호 없이) |
| `cash=1000000` | 시작 자금. **주식 1주 가격보다 커야** 살 수 있다. 쉼표 없이 쓴다 |
| `commission=.002` | 사고팔 때마다 내는 수수료 0.2% |
| `exclusive_orders=True` | 주문을 한 번에 하나씩만 처리 |

전략이 두 개면 `Backtest(...)`와 `run()`을 전략마다 한 번씩, 결과 변수 이름을 다르게 해서 실행한다.

## 6. 성과 지표 세 개 꺼내기

`print(stats)`를 하면 지표 이름과 값이 줄줄이 나온다. 그 **이름을 글자 그대로**(띄어쓰기, 마침표, 대괄호까지) 대괄호에 넣으면 값 하나를 꺼낼 수 있다.

| 지표 | `stats`에서의 이름 | 뜻 | 숫자 예시 |
|---|---|---|---|
| 누적 수익률 | `'Return [%]'` | 시작 자금 대비 마지막 자산이 몇 % 늘었나 | 1000만 → 1500만이면 50 |
| MDD (최대 낙폭) | `'Max. Drawdown [%]'` | 가장 높았던 때에 비해 가장 크게 떨어진 폭. "최악의 순간 얼마나 잃었나" | 1000만 → 1500만(최고) → 900만이면 (900 − 1500) / 1500 = −40 |
| 샤프 지수 | `'Sharpe Ratio'` | 수익을 출렁임(변동성)으로 나눈 값. 같은 수익이면 덜 출렁일수록 높다. 높을수록 좋다 | 연 수익 20%, 변동성 10%이면 2 |

```python
stats['Return [%]']
```

한국어 검색: `출력 설명` (지표 이름과 뜻이 적혀 있다). 원문에 대괄호로 꺼내는 예는 `stats['_equity_curve']['Equity']`가 있다.

## 7. 표로 만들기

`pd.DataFrame({컬럼이름: [값들], ...})`으로 표를 만든다. 리스트의 첫 번째 값이 첫 행, 두 번째 값이 둘째 행이 된다. 원문 위치는 `ds3_stockAnalysis.ipynb`다.

```python
_df2=pd.DataFrame({"c1": [1, 2, 3, 4, 5], "c2": [6, 7, 8, 9, 10]})
```

한국어 검색: `연습: np.where 조건식`

---

## 문제 3 (wk11형)

원문만 보면서 `practice.ipynb`에 푼다.

SK하이닉스(종목코드 `000660`)의 2025-01-02 ~ 2026-10-30 일간 주가를 FinanceDataReader로 받아 `data`에 저장하고, 아래 두 전략을 `backtesting`으로 백테스트해 비교한다.

- 전략 A (Buy & Hold): 처음에 매수해서 끝까지 보유한다.
- 전략 B (이동평균 crossover): 10일·30일 이동평균을 쓴다. 10일선이 30일선을 상향 돌파하면 매수하고, 하향 이탈하면 가진 주식을 전부 팔아 현금으로 둔다.
- 두 전략 모두 시작 자금 1000만 원, 수수료 0.2%, `exclusive_orders=True`.

1. 두 전략 클래스를 만든다.
2. 각각 실행해서 결과를 `stats_a`, `stats_b`에 저장한다.
3. 두 전략의 누적 수익률, MDD, 샤프 지수를 담은 표 `result`(행 2개: A, B)를 만들어 출력한다.

**답하는 방법:** 복습 2-3과 문제 3의 모든 셀을 실행하고 저장한 뒤 터미널에 "확인해줘"라고 하면 된다.


---

<!-- 2026-12-09 21:59 (crossover 그래프 설명 추가) -->

### 그래프로 보기

SK하이닉스의 실제 종가에 10일 이동평균(파란 선, `ma1`)과 30일 이동평균(주황 선, `ma2`)을 그린 것이다.

![crossover 설명 그래프](img/crossover.png)

읽는 법:

- **▲ (2025-05-09):** 파란 선이 주황 선 아래에 있다가 위로 올라갔다. 이날 `crossover(self.ma1, self.ma2)`가 참이 되어 **매수**한다.
- **회색 구간:** 파란 선이 계속 위에 있는 동안은 두 선이 엇갈리지 않으므로 `crossover`는 계속 거짓이다. 아무 주문도 하지 않고 **주식을 들고만 있다**. 이 사이에 주가가 약 19만 원에서 26만 원으로 올랐다.
- **▼ (2025-07-28):** 파란 선이 주황 선 아래로 내려갔다. 이날 `crossover(self.ma2, self.ma1)`이 참이 되어 **전부 판다**. 그 뒤로는 현금만 들고 다음 ▲를 기다린다.

엇갈린 날의 실제 숫자:

| 날짜 | 10일 이동평균 | 30일 이동평균 | 누가 위인가 | 결과 |
|---|---|---|---|---|
| 2025-05-08 | 182,490 | 184,677 | 주황 | |
| 2025-05-09 | 184,120 | 184,080 | **파랑** (뒤집힘) | `crossover(self.ma1, self.ma2)` 참 → 매수 |
| 2025-07-25 | 277,850 | 275,233 | 파랑 | |
| 2025-07-28 | 274,050 | 275,700 | **주황** (뒤집힘) | `crossover(self.ma2, self.ma1)` 참 → 매도 |

정리하면 `crossover(앞, 뒤)`는 "어제는 앞이 뒤보다 아래였는데 오늘은 위"인 날에만 참이다. 괄호 안 순서를 바꾸면 반대 방향의 엇갈림을 잡는다.

이동평균을 쓰는 이유: 종가(회색 선)는 매일 들쭉날쭉해서 그대로 비교하면 신호가 너무 자주 나온다. 평균을 내면 선이 부드러워져 큰 흐름만 남는다. 단기선이 장기선 위로 올라갔다는 것은 "최근 10일이 최근 30일보다 비싸졌다", 즉 오르는 흐름이 시작됐다는 뜻으로 본다.



---

<!-- 2026-12-09 22:05 (약자 풀이 추가) -->

### 약자 풀이

| 코드에 나오는 말 | 원래 말 | 뜻 |
|---|---|---|
| `SMA` | Simple Moving Average | 단순 이동평균. 최근 N일 종가를 그냥 평균 낸 것 |
| `SmaCross` | SMA + Crossover | "이동평균선 엇갈림 전략". 클래스 이름이라 마음대로 지어도 된다 |
| `ma1`, `ma2` | Moving Average 1, 2 | 이동평균 1번(단기), 2번(장기) |
| `n1`, `n2` | number 1, 2 | 이동평균 기간(일수) 1번, 2번 |
| `init` | initialize | 초기화. 시작할 때 한 번 하는 준비 |
| `self.I(...)` | Indicator | 지표. 이동평균처럼 주가로 계산한 보조 숫자 |
| `GOOG` | Google의 종목 기호 | 라이브러리에 들어 있는 구글 주가 예시 데이터. 우리는 쓰지 않는다 |
| `bt` | backtest | 백테스트 실행기를 담은 변수 이름 |
| `stats` | statistics | 통계. 백테스트 결과 지표 모음 |
| `MDD` | Maximum Drawdown | 최대 낙폭 |
| `fdr` | FinanceDataReader | 주가를 받아 오는 라이브러리의 별명 |
| `OHLCV` | Open, High, Low, Close, Volume | 시가, 고가, 저가, 종가, 거래량 |


---

<!-- 2026-12-09 22:26 -->

# 복습 2-3, 문제 3 채점

## 결과

| 부분 | 제출한 코드 | 판정 |
|---|---|---|
| 복습 2-3 (1) 최근 5일 | `last5 = cel[-5:0]` | ✗ 빈 표가 된다 (①) |
| 복습 2-3 (2) 처음 3일의 `Close` | `first3 = cel[:3]` | △ `Close`만 꺼내지 않음 (①) |
| 수집 | `fdr.DataReader('000660', '20250102', '20261030')` | ○ |
| `SmaCross` 이동평균 | `n1 = 10`, `n2 = 30`, `self.I(SMA, close, self.n1)` | ○ |
| `SmaCross` 매수 | `if crossover(self.ma1, self.ma2): self.buy()` | ○ |
| `SmaCross` 하향 이탈 | `self.sell()` (`self.position.close()`는 주석 처리) | ✗ 현금이 아니라 공매도가 된다 (②) |
| `BuyHold` | `if not self.position: self.buy()` | ○ |
| 실행 | `Backtest(data, ..., commission=.002, cash=10000000, exclusive_orders=True, finalize_trades=True)`, `run()` | ○ |
| `stats_a`, `stats_b` | `stats_a`에 `SmaCross`, `stats_b`에 `BuyHold` | ✗ A와 B가 뒤바뀜 (③) |
| 표 `result` | 열이 `A`, `B`, 행이 0, 1, 2 | ✗ 행·열이 반대이고 지표 이름이 없음 (④) |

전략 클래스의 뼈대, `Backtest` 인자, `stats['이름']`으로 값 꺼내기는 맞았다. `finalize_trades=True`(끝날 때 들고 있던 주식을 마지막 날 판 것으로 정리)를 넣은 것도 괜찮다.

## 정답 코드 (문제 3 전체)

셀 1: 데이터와 전략 클래스

```python
import FinanceDataReader as fdr
import pandas as pd
from backtesting import Backtest, Strategy
from backtesting.lib import crossover
from backtesting.test import SMA

data = fdr.DataReader('000660', '20250102', '20261030')

class BuyHold(Strategy):          # 전략 A
    def init(self):
        pass

    def next(self):
        if not self.position:
            self.buy()

class SmaCross(Strategy):         # 전략 B
    n1 = 10
    n2 = 30

    def init(self):
        close = self.data.Close
        self.ma1 = self.I(SMA, close, self.n1)
        self.ma2 = self.I(SMA, close, self.n2)

    def next(self):
        if crossover(self.ma1, self.ma2):
            self.buy()
        elif crossover(self.ma2, self.ma1):
            self.position.close()
```

셀 2: 실행

```python
bt_a = Backtest(data, BuyHold, commission=.002, cash=10000000, exclusive_orders=True, finalize_trades=True)
stats_a = bt_a.run()

bt_b = Backtest(data, SmaCross, commission=.002, cash=10000000, exclusive_orders=True, finalize_trades=True)
stats_b = bt_b.run()
```

셀 3: 표

```python
result = pd.DataFrame({
    '전략': ['A: Buy & Hold', 'B: SMA(10, 30) crossover'],
    '누적 수익률 (%)': [stats_a['Return [%]'], stats_b['Return [%]']],
    'MDD (%)': [stats_a['Max. Drawdown [%]'], stats_b['Max. Drawdown [%]']],
    '샤프 지수': [stats_a['Sharpe Ratio'], stats_b['Sharpe Ratio']]
})
result
```

| 전략 | 누적 수익률 (%) | MDD (%) | 샤프 지수 |
|---|---|---|---|
| A: Buy & Hold | 678.43 | −59.22 | 0.765 |
| B: SMA(10, 30) crossover | 379.10 | −37.82 | 0.924 |

## 틀린 부분 설명

### ① 자르기: 끝을 비우면 "끝까지"

`cel[-5:0]`은 "뒤에서 5번째부터 0번째 앞까지"라는 뜻인데, 0번째는 맨 앞이라 그 사이에 아무것도 없어서 **빈 표**가 된다. `:` 오른쪽을 비워야 "끝까지"다.

| 쓰는 법 | 결과 |
|---|---|
| `cel[-5:]` | 최근 5행 |
| `cel[-5:0]` | 0행 (빈 표) |
| `cel[:3]` | 처음 3행, 모든 컬럼 |
| `cel[:3]['Close']` | 처음 3행의 `Close`만 |

### ② `self.sell()`과 `self.position.close()`는 결과가 다르다

문제는 "하향 이탈하면 가진 주식을 전부 팔아 **현금으로 둔다**"였다. 제출한 코드는 `self.sell()`을 그대로 두고 `self.position.close()`를 주석으로 막았다.

| 코드 | 하는 일 | 그 뒤 상태 |
|---|---|---|
| `self.position.close()` | 가진 주식을 전부 판다 | 현금만 보유. 주가가 오르든 내리든 영향 없음 |
| `self.sell()` | 가진 주식을 팔고, **추가로 주식을 빌려서 더 판다**(공매도) | 주가가 내리면 이익, **오르면 손해** |

숫자로 보면 차이가 크다. 같은 데이터에서:

| | 거래 횟수 | 누적 수익률 | 시장에 들어가 있던 시간 |
|---|---|---|---|
| `self.position.close()` (정답) | 6회 | 379.10% | 62% |
| `self.sell()` (제출) | 13회 | 163.56% | 91% |

SK하이닉스는 이 기간에 크게 올랐다. `self.sell()`을 쓰면 현금으로 쉬어야 할 구간에 공매도를 하고 있어서, 주가가 오를 때마다 손해를 봤다.

원문 설명의 한국어 검색: `새로운 매도 포지션이 생성된다는 차이`

기억법: 문제에 **"매도(Cash)", "현금", "청산"** 이 나오면 `self.position.close()`. 원문 `SmaCross`를 가져다 쓸 때 `self.sell()` 줄을 반드시 바꾼다.

### ③ A와 B는 문제에 적힌 대로

문제에서 A는 Buy & Hold, B는 crossover였다. 제출한 코드는 `stats_a`에 crossover 결과가, `stats_b`에 Buy & Hold 결과가 들어 있다. 채점자는 A 칸의 숫자를 Buy & Hold로 읽으므로 둘 다 틀린 답이 된다. 클래스를 만들 때부터 문제 순서(A 먼저, B 다음)로 쓰면 덜 헷갈린다.

### ④ 표: 딕셔너리의 키가 "열"이 된다

`pd.DataFrame({키: [값들]})`에서 **키는 열 이름**, 리스트의 값들은 위에서 아래로 **행**이 된다. 제출한 표는 `"A"`, `"B"`를 키로 써서 전략이 열로 갔고, 행 이름이 0, 1, 2라서 어느 줄이 수익률이고 MDD인지 알 수 없다.

"행 2개(A, B)에 지표 3개"를 만들려면 **지표 이름을 키로** 쓰고, 리스트에 [A의 값, B의 값] 순서로 넣는다. 전략 이름도 열 하나로 넣는다.

```python
pd.DataFrame({
    '전략': ['A', 'B'],
    '누적 수익률 (%)': [A의 값, B의 값],
})
```

### ⑤ (채점 외) `import pandas as pd`

이번 셀에는 `import pandas as pd`가 없었다. 앞 문제에서 이미 불러와서 실행은 됐지만, 시험에서는 새 노트북이므로 `pd`를 쓰는 답안에 import를 꼭 넣는다.

---

## 복습 문제 3-2

종목, 기간, 이동평균 기간, 자금, 수수료를 바꿨다. `practice.ipynb`에 푼다.

현대차(종목코드 `005380`)의 2025-03-03 ~ 2026-09-30 일간 주가를 FinanceDataReader로 받아 `data`에 저장한다.

- 전략 A (Buy & Hold): 처음에 매수해서 끝까지 보유한다.
- 전략 B (이동평균 crossover): 5일·20일 이동평균. 상향 돌파하면 매수, 하향 이탈하면 전부 팔아 현금으로 둔다.
- 두 전략 모두 시작 자금 500만 원, 수수료 0.1%, `exclusive_orders=True`.

1. `data`의 최근 10거래일의 `Close`만 `recent`에 저장하고 출력한다.
2. 두 전략을 실행해 `stats_a`(A), `stats_b`(B)에 저장한다.
3. 행이 전략 2개(A, B), 열이 전략 이름·누적 수익률·MDD·샤프 지수인 표 `result`를 만들어 출력한다.

**답하는 방법:** 모든 셀을 실행하고 저장한 뒤 터미널에 "확인해줘"라고 하면 된다.


---

<!-- 2026-12-09 22:50 -->

# 문제 3 수정본 확인

`practice.ipynb`의 22:35 저장본을 기준으로 봤다. 그 뒤에 고친 것이 있으면 저장하고 다시 알려 주면 된다.

## 결과

| 고친 곳 | 지금 코드 | 판정 |
|---|---|---|
| 최근 5일 | `last5 = cel[-5:]` | ○ |
| 처음 3일의 `Close` | `first3 = cel[:3]` | ✗ 그대로다. `cel[:3]['Close']`여야 한다 |
| 하향 이탈 | `self.position.close()` (`self.sell()`은 주석) | △ 코드는 맞는데 **셀을 다시 실행하지 않아** 결과에 반영되지 않았다 (①) |
| A와 B | `stats_a`에 `BuyHold`, `stats_b`에 `SmaCross` | ○ |
| 표 `result` | 지표 이름이 열, 전략 2개가 행 | ○ 모양은 정답. B 행의 숫자만 옛 값이다 (①) |
| `import pandas as pd` | 표 셀에 추가함 | ○ |

지금 출력된 표와 정답을 비교하면 A 행은 맞고 B 행만 다르다.

| 전략 | 누적 수익률 (%) | MDD (%) | 샤프 지수 | 거래 횟수 |
|---|---|---|---|---|
| A (지금 출력) | 678.43 | −59.22 | 0.765 | 1 |
| B (지금 출력) | 163.56 | −41.43 | 0.534 | 13 |
| **B (정답)** | **379.10** | **−37.82** | **0.924** | **6** |

163.56%와 13회는 지난번 `self.sell()`일 때 나온 값과 똑같다.

## ① 셀의 글자를 고쳐도, 실행하지 않으면 옛 코드가 돈다

Jupyter는 셀을 **실행한 순간의 코드**를 기억한다. 이 기억을 들고 있는 것이 커널(kernel, 노트북의 코드를 실제로 돌리는 Python 프로그램)이다. 셀의 글자만 고치고 실행하지 않으면 커널은 여전히 옛 `SmaCross`(`self.sell()` 버전)를 갖고 있고, 아래의 `Backtest(data, SmaCross, ...)`는 그 옛 클래스를 쓴다.

화면에서 확인하는 법: 셀 왼쪽의 `In [숫자]`는 실행된 순서다.

| 셀 | 왼쪽 숫자 |
|---|---|
| `last5`, `first3` 셀 | `In [25]` |
| **`class SmaCross` 셀** | **`In [19]`** |
| `bt_a` 셀 | `In [26]` |
| `bt_b` 셀 | `In [27]` |
| `result` 셀 | `In [28]` |

클래스 셀만 19로 혼자 작다. 고친 뒤에 실행하지 않았다는 뜻이다. 위에서 아래로 숫자가 커져야 정상이다.

고치는 법은 둘 중 하나다.

- 클래스 셀에서 Shift+Enter를 누르고, 그 아래 셀(`bt_a`, `bt_b`, `result`)을 차례로 다시 실행한다.
- 메뉴 **Kernel → Restart & Run All**: 커널을 새로 켜고 맨 위부터 전부 다시 실행한다.

**시험에서는 제출 직전에 Kernel → Restart & Run All을 한 번 누르고 저장한다.** 중간고사 안내가 "소스와 출력이 함께 있는 ipynb 제출"이었으므로, 코드와 출력이 서로 다르면 맞게 고친 코드도 틀린 답으로 보인다. import가 빠진 것도 이때 에러로 드러난다.

## 할 일

1. `first3 = cel[:3]['Close']`로 고친다.
2. Kernel → Restart & Run All을 누른다.
3. `result`의 B 행이 379.10 / −37.82 / 0.924인지 직접 확인한다. 맞으면 다시 확인받을 필요 없이 아래 복습 문제 3-2로 간다.

---

## 복습 문제 3-2

종목, 기간, 이동평균 기간, 자금, 수수료를 바꿨다. `practice.ipynb`에 푼다.

현대차(종목코드 `005380`)의 2025-03-03 ~ 2026-09-30 일간 주가를 FinanceDataReader로 받아 `data`에 저장한다.

- 전략 A (Buy & Hold): 처음에 매수해서 끝까지 보유한다.
- 전략 B (이동평균 crossover): 5일·20일 이동평균. 상향 돌파하면 매수, 하향 이탈하면 전부 팔아 현금으로 둔다.
- 두 전략 모두 시작 자금 500만 원, 수수료 0.1%, `exclusive_orders=True`.

1. `data`의 최근 10거래일의 `Close`만 `recent`에 저장하고 출력한다.
2. 두 전략을 실행해 `stats_a`(A), `stats_b`(B)에 저장한다.
3. 행이 전략 2개(A, B), 열이 전략 이름·누적 수익률·MDD·샤프 지수인 표 `result`를 만들어 출력한다.

**답하는 방법:** Kernel → Restart & Run All로 모든 셀을 실행하고 저장한 뒤 터미널에 "확인해줘"라고 하면 된다.


---

<!-- 2026-12-09 22:51 -->

# 문제 3 수정본 재확인: 전부 정답

`practice.ipynb`의 22:50 저장본 기준이다.

| 확인한 것 | 지금 상태 | 판정 |
|---|---|---|
| 처음 3일의 `Close` | `first3 = cel[:3]['Close']` | ○ |
| 셀 실행 순서 | `In [1]`부터 `In [12]`까지 위에서 아래로 차례대로 | ○ Restart & Run All이 된 상태 |
| A (Buy & Hold) | 678.43 / −59.22 / 0.765, 거래 1회 | ○ |
| B (crossover) | 379.10 / −37.82 / 0.924, 거래 6회 | ○ |
| 표 `result` | 행이 전략 2개, 열이 전략 이름·누적 수익률·MDD·샤프 지수 | ○ |

문제 3은 이제 정답과 같다. 이번에는 정답 코드를 보고 고쳤으니, 아래 복습 문제 3-2는 원문만 보고 처음부터 써 본다.

원문 위치 (`ds3_stockQuantBacktest.ipynb`):

| 찾는 것 | 코드 검색 | 한국어 검색 |
|---|---|---|
| `SmaCross` 클래스 | `from backtesting.test import SMA, GOOG` | `첫 시도: MA 투자전략` |
| 현금으로 돌아가기 | `self.position.close() #self.close() -> Error` | `새로운 매도 포지션이 생성된다는 차이` |
| Buy & Hold | `if not self.position:` | `포지션이 없는지 확인` |
| `Backtest` 실행 | `bt = Backtest(sse2010_2024df, SmaCross, commission=.002, cash=1000000, exclusive_orders=True)` | `백테스트 run!` |

---

## 복습 문제 3-2

종목, 기간, 이동평균 기간, 자금, 수수료를 바꿨다. `practice.ipynb`에 푼다.

현대차(종목코드 `005380`)의 2025-03-03 ~ 2026-09-30 일간 주가를 FinanceDataReader로 받아 `data`에 저장한다.

- 전략 A (Buy & Hold): 처음에 매수해서 끝까지 보유한다.
- 전략 B (이동평균 crossover): 5일·20일 이동평균. 상향 돌파하면 매수, 하향 이탈하면 전부 팔아 현금으로 둔다.
- 두 전략 모두 시작 자금 500만 원, 수수료 0.1%, `exclusive_orders=True`.

1. `data`의 최근 10거래일의 `Close`만 `recent`에 저장하고 출력한다.
2. 두 전략을 실행해 `stats_a`(A), `stats_b`(B)에 저장한다.
3. 행이 전략 2개(A, B), 열이 전략 이름·누적 수익률·MDD·샤프 지수인 표 `result`를 만들어 출력한다.

**답하는 방법:** Kernel → Restart & Run All로 모든 셀을 실행하고 저장한 뒤 터미널에 "확인해줘"라고 하면 된다.


---

<!-- 2026-12-09 23:09 -->

# 3단계 마무리: 백테스트 옆 기능 (최적화, RSI 전략, 샤프 지수 직접 계산)

복습 문제 3-2는 건너뛴다. 앞으로 복습 문제는 내지 않고, 틀린 곳을 고친 답안만 확인한다.

wk11 과제는 "Buy & Hold와 이동평균 crossover 비교"였다. 중간고사는 과제에 수업 자료의 옆 기능을 하나 붙여서 냈으므로, 같은 원문에 있는 기능 세 가지를 본다. 끝에 이 세 가지를 쓰는 문제 3-3이 있다.

---

## 개념 1: 전략 최적화 `bt.optimize`

**뜻:** 이동평균 기간을 10일·30일로 정한 것은 임의의 선택이다. 기간을 여러 값으로 바꿔 가며 백테스트를 반복해서, 결과가 가장 좋은 조합을 찾아 주는 기능이 최적화(optimize)다.

**숫자 예:** `n1`을 5, 10, 15, 20, 25로, `n2`를 20, 30, 40, 50, 60으로 바꾸면 5 × 5 = 25가지다. 여기서 "단기 기간이 장기 기간보다 짧아야 한다"(`n1 < n2`)는 조건에 맞는 23가지만 실행한다. SK하이닉스 데이터에서는 5일·40일이 가장 좋았고, 우리가 쓴 10일·30일(379.10%)보다 수익률이 높다.

**원문 코드:**

```python
output = bt.optimize(n1=range(5,60,5),
                     n2=range(50,200,5),
                     maximize='Return [%]', 
                     #maximize='Equity Final [$]',
                     constraint=lambda param: param.n1 < param.n2)
print(output)
```

```python
print("최적화된 매개변수 조합:", output._strategy)
```

| 코드 | 뜻 |
|---|---|
| `bt` | backtest의 약자. `Backtest(...)`로 만든 객체 |
| `n1=range(5,60,5)` | `n1`을 5부터 5씩 늘려 55까지 시험한다. `range(시작, 끝, 간격)`에서 끝 값은 포함하지 않는다 |
| `maximize='Return [%]'` | 누적 수익률이 가장 큰 조합을 고른다. 이름은 `stats`를 출력했을 때 왼쪽에 보이는 글자 그대로다 |
| `constraint=lambda param: param.n1 < param.n2` | constraint는 제약 조건. `param`은 parameter(매개변수)의 약자. `lambda`는 이름 없는 한 줄 함수다. `n1 < n2`인 조합만 실행한다 |
| `output` | 가장 좋은 조합의 결과. `stats`와 똑같이 `output['Return [%]']`로 값을 꺼낸다 |
| `output._strategy` | 가장 좋은 조합이 무엇인지. `SmaCross(n1=5,n2=40)`처럼 나온다 |

**주의 두 가지:**

- `optimize`에 쓰는 이름(`n1`, `n2`)은 전략 클래스 안에 `n1 = 10`, `n2 = 30`처럼 **클래스 변수로 있는 이름**이어야 한다.
- 이 원문 셀의 `SmaCross`는 하향 이탈에 `self.sell()`을 쓴다. 문제가 "현금"이면 `self.position.close()`로 바꾼다.

| 찾는 것 | 코드 검색 | 한국어 검색 |
|---|---|---|
| 최적화 실행 | `output = bt.optimize(n1=range(5,60,5),` | `투자전략 최적화 optimize` |
| 최적 조합 출력 | `print("최적화된 매개변수 조합:", output._strategy)` | `최적화된 매개변수 조합` (2번 나온다. 첫 번째가 이동평균, 두 번째가 RSI) |

---

## 개념 2: RSI 전략

**뜻:** RSI는 Relative Strength Index(상대강도지수)의 약자다. 최근 14일 동안 "오른 날의 평균 상승 폭"과 "내린 날의 평균 하락 폭"을 비교해서 0~100 사이 숫자로 나타낸다. 많이 올랐으면 100에, 많이 내렸으면 0에 가까워진다.

**숫자 예:** 최근 14일의 평균 상승 폭이 300원, 평균 하락 폭이 100원이면

- 상승 폭 ÷ 하락 폭 = 300 ÷ 100 = 3
- RSI = 100 − 100 ÷ (1 + 3) = 75

| RSI | 부르는 말 | 뜻 | 전략 |
|---|---|---|---|
| 70 이상 | 과매수 | 너무 많이 사서 가격이 지나치게 올랐다. 곧 내릴 수 있다 | 판다 |
| 30 이하 | 과매도 | 너무 많이 팔아서 가격이 지나치게 내렸다. 곧 오를 수 있다 | 산다 |

이동평균 crossover는 "오르기 시작하면 산다"이고, RSI 전략은 반대로 "많이 내렸을 때 산다"이다.

![RSI 전략](img/rsi.png)

그림의 실제 숫자:

| 날짜 | RSI | 일어난 일 |
|---|---|---|
| 2025-04-04 | 37.3 | 아직 30 위 |
| 2025-04-07 | 29.7 | 30 아래로 내려감 → 매수 신호. 다음 거래일(04-08) 시가 172,000원에 매수 |
| 2025-06-05 | 69.6 | 아직 70 아래 |
| 2025-06-09 | 71.7 | 70 위로 올라감 → 매도 신호. 다음 거래일(06-10) 시가 231,000원에 매도 |

**원문 코드:**

```python
import datetime
import pandas_ta_classic as ta
import pandas as pd

from backtesting import Backtest
from backtesting import Strategy
from backtesting.lib import crossover

class RsiOscillator(Strategy):

    upper_bound = 70 # 70이상이면 과매수
    lower_bound = 30 # 30이하이면 과매도
    rsi_window = 14 # 이전 14개 데이터항목을 기준으로 계산한다.

    def init(self):
        self.rsi = self.I(ta.rsi, pd.Series(self.data.Close), self.rsi_window)

    def next(self):
        if crossover(self.rsi, self.upper_bound):
            self.position.close() #self.close() -> Error
        elif crossover(self.lower_bound, self.rsi):
            self.buy()

bt = Backtest(sse2010_2024df, RsiOscillator, cash=1000000, commission=.002)
stats = bt.run()
```

| 코드 | 뜻 |
|---|---|
| `RsiOscillator` | Oscillator는 진동자. 0~100 사이를 오르내리는 지표라는 뜻이다. 클래스 이름일 뿐이라 바꿔도 된다 |
| `ta` | technical analysis(기술적 분석)의 약자. 가격으로 RSI 같은 지표를 계산해 주는 라이브러리 `pandas_ta_classic`의 별명 |
| `upper_bound`, `lower_bound` | 상한(70), 하한(30) |
| `rsi_window` | window는 계산에 쓰는 기간. 14일 |
| `self.I(ta.rsi, pd.Series(self.data.Close), self.rsi_window)` | `I`는 indicator(지표)의 약자. `ta.rsi(종가, 14)`를 계산해 지표로 등록한다. `ta.rsi`는 pandas의 Series를 받으므로 `pd.Series(...)`로 감싼다. 이동평균 때의 `self.I(SMA, close, self.n1)`과 같은 모양이다 |
| `crossover(self.rsi, self.upper_bound)` | RSI가 70을 아래에서 위로 뚫은 날 → `self.position.close()`로 전부 팔아 현금 |
| `crossover(self.lower_bound, self.rsi)` | 30이 RSI를 아래에서 위로 뚫은 날, 즉 **RSI가 30 아래로 내려간 날** → 매수 |

`crossover(a, b)`는 항상 "a가 b 위로 올라간 날"이다. "RSI가 30 아래로 내려감"을 쓰려면 순서를 뒤집어 `crossover(30, RSI)`로 쓴다.

이 전략은 `import pandas as pd`와 `import pandas_ta_classic as ta`가 둘 다 있어야 실행된다.

| 찾는 것 | 코드 검색 | 한국어 검색 |
|---|---|---|
| RSI 전략 클래스 | `class RsiOscillator(Strategy):` | `RSI가 적정구간 이하` |

---

## 개념 3: 샤프 지수 직접 계산

**뜻:** 샤프 지수(Sharpe ratio)는 "위험 한 단위를 감수하고 얻은 초과 수익"이다. 수익률이 같아도 가격이 덜 출렁인 쪽이 샤프 지수가 높다.

샤프 지수 = (연 수익률 − 무위험 수익률) ÷ 연 변동성

- 무위험 수익률: 국채처럼 위험 없이 얻는 수익률. 원문은 3%를 쓴다.
- 변동성: 일별 수익률의 표준편차. 가격이 얼마나 출렁이는지를 나타낸다.

**숫자 예:** 연 수익률 15%, 무위험 수익률 3%, 연 변동성 20%이면 (0.15 − 0.03) ÷ 0.20 = 0.6

**원문 코드** (`ds3_stockAnalysis.ipynb`):

```python
returnsDaily = np.array([0.002, 0.001, -0.003, 0.004, 0.002, 0.001, -0.002])
riskFreeRate = 0.03 # 연간화된 무위험 수익률(예: 3% 국채 수익률)
tradingDays = 250 # 평균개장일수 (토,일,공휴 등 제외)
returnYearly = np.mean(returnsDaily) * tradingDays
stdYearly = np.std(returnsDaily) * np.sqrt(tradingDays)
sharpe_ratio = (returnYearly - riskFreeRate) / stdYearly
```

| 코드 | 뜻 |
|---|---|
| `returnsDaily` | 일별 수익률. 원문은 숫자 7개를 직접 넣었다. 실제 주가로 하려면 이 줄만 `data.Close.pct_change()`로 바꾼다 |
| `riskFreeRate` | risk-free rate, 무위험 수익률 (연 3%) |
| `tradingDays` | 1년 중 주식 시장이 열리는 날 수 (250) |
| `np.mean(returnsDaily) * tradingDays` | 일별 수익률 평균 × 250 = 연 수익률 |
| `np.std(...)` | std는 standard deviation(표준편차)의 약자 |
| `np.sqrt(tradingDays)` | sqrt는 square root(제곱근)의 약자. 일별 표준편차에 √250을 곱하면 연 변동성이 된다. 수익률은 250을 곱하고, 표준편차는 √250을 곱한다 |

**주의:** `stats['Sharpe Ratio']`와 직접 계산한 값은 **서로 다르게 나온다.** backtesting은 무위험 수익률을 0으로 두고, 수수료가 반영된 자산 곡선에서 복리로 연 수익률을 구하기 때문이다. 문제가 "backtesting 결과에서 꺼내라"인지 "식으로 직접 계산하라"인지 보고 고른다.

| 찾는 것 | 코드 검색 | 한국어 검색 |
|---|---|---|
| 샤프 지수 식 (`ds3_stockAnalysis.ipynb`) | `sharpe_ratio = (returnYearly - riskFreeRate) / stdYearly` | `(4) 위험 조정 수익` |

---

## 개념 4: 차트 `bt.plot()`

`bt.run()` 뒤에 `bt.plot()`을 쓰면 자산이 변해 온 곡선과 사고판 시점이 표시된 차트가 나온다. 한 줄이라 외울 것은 없고, 문제에 "백테스트 결과 차트"가 나오면 이것이다.

| 찾는 것 | 코드 검색 | 한국어 검색 |
|---|---|---|
| 결과 차트 | `bt.plot()` (9번 나온다. 아무 곳이나 같다) | `기본으로 사용하는 Bokeh` |

---

## 문제 3-3 (wk11형 옆 기능)

`practice.ipynb`의 문제 3 아래에 이어서 푼다. 문제 3에서 만든 `data`(SK하이닉스), `SmaCross`, `bt_b`를 그대로 쓴다.

1. `bt_b`를 최적화한다. `n1`은 5, 10, 15, 20, 25, `n2`는 20, 30, 40, 50, 60 중에서 `n1 < n2`인 조합만 시험하고, 누적 수익률이 가장 큰 조합의 결과를 `opt`에 저장한다. 가장 좋은 조합과 그때의 누적 수익률을 출력한다.
2. RSI 전략 클래스를 만든다. 기간 14일, 상한 70, 하한 30. RSI가 30 아래로 내려가면 매수하고, 70 위로 올라가면 전부 팔아 현금으로 둔다. `data`에 시작 자금 1000만 원, 수수료 0.2%로 실행해 `stats_rsi`에 저장하고, 누적 수익률과 거래 횟수를 출력한다.
3. `data` 종가의 일별 단순수익률로 샤프 지수를 직접 계산해 `sharpe_ratio`에 저장하고 출력한다. 무위험 수익률 3%, 연 거래일 250일.

**답하는 방법:** Kernel → Restart & Run All로 모든 셀을 실행하고 저장한 뒤 터미널에 "확인해줘"라고 하면 된다.


---

<!-- 2026-12-09 23:40 -->

# 문제 3-3 채점, 그리고 4단계: Spark 시작 (wk12형)

## 1부. 문제 3-3 채점

| 부분 | 제출한 코드 | 판정 |
|---|---|---|
| (1) 최적화 범위 | `n1=range(5,25,5)`, `n2=range(20,60,10)` | ✗ 25와 60이 빠졌다 (①) |
| (1) 나머지 인자 | `maximize='Return [%]'`, `constraint=lambda param: param.n1 < param.n2` | ○ |
| (1) 출력 | `opt._strategy`만 출력 | △ 누적 수익률 출력이 빠졌다 (②) |
| (2) RSI 클래스 | 14, 70, 30, `self.position.close()` / `self.buy()` | ○ |
| (2) 실행 | `Backtest(data, RsiOscillator, cash=10000000, commission=.002, finalize_trades=True)` | ○ 48.61% |
| (2) 출력 | 누적 수익률만 출력. 거래 횟수는 `#print(stats_rsi[''])`로 비어 있음 | △ 거래 횟수가 빠졌다 (②) |
| (3) 샤프 지수 | 원문 식에 `data.Close.pct_change()`를 넣음 | ○ 1.874 |

RSI 클래스와 샤프 지수는 완전히 맞았다. 고칠 곳은 `range` 끝 값과 출력 두 줄이다.

### 정답 코드 (고칠 부분만)

```python
opt = bt_b.optimize(n1=range(5,30,5),
                    n2=range(20,70,10),
                    maximize='Return [%]',
                    constraint=lambda param: param.n1 < param.n2)
print("최적화된 매개변수 조합:", opt._strategy)
print(opt['Return [%]'])
```

```python
print(stats_rsi['Return [%]'])
print(stats_rsi['# Trades'])
```

### ① `range(시작, 끝, 간격)`은 끝 값을 포함하지 않는다

| 쓴 것 | 실제로 시험한 값 | 문제가 요구한 값 | 고친 것 |
|---|---|---|---|
| `range(5,25,5)` | 5, 10, 15, 20 | 5, 10, 15, 20, **25** | `range(5,30,5)` |
| `range(20,60,10)` | 20, 30, 40, 50 | 20, 30, 40, 50, **60** | `range(20,70,10)` |

끝 값은 "마지막으로 넣고 싶은 값보다 큰 수"로 쓴다. 이번에는 가장 좋은 조합(5일·40일)이 우연히 범위 안에 있어서 결과가 같았지만, 25일이나 60일이 최고였다면 답이 달라졌다. 조합 수로 확인할 수 있다. 진행 막대에 15가 찍혔는데, 맞게 쓰면 23이 찍힌다.

슬라이싱 `cel[-5:]`, `cel[:3]`에서 틀렸던 것과 같은 종류다. Python에서 범위의 끝은 항상 포함되지 않는다.

### ② 결과 항목 이름은 `print(stats)` 출력의 왼쪽 글자 그대로

`stats`에서 값을 꺼내는 이름은 `print(stats_rsi)`를 한 번 실행하면 왼쪽에 전부 나온다. 거기서 복사하면 된다.

| 문제에 나오는 말 | 이름 |
|---|---|
| 누적 수익률 | `'Return [%]'` |
| MDD(최대 낙폭) | `'Max. Drawdown [%]'` |
| 샤프 지수 | `'Sharpe Ratio'` |
| 거래 횟수 | `'# Trades'` |
| 승률 | `'Win Rate [%]'` |
| 최종 자산 | `'Equity Final [$]'` |

`opt`도 `stats`와 같은 종류라서 `opt['Return [%]']`로 꺼낸다.

**고칠 것:** 위 두 셀을 고친다. 아래 4단계 문제를 풀고 "확인해줘"라고 할 때 같이 확인한다.

---

## 2부. 4단계: Spark 시작 (wk12형)

여기서부터는 주식이 아니라 Spark다. 원문은 `ds3_spark_rdd.ipynb`이고, wk12 과제는 "SparkSession을 만들고 버전을 출력하라"였다.

### 개념 1: SparkSession 만들기

**뜻:** Spark는 큰 데이터를 여러 컴퓨터(또는 한 컴퓨터의 여러 코어)에 나눠서 처리하는 프로그램이다. Python에서 Spark를 쓰려면 먼저 Spark에 접속하는 입구를 하나 만들어야 하는데, 그 입구가 SparkSession이다. 관례로 `spark`라는 변수에 담고, 이후 모든 작업은 `spark.`으로 시작한다. pandas를 쓰기 전에 `import pandas as pd`를 하는 것처럼, Spark 문제는 항상 이 코드로 시작한다.

**원문 코드:**

```python
import os, sys
import pyspark

os.environ["PYSPARK_PYTHON"]=sys.executable          # Worker가 사용할 Python 실행 파일 경로 설정 (리눅스 "/usr/bin/python3")
os.environ["PYSPARK_DRIVER_PYTHON"]=sys.executable   # Driver에서도 동일한 Python 경로 설정

myConf=pyspark.SparkConf() # 기본 설정 객체 생성, 여기에 필요한 설정 정의

spark = pyspark.sql.SparkSession\
    .builder\
    .master("local")\
    .appName("myApp")\
    .config(conf=myConf)\
    .getOrCreate()
```

| 코드 | 뜻 |
|---|---|
| `os`, `sys` | operating system(운영체제), system의 약자. 환경변수와 Python 경로를 다루는 기본 모듈 |
| `os.environ[...]` | environ은 environment(환경)의 약자. 환경변수(프로그램들이 읽어 가는 컴퓨터 설정값)를 읽거나 쓴다 |
| `sys.executable` | 지금 이 노트북을 돌리고 있는 Python 실행 파일의 경로. 우리 환경에서는 `C:\Users\wneh2\Code\env3.9\Scripts\python.exe` |
| `PYSPARK_PYTHON` | Spark의 worker(실제 계산을 하는 일꾼)가 쓸 Python |
| `PYSPARK_DRIVER_PYTHON` | Spark의 driver(일을 지시하는 쪽, 즉 이 노트북)가 쓸 Python |
| `pyspark.SparkConf()` | Conf는 configuration(설정)의 약자. 설정을 담는 빈 객체 |
| `.builder` | SparkSession을 조립하기 시작한다 |
| `.master("local")` | 어디서 실행할지. `local`은 내 컴퓨터에서 코어 1개. `local[2]`는 2개, **`local[*]`는 쓸 수 있는 모든 코어** |
| `.appName("myApp")` | app은 application의 약자. 이 작업에 붙이는 이름 |
| `.config(conf=myConf)` | 위에서 만든 설정을 적용한다 |
| `.getOrCreate()` | 이미 만든 SparkSession이 있으면 그것을 가져오고(get), 없으면 새로 만든다(create) |

줄 끝의 `\`는 "명령이 다음 줄로 이어진다"는 표시다. `\` 뒤에 빈칸이 있으면 에러가 나므로 그대로 복사한다.

환경변수 두 줄을 **SparkSession을 만들기 전에** 써야 한다. Python이 여러 개 깔린 컴퓨터에서 Spark가 다른 Python을 집으면 뒤에서 에러가 나기 때문이다.

| 찾는 것 | 코드 검색 | 한국어 검색 |
|---|---|---|
| SparkSession 만들기 | `myConf=pyspark.SparkConf() # 기본 설정 객체 생성` | `필요한 설정은 SparkSession이 만들어지기 전에` |
| `local[*]` 설명 | (설명 글이라 코드 없음) | `가능한 최대한의` |

### 개념 2: 버전과 환경변수 출력

SparkSession 코드 바로 아래에 버전을 확인하는 셀이 차례로 있다.

**원문 코드** (셀 하나에 한 줄씩):

```python
spark.version
```

```python
!java -version
```

```python
!javac -version
```

```python
!python --version
```

```python
import sys
sys.version
```

```python
sys.executable
```

```python
os.environ['PYSPARK_DRIVER_PYTHON']
```

```python
os.environ['PYSPARK_PYTHON']
```

| 코드 | 뜻 |
|---|---|
| `spark.version` | Spark의 버전. 우리 환경은 `'4.0.4'` |
| `!` | Jupyter에서 Python이 아니라 명령 프롬프트(cmd) 명령을 실행한다는 표시 |
| `!java -version` | Java 실행기의 버전. Spark는 Java 위에서 돌아가므로 Java가 깔려 있어야 한다. `-`가 한 개다 |
| `!javac -version` | javac는 Java compiler(자바 컴파일러)의 약자. `java`와 버전이 같아야 한다 |
| `!python --version` | Python 버전. `--`로 **두 개**다 |
| `sys.version` | Python 버전을 Python 코드로 확인 |

**주의:** Jupyter는 셀의 마지막 줄만 자동으로 출력한다. 한 셀에 여러 값을 쓰려면 `print(...)`로 감싸거나 셀을 나눈다(문제 2에서 틀렸던 것).

| 찾는 것 | 코드 검색 | 한국어 검색 |
|---|---|---|
| 버전 출력 셀들 | `!javac -version` | `오류: spark-warehouse 설정` (이 제목 바로 위에 버전 셀들이 모여 있다) |
| Python 경로 | `sys.executable` (9번 나온다) | `현재 사용 중인 파이썬 인터프리터` |

### 개념 3: 설정값 읽기 `spark.conf.get` (옆 기능)

**뜻:** Spark는 표 데이터를 저장할 때 쓰는 작업 폴더 `spark-warehouse`(warehouse는 창고)를 현재 폴더 아래에 자동으로 만든다. 이 폴더가 어디인지처럼, Spark에 적용된 설정값은 `spark.conf.get('설정 이름')`으로 읽는다.

**원문 코드:**

```python
spark.conf.get('spark.sql.warehouse.dir')
```

`dir`은 directory(폴더)의 약자다. 원문 출력은 `'file:/C:/Users/admin/Code/git/bb/jsl/pyds/spark-warehouse'`처럼 나온다.

| 찾는 것 | 코드 검색 | 한국어 검색 |
|---|---|---|
| 설정값 읽기 | `spark.conf.get('spark.sql.warehouse.dir')` | `spark-warehouse 디렉토리는` |

---

## 문제 4 (wk12형)

`practice.ipynb`의 맨 아래에 이어서 푼다.

1. 환경변수 `PYSPARK_PYTHON`, `PYSPARK_DRIVER_PYTHON`을 지금 실행 중인 Python의 경로로 설정하고, SparkSession을 만들어 `spark`에 저장한다. 실행 위치는 "내 컴퓨터에서 쓸 수 있는 모든 코어", 앱 이름은 `"final"`로 한다.
2. Python의 버전과 실행 파일 경로, 두 환경변수의 값을 출력한다.
3. Spark의 버전을 출력한다.
4. java와 javac의 버전을 출력한다.
5. spark-warehouse 폴더의 위치를 출력한다.

**답하는 방법:** 1부의 두 셀도 고친 뒤, Kernel → Restart & Run All로 모든 셀을 실행하고 저장하고 터미널에 "확인해줘"라고 하면 된다.


---

<!-- 2026-12-09 23:50 -->

문제 3-3 고친 답안 확인 (23:50 저장본): 전부 정답. `range(5,30,5)`, `range(20,70,10)`, `opt['Return [%]']` 534.22, `stats_rsi['# Trades']` 2. 3단계 완료.


---

<!-- 2026-12-10 00:06 -->

# 문제 4 채점, 그리고 5단계 전반: RDD 변환 (wk13형)

## 1부. 문제 4 채점

| 부분 | 제출한 코드 | 판정 |
|---|---|---|
| (1) 환경변수 두 줄 | `os.environ["PYSPARK_PYTHON"]=sys.executable` 등 | ○ |
| (1) 앱 이름 | `.appName("final")` | ○ |
| (1) 실행 위치 | `.master("local")` | ✗ 코어 1개다. "모든 코어"는 `local[*]` (①) |
| (2) Python 버전·경로·환경변수 | `!python --version`, `sys.executable`, `os.environ[...]` 두 개 | ○ |
| (3) Spark 버전 | `spark.version` → `'4.0.4'` | ○ |
| (4) java, javac | `!java -version`, `!javac -version` → 둘 다 21.0.6 | ○ |
| (5) warehouse 위치 | `spark.conf.get('spark.sql.warehouse.dir')` | ○ |

한 곳만 틀렸다.

### 정답 코드 (고칠 부분만)

```python
spark = pyspark.sql.SparkSession\
    .builder\
    .master("local[*]")\
    .appName("final")\
    .config(conf=myConf)\
    .getOrCreate()
```

### ① `.master(...)`에 쓰는 값

| 값 | 뜻 |
|---|---|
| `"local"` | 내 컴퓨터, 코어 1개 |
| `"local[2]"` | 내 컴퓨터, 코어 2개 |
| `"local[*]"` | 내 컴퓨터, **쓸 수 있는 모든 코어** |

원문 한국어 검색: `가능한 최대한의`

**고칠 때 주의:** `"local[*]"`로 고치고 그 셀만 다시 실행하면 **적용되지 않는다.** `.getOrCreate()`는 이미 만든 SparkSession이 있으면 그것을 그대로 돌려주기 때문이다. 반드시 **Kernel → Restart & Run All**을 해야 새 설정으로 만들어진다. (원문 한국어 검색: `기존에 만들어진 SparkSession이 있다면`)

제대로 바뀌었는지는 아래 한 줄로 확인한다. `'local[*]'`가 나와야 한다.

```python
spark.conf.get('spark.master')
```

**고칠 것:** `.master("local[*]")`로 고치고, 그 아래에 `spark.conf.get('spark.master')` 셀을 하나 추가한다. 아래 문제 5와 같이 확인한다.

---

## 2부. 5단계 전반: RDD 변환 (wk13형)

wk13 과제는 "사각형의 가로, 세로 문자열로 RDD를 만들고 map으로 면적을 구해 판정하라"였다. 중간고사가 과제의 map에 reduce를 붙여 냈으므로, map 옆에 있는 filter, reduce, 통계 함수까지 본다. 원문은 계속 `ds3_spark_rdd.ipynb`다.

### 개념 1: RDD 만들기와 꺼내 보기

**뜻:** RDD는 Resilient Distributed Dataset(장애에 강한 분산 데이터 묶음)의 약자다. Spark가 다루는 가장 기본적인 데이터 묶음이고, 지금은 "Spark 안에 들어간 리스트"라고 생각하면 된다. Python 리스트를 Spark에 넣으면 RDD가 된다.

**원문 코드:**

```python
myList=[1,2,3,4,5,6,7]
```

```python
myRdd1 = spark.sparkContext.parallelize(myList)
```

```python
myRdd1.take(3) #Py4JJavaError가 나면 PSPARK_PYTHON, PYSPARK_DRIVER_PYTHON 경로 설정해야 한다. 
```

출력: `[1, 2, 3]`

| 코드 | 뜻 |
|---|---|
| `spark.sparkContext` | SparkSession 안에 있는, RDD를 다루는 담당자. context는 "작업 환경" |
| `.parallelize(myList)` | parallelize는 "병렬로 만들다". Python 리스트를 Spark에 나눠 넣어 RDD로 만든다 |
| `.take(3)` | 앞에서 3개만 꺼내 Python 리스트로 돌려준다 |
| `.collect()` | **전부** 꺼내 Python 리스트로 돌려준다. collect는 "모으다" |

RDD는 그냥 출력하면 내용이 안 보인다. `print(myRdd1)`을 하면 `ParallelCollectionRDD[0] at ...` 같은 이름만 나온다. 내용을 보려면 반드시 `.collect()`나 `.take(n)`을 붙인다.

| 찾는 것 | 코드 검색 | 한국어 검색 |
|---|---|---|
| 리스트로 RDD 만들기 | `myRdd1 = spark.sparkContext.parallelize(myList)` | `List에서 RDD 생성하기` |
| 꺼내 보기 | `myRdd1.take(3)` | `RDD를 화면에 출력하기 위해서는` |

### 개념 2: `map`과 `lambda`

**뜻:** `map(함수)`는 RDD의 **원소 하나하나에 같은 함수를 적용**해서 새 RDD를 만든다. 원소 개수는 그대로다. `lambda x: x * x`는 "x를 받아서 x * x를 돌려주는 이름 없는 함수"다.

**숫자 예:** `[1, 2, 3, 4]`에 `map(lambda x: x * x)`를 하면 `[1, 4, 9, 16]`

**원문 코드:**

```python
nRdd = spark.sparkContext.parallelize([1, 2, 3, 4])
squared = nRdd.map(lambda x: x * x)

print (squared)
```

출력: `PythonRDD[62] at RDD at PythonRDD.scala:53` (내용이 아니라 이름만 나온다)

```python
print (squared.collect())
```

출력: `[1, 4, 9, 16]`

`map`은 "이렇게 바꿀 것이다"라고 적어만 두고 실제 계산은 미룬다(원문 표현으로 lazy 연산). `collect()`, `take()`, `count()`, `reduce()` 같은 함수를 부를 때 비로소 계산한다. 그래서 `map`은 변환(transformation), `collect` 등은 연산(action)이라고 부른다.

| 찾는 것 | 코드 검색 | 한국어 검색 |
|---|---|---|
| map으로 제곱 | `squared = nRdd.map(lambda x: x * x)` | `map()을 사용해서 각 요소를` |
| 변환·연산 함수 표 | (표라서 코드 없음) | `lazy연산` |

### 개념 3: 문자열을 나누고 숫자로 바꾸기 (wk13 과제의 핵심)

**뜻:** 과제의 데이터는 `"1, 2"`처럼 **숫자 두 개가 문자열 하나로 붙어** 있다. 계산하려면 두 단계를 거친다.

1. 쉼표로 나눈다: `"35, 2".split(",")` → `['35', ' 2']` (아직 문자다)
2. 정수로 바꾼다: `int('35')` → `35`, `int(' 2')` → `2` (앞의 빈칸은 `int`가 알아서 무시한다)

바꾸지 않고 더하면 `'35'+'2'`는 `'352'`가 된다. 문자끼리는 이어 붙기 때문이다.

**원문 코드** (파일에서 읽은 `myRdd4`의 내용은 `['35, 2', '40, 27', '12, 38', ...]`이다):

```python
myRdd4.map(lambda x: x.split(","))\
    .map(lambda x: int(x[0])+int(x[1]))\
    .collect()
```

출력: `[37, 67, 50, ...]`

단계마다 원소가 어떻게 바뀌는지 보면:

| 단계 | 코드 | 첫 번째 원소 | 두 번째 원소 |
|---|---|---|---|
| 처음 | `myRdd4` | `'35, 2'` | `'40, 27'` |
| 나누기 | `.map(lambda x: x.split(","))` | `['35', ' 2']` | `['40', ' 27']` |
| 숫자로 바꿔 더하기 | `.map(lambda x: int(x[0])+int(x[1]))` | `37` | `67` |
| 꺼내기 | `.collect()` | `[37, 67, ...]` 리스트 전체 | |

`x[0]`은 나눈 것의 첫 번째(가로), `x[1]`은 두 번째(세로)다. 과제는 `+`를 `*`로 바꿔 면적을 구했다.

이렇게 `map`을 여러 개 이어 붙이고 끝에 `collect()`를 다는 것을 파이프라인(pipeline)이라고 한다. 줄 끝의 `\`는 다음 줄로 이어진다는 표시다.

| 찾는 것 | 코드 검색 | 한국어 검색 |
|---|---|---|
| 나누고 숫자로 바꿔 계산 | `myRdd4.map(lambda x: x.split(","))\` | `이들을 더해보자` |
| 파이프라인 | `wordsLength = wordsRdd\` | `연이어 적용` |

### 개념 4: `map`에 직접 만든 함수 넣기

**뜻:** `lambda`에는 식 한 줄만 쓸 수 있다. `if`, `else`로 여러 줄이 필요한 판정은 `def`로 함수를 만들고, `map(함수이름)`처럼 **괄호 없이 이름만** 넣는다.

**원문 코드:**

```python
def mySplit(x):
    return x.split()

sentences2=myRdd2.map(mySplit)
sentences2.count()
```

과제에서는 이 방법으로 판정 함수를 만들었다(wk13 과제에 쓴 코드).

```python
def judge(area):
    if area >= 30:
        return (area, "30이상")
    else:
        return (area, "30미만")
```

`return (area, "30이상")`처럼 괄호로 두 값을 묶어 돌려주면 원소 하나가 `(면적, 판정)` 쌍이 된다. 꺼낸 뒤에는 `i[0]`이 면적, `i[1]`이 판정이다.

| 찾는 것 | 코드 검색 | 한국어 검색 |
|---|---|---|
| map에 함수 넣기 | `def mySplit(x):` | `사용자 함수를 이용해서 단어 분리` |

### 개념 5: `filter` (조건에 맞는 것만 남기기)

**뜻:** `filter(함수)`는 함수의 결과가 참인 원소만 남긴다. `map`은 개수가 그대로지만 `filter`는 개수가 줄어든다.

**숫자 예:** `[2, 12, 30, 56, 90]`에 `filter(lambda x: x >= 30)`을 하면 `[30, 56, 90]`

**원문 코드** (`myRdd2`는 글이 한 줄씩 들어 있는 RDD다):

```python
myRdd_spark=myRdd2.filter(lambda line: "Spark" in line)
print ("How many lines having 'Spark': ", myRdd_spark.count())
```

`"Spark" in line`은 그 줄에 "Spark"라는 글자가 들어 있으면 참이다. 숫자라면 `lambda x: x >= 30`처럼 비교식을 쓴다. `.count()`는 원소의 개수를 센다.

| 찾는 것 | 코드 검색 | 한국어 검색 |
|---|---|---|
| filter와 count | `myRdd_spark=myRdd2.filter(lambda line: "Spark" in line)` | `조건에 맞는 문장만 분리` |

### 개념 6: `reduce`와 통계 함수 (전체를 값 하나로 줄이기)

**뜻:** `reduce(함수)`는 원소를 두 개씩 합쳐 나가서 **값 하나**로 줄인다. reduce는 "줄이다"다.

**숫자 예:** `[1, 2, 3, 4]`에 `reduce(lambda subtotal, x: subtotal + x)`를 하면

| 차례 | `subtotal` (지금까지의 합) | `x` (새 원소) | 결과 |
|---|---|---|---|
| 1 | 1 | 2 | 3 |
| 2 | 3 | 3 | 6 |
| 3 | 6 | 4 | 10 |

**원문 코드:**

```python
myRdd100 = spark.sparkContext.parallelize(range(1,101))
```

```python
myRdd100.reduce(lambda subtotal, x: subtotal + x)
```

출력: `5050`

`subtotal`은 "중간 합계"라는 뜻의 변수 이름일 뿐이라 `lambda x, y: x + y`로 써도 같다.

합계, 최솟값, 개수처럼 자주 쓰는 것은 함수가 따로 있다.

```python
print ("sum: ", myRdd100.sum())
print ("min: ", myRdd100.min())
print ("max: ", myRdd100.max())
print ("count: ", myRdd100.count())
print ("standard deviation:", myRdd100.stdev())
print ("variance: ", myRdd100.variance())
```

`stdev`는 standard deviation(표준편차), `variance`는 분산이다. 평균은 `.mean()`이다.

| 찾는 것 | 코드 검색 | 한국어 검색 |
|---|---|---|
| reduce로 합계 | `myRdd100.reduce(lambda subtotal, x: subtotal + x)` | `입력 데이터를 하나씩 서로 더해서` |
| sum, min, max, count | `print ("sum: ", myRdd100.sum())` | `단순 통계 기능` |

---

## 문제 5 (wk13형 + filter, reduce)

`practice.ipynb`의 맨 아래에 이어서 푼다. 문제 4에서 만든 `spark`를 그대로 쓴다.

다음은 상품의 가격(원)과 판매 수량이다.

```
1200, 3
500, 10
3000, 2
800, 5
2500, 4
150, 20
```

1. 위 여섯 줄을 한 줄씩 문자열로 Python list에 넣고, 이 list로 RDD `myRdd`를 만든다. RDD의 내용을 전부 출력한다.
2. `map`을 이어 붙인 파이프라인으로 상품마다 매출(가격 × 수량)을 구하고, 매출이 5000 이상이면 "5000이상", 5000 미만이면 "5000미만"으로 판정한다. 상품마다 매출과 판정 결과를 출력한다.
3. 매출이 5000 이상인 상품이 몇 개인지 출력한다.
4. 전체 매출의 합계를 `reduce`로 구해 출력한다.

**답하는 방법:** 1부의 `.master("local[*]")`도 고친 뒤, Kernel → Restart & Run All로 모든 셀을 실행하고 저장하고 터미널에 "확인해줘"라고 하면 된다.


---

<!-- 2026-12-10 00:11 -->

문제 4 고친 답안 확인 (00:10 저장본): `.master("local[*]")\` 뒤에 빈칸이 있어 SyntaxError(unexpected character after line continuation character). `\`는 줄의 맨 마지막 글자여야 한다. 빈칸을 지우고 Restart & Run All, `spark.conf.get('spark.master')` 확인이 남음.


---

<!-- 2026-12-10 00:14 -->

문제 4 고친 답안 재확인 (00:13 저장본): 정답. `spark.conf.get('spark.master')`가 `'local[*]'`. 4단계 완료.


---

<!-- 2026-12-10 11:49 -->

# 시험 당일 압축: 문제 5 정답 → 키별 집계 → DataFrame label/features

지금 11시 50분, 시험은 15시다. 모의시험은 빼고 남은 두 단계를 끝내는 것을 목표로 한다. 이 파일 하나에 끝까지 다 적었으니 기다리지 말고 순서대로 내려가면 된다.

| 순서 | 내용 | 목표 시각 |
|---|---|---|
| 1부 | 문제 5 정답 확인하고 고치기 | ~12:10 |
| 2부 | 키별 집계 (문제 6) | ~13:00 |
| 3부 | wk14형 DataFrame label/features (문제 7) | ~13:50 |
| 마무리 | "마무리"라고 말하기 → 고친 원문을 GitHub에 올림 | 14:00 |

원문의 `pandas_ta_classic` 수정은 아직 GitHub에 올라가 있지 않다. 시험 때 GitHub로 원문을 보므로 **나가기 전에 꼭 "마무리"라고 말해야** 올라간다.

---

## 1부. 문제 5 정답

### 정답 코드

```python
myList = ["1200, 3", "500, 10", "3000, 2", "800, 5", "2500, 4", "150, 20"]
myRdd = spark.sparkContext.parallelize(myList)
myRdd.collect()
```

```python
def judge(money):
    if money >= 5000:
        return (money, "5000이상")
    else:
        return (money, "5000미만")

salesRdd = myRdd\
    .map(lambda x: x.split(","))\
    .map(lambda x: int(x[0]) * int(x[1]))

result = salesRdd.map(judge).collect()
for i in result:
    print("매출: {}, 판정: {}".format(i[0], i[1]))
```

```python
salesRdd.filter(lambda x: x >= 5000).count()
```

```python
salesRdd.reduce(lambda subtotal, x: subtotal + x)
```

| 부분 | 나와야 하는 값 |
|---|---|
| 매출 | 3600, 5000, 6000, 4000, 10000, 3000 |
| 판정 | 미만, 이상, 이상, 미만, 이상, 미만 |
| 5000 이상 개수 | 3 |
| 합계 | 31600 |

### 채점

| 부분 | 제출한 코드 | 판정 |
|---|---|---|
| (1) RDD 만들기, `collect()` | 맞음 | ○ |
| (2) 매출 계산 | `myRdd.map(...split...).map(...int...).collect()` | △ 계산은 맞는데 결과를 변수에 담지 않아 버려졌다 (①) |
| (2) `judge` 함수 | 맞음 | ○ |
| (2) 판정 | `ret=myRdd.map(lambda x : judge(x))`, `ret` | ✗ 매출이 아니라 원래 문자열에 판정을 했고(①), `collect()`가 없어 내용이 안 나온다 (②) |
| (3) 개수 | 비어 있음 | ✗ |
| (4) 합계 | `myRdd.sum()` | ✗ 문자열을 더하려 해서 에러(①), `reduce`도 아님 |

### ① RDD는 바뀌지 않는다. 결과를 변수에 담아 이어 가야 한다

`myRdd.map(...)`을 해도 **`myRdd` 자체는 그대로** `'1200, 3'` 같은 문자열이다. `map`은 새 RDD를 돌려줄 뿐이다. 그래서 매출을 계산한 결과를 `salesRdd`라는 변수에 담고, 그 뒤 판정·개수·합계는 전부 `salesRdd`에서 시작해야 한다.

| 변수 | 안에 든 것 |
|---|---|
| `myRdd` | `'1200, 3'`, `'500, 10'`, ... (문자열, 끝까지 그대로) |
| `salesRdd` | `3600`, `5000`, `6000`, ... (숫자) |

제출한 코드는 판정과 합계를 `myRdd`에 했다. `judge('1200, 3')`은 문자열과 5000을 비교하게 되고, `myRdd.sum()`은 문자열을 더하게 된다. 에러 문구의 마지막 줄 `TypeError: unsupported operand type(s) for +: 'int' and 'str'`이 "숫자와 문자를 더하려 했다"는 뜻이다. Spark 에러는 길지만 **맨 아래쪽의 `TypeError` 같은 Python 에러 줄**만 찾아 읽으면 된다.

`map(lambda x : judge(x))`는 `map(judge)`와 같다. 틀린 것은 아니다.

### ② `collect()`를 붙여야 내용이 나온다

`ret`만 쓰면 `PythonRDD[14] at RDD at ...`라는 이름만 나온다. `map`은 계산을 미루기 때문에 이때는 에러도 나지 않는다. `ret.collect()`를 해야 실제로 계산하고, 틀린 것도 그때 드러난다.

**고칠 것:** 위 정답 코드를 보고 문제 5의 셀을 고친다. 2부 문제 6을 풀고 "확인해줘"라고 할 때 같이 확인한다.

---

## 2부. 키별 집계 (원문 `ds3_spark_rdd.ipynb`)

"지점별 매출 합계", "과목별 평균", "단어별 빈도"처럼 **무엇별로 묶어서** 계산하는 문제다. 원소를 `(키, 값)` 쌍으로 만든 다음 `...ByKey` 함수를 쓴다. 이렇게 쌍으로 된 RDD를 Paired RDD라고 한다.

### 개념 1: `reduceByKey` (키별 합계)

**뜻:** 같은 키끼리 모아서 값들을 `reduce`한다. `reduce`가 전체를 값 하나로 줄였다면, `reduceByKey`는 **키마다 값 하나**로 줄인다.

**숫자 예:** `("Seoul",1), ("Busan",1), ("Seoul",1)`에 `reduceByKey(lambda x,y:x+y)`를 하면 `("Seoul",2), ("Busan",1)`

**원문 코드:**

```python
_list=[["Seoul",1],["Seoul",1],["Seoul",1],["Busan",1],["Busan",1],["Busan",1],
           ["Seoul",1],["Busan",1],["Bundang",1],["Bundang",1],["Bundang",1],
           ["Seoul",1],["Seoul",1],["Busan",1],["Busan",1],["Seoul",1]]
```

```python
_testRdd=spark.sparkContext.parallelize(_list)
```

```python
_testRdd.reduceByKey(lambda x,y:x+y).collect()
```

출력: `[('Busan', 6), ('Seoul', 7), ('Bundang', 3)]`

`lambda x,y:x+y`의 `x`, `y`는 **같은 키를 가진 값 두 개**다. 키는 Spark가 알아서 맞춰 준다.

| 찾는 것 | 코드 검색 | 한국어 검색 |
|---|---|---|
| 키별 합계 | `_testRdd.reduceByKey(lambda x,y:x+y).collect()` | `groupByKey, reduceByKey, mapValues` |

### 개념 2: 문자열에서 (키, 값)을 만들어 합계 구하기

**뜻:** 데이터가 `"'김하나','English', 100"`처럼 문자열이면, 쉼표로 나눈 뒤 **필요한 두 칸만 골라 `(키, 값)` 쌍**으로 만든다. 이름별 합계면 키가 이름(`x[0]`), 과목별 합계면 키가 과목(`x[1]`)이다.

**원문 코드:**

```python
marks=[
    "'김하나','English', 100",
    "'김하나','Math', 80",
    "'임하나','English', 70",
    "'임하나','Math', 100",
    "'김갑돌','English', 82.3",
    "'김갑돌','Math', 98.5"
]
```

```python
_marksRdd=spark.sparkContext.parallelize(marks)
```

```python
# marks by name
_marksbyname=_marksRdd\
    .map(lambda x:x.split(','))\
    .map(lambda x: (x[0],float(x[2])))\
    .reduceByKey(lambda x,y:x+y)\
    .collect()
```

```python
for i in _marksbyname:
  print (i[0],i[1])
```

출력: `'김하나' 180.0`, `'임하나' 170.0`, `'김갑돌' 180.8`

| 단계 | 코드 | 첫 번째 원소 |
|---|---|---|
| 처음 | `_marksRdd` | `"'김하나','English', 100"` |
| 나누기 | `.map(lambda x:x.split(','))` | `["'김하나'", "'English'", ' 100']` |
| (키, 값) 만들기 | `.map(lambda x: (x[0],float(x[2])))` | `("'김하나'", 100.0)` |
| 키별 합계 | `.reduceByKey(lambda x,y:x+y)` | `("'김하나'", 180.0)` |

`float`는 소수가 있는 숫자로 바꾼다. 정수만 있으면 `int`를 써도 된다. 과목별로 바꾸려면 `x[0]`을 `x[1]`로만 바꾼다.

| 찾는 것 | 코드 검색 | 한국어 검색 |
|---|---|---|
| 이름별 합계 | `_marksbyname=_marksRdd\` | `문제 S-3: 성적 합계 및 평균` |

### 개념 3: `combineByKey` (키별 평균)

**뜻:** 평균은 합계 ÷ 개수다. 그래서 키마다 **(합계, 개수)** 를 같이 모은 다음 나눈다. `combineByKey`는 함수 세 개를 받는다.

**숫자 예:** 김하나의 점수가 100, 80이면

| 차례 | 하는 일 | 함수 | 결과 |
|---|---|---|---|
| 첫 값 100을 만남 | (값, 1)로 시작 | `lambda x: (x, 1)` | `(100, 1)` |
| 다음 값 80을 만남 | 합계에 더하고 개수 +1 | `lambda acc, value: (acc[0]+value, acc[1]+1)` | `(180, 2)` |
| 여러 조각을 합칠 때 | 합계끼리, 개수끼리 더함 | `lambda acc1, acc2: (acc1[0]+acc2[0], acc1[1]+acc2[1])` | `(180, 2)` |

`acc`는 accumulator(누적값)의 약자다. `acc[0]`이 지금까지의 합계, `acc[1]`이 지금까지의 개수다.

**원문 코드:**

```python
# marks by name
_marksbyname2=_marksRdd\
    .map(lambda x:x.split(','))\
    .map(lambda x: (x[0],float(x[2])))
```

```python
# sum, counts by name
sum_counts = _marksbyname2.combineByKey(
    (lambda x: (x, 1)), # the initial value, with value x and count 1
    (lambda acc, value: (acc[0]+value, acc[1]+1)), # how to combine a pair value with the accumulator: sum value, and increment count
    (lambda acc1, acc2: (acc1[0]+acc2[0], acc1[1]+acc2[1])) # combine accumulators
)
```

`sum_counts.collect()`의 내용: `('김하나', (180.0, 2))`, `('임하나', (170.0, 2))`, `('김갑돌', (180.8, 2))`

```python
# average
averageByKey = sum_counts\
    .map(lambda x: (x[0],x[1][0]/x[1][1]))\
    .collect()
```

원소 `x`가 `('김하나', (180.0, 2))`이므로 `x[0]`은 이름, `x[1][0]`은 합계 180.0, `x[1][1]`은 개수 2다. 그래서 `x[1][0]/x[1][1]`이 평균 90.0이다.

`combineByKey` 세 줄은 외우지 말고 **원문에서 그대로 복사**한다. 바꿀 것은 앞의 `(키, 값)`을 만드는 `map`뿐이다.

| 찾는 것 | 코드 검색 | 한국어 검색 |
|---|---|---|
| 키별 (합계, 개수) | `sum_counts = _marksbyname2.combineByKey(` | `문제 3-3` (2번 나온다. 두 번째) |
| 키별 평균 | `averageByKey = sum_counts\` | `문제 3-4` (2번 나온다. 두 번째) |

### 개념 4: 단어 빈도 (`flatMap` → `(단어, 1)` → `reduceByKey`)

**뜻:** 문장들에서 단어가 몇 번씩 나오는지 센다. 문장을 단어로 쪼개고, 단어마다 `(단어, 1)`을 만든 뒤, 단어별로 1을 더한다.

`flatMap`은 `map`처럼 함수를 적용한 다음, 결과로 나온 **리스트들을 풀어서 하나로 이어 붙인다.** flat은 "평평하게"다.

| | `["a b", "c d"]`에 `lambda x: x.split()`을 적용하면 |
|---|---|
| `map` | `[['a', 'b'], ['c', 'd']]` (문장마다 리스트, 원소 2개) |
| `flatMap` | `['a', 'b', 'c', 'd']` (단어가 한 줄로, 원소 4개) |

**원문 코드** (`myRdd2`는 글이 한 줄씩 들어 있는 RDD다):

```python
myRdd2\
    .flatMap(lambda x:x.split())\
    .map(lambda x:(x,1))\
    .reduceByKey(lambda x,y:x+y)\
    .take(10)
```

출력: `[('Wikipedia', 1), ('Apache', 6), ('Spark', 7), ...]`

키(단어) 순서로 정렬하려면 `.sortByKey(True)`를 `reduceByKey` 뒤에 붙인다. `True`는 오름차순(가나다, abc 순), `False`는 내림차순이다.

같은 일을 `.groupByKey().mapValues(sum)`으로도 할 수 있다. `groupByKey`는 같은 키의 값들을 한 묶음으로 모으고, `mapValues(sum)`은 값 쪽에만 `sum`을 적용한다. 원문은 `reduceByKey` 쪽을 권한다.

| 찾는 것 | 코드 검색 | 한국어 검색 |
|---|---|---|
| 단어 빈도 (reduceByKey) | `.reduceByKey(lambda x,y:x+y)\` | `키별로 빈도를 합산하기 때문에` |
| 단어 빈도 (groupByKey, 정렬) | `wc=myRdd2\` | `단어빈도 예제` |
| flatMap과 map의 차이 | `.flatMap(lambda x:x.split())\` | `flatMap vs map` |

### 문제 6 (키별 집계)

`practice.ipynb`의 맨 아래에 이어서 푼다.

다음은 지점, 상품, 매출이다.

```
강남,커피,4500
강남,케이크,6000
홍대,커피,4000
홍대,케이크,5500
강남,커피,5000
잠실,커피,4800
홍대,커피,4200
```

1. 위 일곱 줄을 한 줄씩 문자열로 list에 넣어 RDD `salesRdd2`를 만든다.
2. 지점별 매출 합계를 구해 출력한다.
3. 상품별 매출 합계를 구해 출력한다.
4. 지점별 매출 평균을 구해 출력한다.
5. 아래 세 문장으로 RDD를 만들고, 단어별 빈도를 구해 단어 순서(오름차순)로 정렬해 출력한다.

```
spark is fast
spark is fun
python is fun
```

풀고 나면 저장하고 "확인해줘"라고 한다. 시간이 없으면 확인을 기다리지 말고 바로 3부로 간다.

---

## 3부. wk14형: DataFrame, label과 features (원문 `ds6_spark_tran.ipynb`)

wk14 과제는 "문장 데이터를 DataFrame으로 만들고, 불용어를 처리하고, 단어 빈도 벡터로 만들어 label, features 컬럼을 출력하라"였다.

**큰 그림:** 기계학습은 글자를 그대로 못 읽으므로 문장을 숫자 벡터로 바꿔야 한다. 정답 쪽을 label, 입력 숫자 쪽을 features라고 부른다. 과정은 한 줄로 이어진다.

| 단계 | 도구 | 입력 컬럼 → 출력 컬럼 | `fit()`이 필요한가 |
|---|---|---|---|
| 1. 표 만들기 | `spark.createDataFrame` | | |
| 2. 문장을 단어로 나누기 | `Tokenizer` | `text` → `words` | 아니오, 바로 `transform` |
| 3. 불용어 지우기 | `StopWordsRemover` | `words` → `nostops` | 아니오, 바로 `transform` |
| 4. 단어 빈도 벡터 | `CountVectorizer` | `nostops` → `features` | **예, `fit` 한 다음 `transform`** |
| 5. 출력 | `.select('label', 'features').show(truncate=False)` | | |

규칙은 두 가지다. **앞 단계의 출력 컬럼 이름이 다음 단계의 입력 컬럼 이름**이 되고, **앞 단계가 만든 DataFrame을 다음 단계의 `transform`에 넣는다.**

### 개념 1: DataFrame 만들기

**뜻:** DataFrame은 행과 열이 있는 표다. pandas의 DataFrame과 비슷하지만 Spark 안에 있다. 리스트와 컬럼 이름 리스트를 주면 만들어진다.

**원문 코드:**

```python
df = spark.createDataFrame([
        (0, "a b c d e spark", 1.0),
        (1, "b d", 0.0),
        (2, "spark f g h", 1.0),
        (3, "hadoop mapreduce", 0.0),
        (4, "my dog has flea problems. help please.",0.0)
    ], ["id", "text", "label"])
```

한 행이 괄호 하나 `( , , )`이고, 뒤의 `["id", "text", "label"]`이 컬럼 이름이다. 정답 값이 든 컬럼의 이름을 처음부터 `label`로 지으면 나중에 따로 바꿀 필요가 없다.

| 코드 | 뜻 |
|---|---|
| `df.show()` | 표를 출력한다. 긴 글자는 `...`으로 잘린다 |
| `df.show(truncate=False)` | truncate는 "자르다". 자르지 않고 전부 출력한다 |
| `df.select('label', 'features')` | 고른 컬럼만 남긴다 |

| 찾는 것 | 코드 검색 | 한국어 검색 |
|---|---|---|
| 컬럼 3개짜리 DataFrame | `(0, "a b c d e spark", 1.0),` | `S.5.14 Pipeline` |
| `truncate` 설명 | `myDf.show(truncate=True)` | `컬럼명을 sent로 한다` (바로 아래) |

### 개념 2: `Tokenizer` (문장을 단어로 나누기)

**뜻:** token은 "쪼갠 조각"이다. 문장을 빈칸 기준으로 나눠 단어 배열로 만들고, 전부 소문자로 바꾼다.

**예:** `"I love Spark"` → `[i, love, spark]`

**원문 코드:**

```python
from pyspark.ml.feature import Tokenizer
tokenizer = Tokenizer(inputCol="sent", outputCol="words")
```

```python
tokDf = tokenizer.transform(myDf)
```

| 코드 | 뜻 |
|---|---|
| `pyspark.ml.feature` | ml은 machine learning(기계학습), feature는 특성. 데이터를 기계학습용으로 바꾸는 도구 모음 |
| `inputCol`, `outputCol` | input column(읽을 컬럼), output column(결과를 넣을 새 컬럼) |
| `.transform(myDf)` | `myDf`에 `words` 컬럼이 추가된 새 DataFrame을 돌려준다 |
| `tokDf` | tok은 token, Df는 DataFrame. 변수 이름일 뿐이다 |

원문은 문장 컬럼 이름이 `sent`다. 문제의 컬럼 이름(`text` 등)으로 바꿔 쓴다.

| 찾는 것 | 코드 검색 | 한국어 검색 |
|---|---|---|
| Tokenizer | `tokenizer = Tokenizer(inputCol="sent", outputCol="words")` | `S.5.4 Tokenizer` |

### 개념 3: `StopWordsRemover` (불용어 지우기)

**뜻:** 불용어(stop words)는 i, the, in, is처럼 어디에나 나와서 뜻을 구별하는 데 도움이 안 되는 단어다. 영어 불용어 목록은 기본으로 들어 있다.

**예:** `[i, love, the, sea]` → `[love, sea]`

**원문 코드:**

```python
from pyspark.ml.feature import StopWordsRemover
stop = StopWordsRemover(inputCol="wordsReg", outputCol="nostops")
```

```python
stopDf=stop.transform(reDf)
stopDf.show()
```

원문은 입력 컬럼이 `wordsReg`, 넣는 DataFrame이 `reDf`다. `Tokenizer`를 썼다면 `inputCol="words"`, `stop.transform(tokDf)`로 바꾼다.

**옆 기능, 내 불용어 추가하기** (원문 코드):

```python
stopwords=list()
_stopwords=stop.getStopWords()
for e in _stopwords:
    stopwords.append(e)
```

```python
_mystopwords=[u"나",u"너", u"우리"]
for e in _mystopwords:
    stopwords.append(e)
stop.setStopWords(stopwords)
```

`getStopWords()`로 기본 목록을 가져와 리스트에 담고, 내 단어를 더한 다음 `setStopWords(...)`로 다시 넣는다. **`transform`을 하기 전에** 해야 적용된다.

| 찾는 것 | 코드 검색 | 한국어 검색 |
|---|---|---|
| StopWordsRemover | `stop = StopWordsRemover(inputCol="wordsReg", outputCol="nostops")` | `S.5.6 Stopwords` |
| 내 불용어 추가 | `stop.setStopWords(stopwords)` (2번 나온다. 첫 번째) | `자신의 불용어를 추가해서` |

### 개념 4: `CountVectorizer` (단어 빈도 벡터)

**뜻:** 전체 문장에 나온 단어로 **단어 목록**(vocabulary)을 만들고, 단어마다 0번부터 번호를 붙인다. 그다음 문장마다 "몇 번 단어가 몇 번 나왔는지"를 벡터로 적는다.

**숫자 예:** 단어 목록이 `['great', 'story', 'movie']`(0번, 1번, 2번)이고 문장이 `[great, acting, great, story]`라면 great 2번, story 1번이다. 결과는 이렇게 적힌다.

```
(9,[0,1,8],[2.0,1.0,1.0])
```

| 부분 | 뜻 |
|---|---|
| `9` | 단어 목록의 전체 단어 수 |
| `[0,1,8]` | 이 문장에 나온 단어의 번호 |
| `[2.0,1.0,1.0]` | 그 단어들이 나온 횟수 |

0인 칸은 적지 않고 값이 있는 칸만 적는 방식이라 희소 벡터(sparse vector)라고 부른다.

**원문 코드:**

```python
from pyspark.ml.feature import CountVectorizer
cv = CountVectorizer(inputCol="nostops", outputCol="cv", vocabSize=30, minDF=1.0)
```

```python
cvModel = cv.fit(stopDf)
```

```python
cvDf = cvModel.transform(stopDf)
```

```python
cvModel.vocabulary
```

| 코드 | 뜻 |
|---|---|
| `cv` | CountVectorizer의 약자 |
| `outputCol="cv"` | 원문은 결과 컬럼 이름이 `cv`다. 문제가 `features`를 요구하면 **`outputCol="features"`** 로 바꾼다 |
| `vocabSize=30` | vocab은 vocabulary. 단어 목록의 최대 크기. 빼도 된다 |
| `minDF=1.0` | DF는 document frequency(그 단어가 나온 문장 수). 최소 1개 문장에 나온 단어만 쓴다. 빼도 된다 |
| `cv.fit(stopDf)` | 전체 문장을 훑어 **단어 목록을 만든다.** 결과가 `cvModel` |
| `cvModel.transform(stopDf)` | 그 단어 목록으로 문장마다 빈도를 센다 |
| `cvModel.vocabulary` | 만들어진 단어 목록. 순서가 곧 번호다 |

`Tokenizer`와 달리 **`fit`을 먼저 하고, `fit`의 결과(`cvModel`)로 `transform`** 한다. 전체 문장을 다 봐야 단어 목록을 만들 수 있기 때문이다. `cv.transform(...)`이라고 쓰면 에러가 난다.

| 찾는 것 | 코드 검색 | 한국어 검색 |
|---|---|---|
| CountVectorizer | `cv = CountVectorizer(inputCol="nostops", outputCol="cv", vocabSize=30, minDF=1.0)` | `Spark CountVectorizer` |
| 단어 목록 | `cvModel.vocabulary` | `단어 목록을 출력할 수 있다` |

### 개념 5: TF-IDF (옆 기능)

**뜻:** TF는 term frequency(단어 빈도), IDF는 inverse document frequency(역문서 빈도)의 약자다. 단어 빈도에 "그 단어가 얼마나 드문가"를 곱한 값이다. 모든 문장에 나오는 흔한 단어는 값이 낮아지고, 한 문장에만 나오는 단어는 값이 높아진다.

**숫자 예:** 문장 4개 중 "movie"가 2개 문장에, "acting"이 1개 문장에 나오면, 둘 다 한 번씩 나왔어도 acting의 값(약 0.92)이 movie의 값(약 0.51)보다 크다.

**원문 코드:**

```python
from pyspark.ml.feature import HashingTF, IDF

# hashTF = HashingTF(inputCol="nostops", outputCol="hash", numFeatures=32) #  mapping indices insufficient
hashTF = HashingTF(inputCol="nostops", outputCol="hash")
```

```python
hashDf = hashTF.transform(stopDf)
```

```python
idf = IDF(inputCol="hash", outputCol="idf")
```

```python
idfModel = idf.fit(hashDf)
```

```python
idfDf = idfModel.transform(hashDf)
```

| 코드 | 뜻 |
|---|---|
| `HashingTF` | 단어 빈도 벡터를 만든다. `CountVectorizer`와 역할이 같지만 단어 목록을 만들지 않아서 **`fit` 없이 바로 `transform`** |
| `IDF` | 위 결과에 드문 정도를 곱한다. 전체를 봐야 하므로 **`fit` 한 다음 `transform`** |

`fit`이 필요한지 정리하면:

| 바로 `transform` | `fit` 한 다음 `transform` |
|---|---|
| `Tokenizer`, `StopWordsRemover`, `HashingTF` | `CountVectorizer`, `IDF` |

| 찾는 것 | 코드 검색 | 한국어 검색 |
|---|---|---|
| HashingTF | `hashTF = HashingTF(inputCol="nostops", outputCol="hash")` (2번 나온다. 주석이 아닌 줄) | `Spark를 사용한 TF-IDF` |
| IDF | `idf = IDF(inputCol="hash", outputCol="idf")` (2번 나온다. 첫 번째) | `IDF는 estimator이다` |

### 문제 7 (wk14형)

`practice.ipynb`의 맨 아래에 이어서 푼다.

```python
data = [
    (0, "The movie was really great and fun", 1),
    (1, "I did not like the movie at all", 0),
    (2, "Great acting and a great story", 1),
    (3, "The story was boring and slow", 0)
]
```

이 데이터는 id, 영화 리뷰, 긍부정(1 긍정, 0 부정)이다.

1. 컬럼 이름이 `id`, `review`, `label`인 DataFrame `df`를 만들고, 글자가 잘리지 않게 출력한다.
2. `review`를 단어로 나눠 `words` 컬럼을 만든다.
3. `words`에서 불용어를 지워 `nostops` 컬럼을 만들고, `words`와 `nostops`를 잘리지 않게 출력한다.
4. `nostops`로 단어 빈도 벡터를 만들어 `features` 컬럼에 넣고, 단어 목록을 출력한다.
5. `label`, `features` 컬럼만 잘리지 않게 출력한다.
6. `nostops`로 TF-IDF를 구해 `tfidf` 컬럼에 넣고, `label`, `tfidf` 컬럼만 잘리지 않게 출력한다.

풀고 나면 Kernel → Restart & Run All로 전부 실행하고 저장한 뒤 "확인해줘"라고 한다.


---

<!-- 2026-12-10 11:54 문제 5 고친 답안 확인: 전부 정답 (salesRdd, 판정 6줄, count 3, reduce 31600) -->


---

<!-- 2026-12-10 12:17 -->

# 시험 당일 압축: 문제 6 채점 → DataFrame label/features

지금 12시 16분, 시험은 15시다. 문제 5는 확인이 끝났다.

| 순서 | 내용 | 목표 시각 |
|---|---|---|
| 1부 | 문제 6에서 틀린 두 곳 고치기 | ~12:30 |
| 2부 | wk14형 DataFrame label/features (문제 7) | ~13:40 |
| 마무리 | "마무리"라고 말하기 → 고친 원문을 GitHub에 올림 | 14:00 |

원문의 `pandas_ta_classic` 수정은 아직 GitHub에 올라가 있지 않다. 시험 때 GitHub로 원문을 보므로 **나가기 전에 꼭 "마무리"라고 말해야** 올라간다.

---

## 1부. 문제 6 채점

### 채점

| 항목 | 결과 | 내용 |
|---|---|---|
| (1) `salesRdd2` 만들기 | 맞음 | |
| (2) 지점별 합계 | 맞음 | 강남 15500, 홍대 13700, 잠실 4800 |
| (3) 상품별 합계 | 맞음 | 커피 22500, 케이크 11500 |
| (4) 지점별 평균 | **틀림** | `AttributeError: 'list' object has no attribute 'combineByKey'` |
| (5) 단어 빈도 | **빠짐** | 빈도는 맞지만 단어 순서로 정렬하지 않았다 |

### 정답 코드 (틀린 (4), (5))

```python
# (4) 지점별 평균
# (지점, 금액) 쌍까지만 만든다. reduceByKey도 collect도 붙이지 않는다
salesbyname2 = salesRdd2\
    .map(lambda x: x.split(','))\
    .map(lambda x: (x[0], int(x[2])))

# 지점마다 (합계, 개수)
sum_counts = salesbyname2.combineByKey(
    (lambda x: (x, 1)),
    (lambda acc, value: (acc[0]+value, acc[1]+1)),
    (lambda acc1, acc2: (acc1[0]+acc2[0], acc1[1]+acc2[1]))
)

# 합계 ÷ 개수
averageByKey = sum_counts\
    .map(lambda x: (x[0], x[1][0]/x[1][1]))\
    .collect()

for i in averageByKey:
    print(i[0], i[1])
```

결과(줄 순서는 달라도 된다):

```
홍대 4566.666666666667
잠실 4800.0
강남 5166.666666666667
```

```python
# (5) 단어 빈도, 단어 순서로 정렬
senRdd\
    .flatMap(lambda x: x.split())\
    .map(lambda x: (x, 1))\
    .reduceByKey(lambda x, y: x+y)\
    .sortByKey(True)\
    .collect()
```

결과: `[('fast', 1), ('fun', 2), ('is', 3), ('python', 1), ('spark', 2)]`

### ① `collect()`를 붙이면 RDD가 아니라 list가 된다

`collect()`는 RDD의 내용을 꺼내 **Python list**로 돌려준다. list에는 `map`, `reduceByKey`, `combineByKey` 같은 RDD 기능이 없다. 그래서 `salesbyname.combineByKey(...)`에서 `'list' object has no attribute 'combineByKey'`가 났다.

| 코드 | `salesbyname`에 담기는 것 | 이어서 RDD 기능을 쓸 수 있나 |
|---|---|---|
| `... .reduceByKey(...).collect()` | list `[('홍대', 13700), ...]` | 없다 |
| `... .map(lambda x: (x[0], int(x[2])))` | RDD | 있다 |

**`collect()`는 맨 마지막에, 화면에 보거나 `for`로 돌릴 때만** 붙인다. 뒤에 계산을 더 이어 갈 것은 `collect()` 없이 변수에 담는다.

### ② 평균은 합계를 내기 전의 (지점, 금액)에서 시작한다

`salesbyname`은 이미 `reduceByKey`로 합친 결과라서 지점마다 한 줄뿐이다. 여기서 평균을 내면 개수가 전부 1이 되어 합계가 그대로 나온다.

| 시작하는 데이터 | 강남의 값들 | (합계, 개수) | 평균 |
|---|---|---|---|
| 합치기 전 `(지점, 금액)` | 4500, 6000, 5000 | (15500, 3) | 5166.67 (맞음) |
| 합친 뒤 `(지점, 합계)` | 15500 | (15500, 1) | 15500 (틀림) |

원문도 합계용(`_marksbyname`, `reduceByKey`까지)과 평균용(`_marksbyname2`, `map`까지만)을 따로 만든다. 평균용은 `map` 두 줄에서 멈춘다.

마지막에 `averageByKey`를 출력하는 줄도 있어야 한다. 변수에 담기만 하면 화면에 아무것도 안 나온다.

| 찾는 것 | 코드 검색 | 한국어 검색 |
|---|---|---|
| 평균용 (키, 값) | `_marksbyname2=_marksRdd\` | `문제 3-3` (2번 나온다. 두 번째) |
| 키별 (합계, 개수) | `sum_counts = _marksbyname2.combineByKey(` | `문제 3-3` (2번 나온다. 두 번째) |
| 키별 평균 | `averageByKey = sum_counts\` | `문제 3-4` (2번 나온다. 두 번째) |

### ③ 정렬은 `sortByKey(True)` 한 줄

`sortByKey`는 키(여기서는 단어) 순서로 줄을 세운다. `True`는 오름차순(a → z), `False`는 내림차순이다. `reduceByKey` 다음, `collect()` 앞에 넣는다.

| 찾는 것 | 코드 검색 | 한국어 검색 |
|---|---|---|
| 키 순서로 정렬 | `.sortByKey(True)\` (2번 나온다. 어느 것이든 같다) | `단어빈도 예제` |

고친 뒤 "확인해줘"라고 하면 확인한다. 시간이 없으면 바로 2부로 내려가도 된다.

---

## 2부. wk14형: DataFrame, label과 features (원문 `ds6_spark_tran.ipynb`)

wk14 과제는 "문장 데이터를 DataFrame으로 만들고, 불용어를 처리하고, 단어 빈도 벡터로 만들어 label, features 컬럼을 출력하라"였다.

**큰 그림:** 기계학습은 글자를 그대로 못 읽으므로 문장을 숫자 벡터로 바꿔야 한다. 정답 쪽을 label, 입력 숫자 쪽을 features라고 부른다. 과정은 한 줄로 이어진다.

| 단계 | 도구 | 입력 컬럼 → 출력 컬럼 | `fit()`이 필요한가 |
|---|---|---|---|
| 1. 표 만들기 | `spark.createDataFrame` | | |
| 2. 문장을 단어로 나누기 | `Tokenizer` | `text` → `words` | 아니오, 바로 `transform` |
| 3. 불용어 지우기 | `StopWordsRemover` | `words` → `nostops` | 아니오, 바로 `transform` |
| 4. 단어 빈도 벡터 | `CountVectorizer` | `nostops` → `features` | **예, `fit` 한 다음 `transform`** |
| 5. 출력 | `.select('label', 'features').show(truncate=False)` | | |

규칙은 두 가지다. **앞 단계의 출력 컬럼 이름이 다음 단계의 입력 컬럼 이름**이 되고, **앞 단계가 만든 DataFrame을 다음 단계의 `transform`에 넣는다.**

### 개념 1: DataFrame 만들기

**뜻:** DataFrame은 행과 열이 있는 표다. pandas의 DataFrame과 비슷하지만 Spark 안에 있다. 리스트와 컬럼 이름 리스트를 주면 만들어진다.

**원문 코드:**

```python
df = spark.createDataFrame([
        (0, "a b c d e spark", 1.0),
        (1, "b d", 0.0),
        (2, "spark f g h", 1.0),
        (3, "hadoop mapreduce", 0.0),
        (4, "my dog has flea problems. help please.",0.0)
    ], ["id", "text", "label"])
```

한 행이 괄호 하나 `( , , )`이고, 뒤의 `["id", "text", "label"]`이 컬럼 이름이다. 정답 값이 든 컬럼의 이름을 처음부터 `label`로 지으면 나중에 따로 바꿀 필요가 없다.

| 코드 | 뜻 |
|---|---|
| `df.show()` | 표를 출력한다. 긴 글자는 `...`으로 잘린다 |
| `df.show(truncate=False)` | truncate는 "자르다". 자르지 않고 전부 출력한다 |
| `df.select('label', 'features')` | 고른 컬럼만 남긴다 |

| 찾는 것 | 코드 검색 | 한국어 검색 |
|---|---|---|
| 컬럼 3개짜리 DataFrame | `(0, "a b c d e spark", 1.0),` | `S.5.14 Pipeline` |
| `truncate` 설명 | `myDf.show(truncate=True)` | `컬럼명을 sent로 한다` (바로 아래) |

### 개념 2: `Tokenizer` (문장을 단어로 나누기)

**뜻:** token은 "쪼갠 조각"이다. 문장을 빈칸 기준으로 나눠 단어 배열로 만들고, 전부 소문자로 바꾼다.

**예:** `"I love Spark"` → `[i, love, spark]`

**원문 코드:**

```python
from pyspark.ml.feature import Tokenizer
tokenizer = Tokenizer(inputCol="sent", outputCol="words")
```

```python
tokDf = tokenizer.transform(myDf)
```

| 코드 | 뜻 |
|---|---|
| `pyspark.ml.feature` | ml은 machine learning(기계학습), feature는 특성. 데이터를 기계학습용으로 바꾸는 도구 모음 |
| `inputCol`, `outputCol` | input column(읽을 컬럼), output column(결과를 넣을 새 컬럼) |
| `.transform(myDf)` | `myDf`에 `words` 컬럼이 추가된 새 DataFrame을 돌려준다 |
| `tokDf` | tok은 token, Df는 DataFrame. 변수 이름일 뿐이다 |

원문은 문장 컬럼 이름이 `sent`다. 문제의 컬럼 이름(`text` 등)으로 바꿔 쓴다.

| 찾는 것 | 코드 검색 | 한국어 검색 |
|---|---|---|
| Tokenizer | `tokenizer = Tokenizer(inputCol="sent", outputCol="words")` | `S.5.4 Tokenizer` |

### 개념 3: `StopWordsRemover` (불용어 지우기)

**뜻:** 불용어(stop words)는 i, the, in, is처럼 어디에나 나와서 뜻을 구별하는 데 도움이 안 되는 단어다. 영어 불용어 목록은 기본으로 들어 있다.

**예:** `[i, love, the, sea]` → `[love, sea]`

**원문 코드:**

```python
from pyspark.ml.feature import StopWordsRemover
stop = StopWordsRemover(inputCol="wordsReg", outputCol="nostops")
```

```python
stopDf=stop.transform(reDf)
stopDf.show()
```

원문은 입력 컬럼이 `wordsReg`, 넣는 DataFrame이 `reDf`다. `Tokenizer`를 썼다면 `inputCol="words"`, `stop.transform(tokDf)`로 바꾼다.

**옆 기능, 내 불용어 추가하기** (원문 코드):

```python
stopwords=list()
_stopwords=stop.getStopWords()
for e in _stopwords:
    stopwords.append(e)
```

```python
_mystopwords=[u"나",u"너", u"우리"]
for e in _mystopwords:
    stopwords.append(e)
stop.setStopWords(stopwords)
```

`getStopWords()`로 기본 목록을 가져와 리스트에 담고, 내 단어를 더한 다음 `setStopWords(...)`로 다시 넣는다. **`transform`을 하기 전에** 해야 적용된다.

| 찾는 것 | 코드 검색 | 한국어 검색 |
|---|---|---|
| StopWordsRemover | `stop = StopWordsRemover(inputCol="wordsReg", outputCol="nostops")` | `S.5.6 Stopwords` |
| 내 불용어 추가 | `stop.setStopWords(stopwords)` (2번 나온다. 첫 번째) | `자신의 불용어를 추가해서` |

### 개념 4: `CountVectorizer` (단어 빈도 벡터)

**뜻:** 전체 문장에 나온 단어로 **단어 목록**(vocabulary)을 만들고, 단어마다 0번부터 번호를 붙인다. 그다음 문장마다 "몇 번 단어가 몇 번 나왔는지"를 벡터로 적는다.

**숫자 예:** 단어 목록이 `['great', 'story', 'movie']`(0번, 1번, 2번)이고 문장이 `[great, acting, great, story]`라면 great 2번, story 1번이다. 결과는 이렇게 적힌다.

```
(9,[0,1,8],[2.0,1.0,1.0])
```

| 부분 | 뜻 |
|---|---|
| `9` | 단어 목록의 전체 단어 수 |
| `[0,1,8]` | 이 문장에 나온 단어의 번호 |
| `[2.0,1.0,1.0]` | 그 단어들이 나온 횟수 |

0인 칸은 적지 않고 값이 있는 칸만 적는 방식이라 희소 벡터(sparse vector)라고 부른다.

**원문 코드:**

```python
from pyspark.ml.feature import CountVectorizer
cv = CountVectorizer(inputCol="nostops", outputCol="cv", vocabSize=30, minDF=1.0)
```

```python
cvModel = cv.fit(stopDf)
```

```python
cvDf = cvModel.transform(stopDf)
```

```python
cvModel.vocabulary
```

| 코드 | 뜻 |
|---|---|
| `cv` | CountVectorizer의 약자 |
| `outputCol="cv"` | 원문은 결과 컬럼 이름이 `cv`다. 문제가 `features`를 요구하면 **`outputCol="features"`** 로 바꾼다 |
| `vocabSize=30` | vocab은 vocabulary. 단어 목록의 최대 크기. 빼도 된다 |
| `minDF=1.0` | DF는 document frequency(그 단어가 나온 문장 수). 최소 1개 문장에 나온 단어만 쓴다. 빼도 된다 |
| `cv.fit(stopDf)` | 전체 문장을 훑어 **단어 목록을 만든다.** 결과가 `cvModel` |
| `cvModel.transform(stopDf)` | 그 단어 목록으로 문장마다 빈도를 센다 |
| `cvModel.vocabulary` | 만들어진 단어 목록. 순서가 곧 번호다 |

`Tokenizer`와 달리 **`fit`을 먼저 하고, `fit`의 결과(`cvModel`)로 `transform`** 한다. 전체 문장을 다 봐야 단어 목록을 만들 수 있기 때문이다. `cv.transform(...)`이라고 쓰면 에러가 난다.

| 찾는 것 | 코드 검색 | 한국어 검색 |
|---|---|---|
| CountVectorizer | `cv = CountVectorizer(inputCol="nostops", outputCol="cv", vocabSize=30, minDF=1.0)` | `Spark CountVectorizer` |
| 단어 목록 | `cvModel.vocabulary` | `단어 목록을 출력할 수 있다` |

### 개념 5: TF-IDF (옆 기능)

**뜻:** TF는 term frequency(단어 빈도), IDF는 inverse document frequency(역문서 빈도)의 약자다. 단어 빈도에 "그 단어가 얼마나 드문가"를 곱한 값이다. 모든 문장에 나오는 흔한 단어는 값이 낮아지고, 한 문장에만 나오는 단어는 값이 높아진다.

**숫자 예:** 문장 4개 중 "movie"가 2개 문장에, "acting"이 1개 문장에 나오면, 둘 다 한 번씩 나왔어도 acting의 값(약 0.92)이 movie의 값(약 0.51)보다 크다.

**원문 코드:**

```python
from pyspark.ml.feature import HashingTF, IDF

# hashTF = HashingTF(inputCol="nostops", outputCol="hash", numFeatures=32) #  mapping indices insufficient
hashTF = HashingTF(inputCol="nostops", outputCol="hash")
```

```python
hashDf = hashTF.transform(stopDf)
```

```python
idf = IDF(inputCol="hash", outputCol="idf")
```

```python
idfModel = idf.fit(hashDf)
```

```python
idfDf = idfModel.transform(hashDf)
```

| 코드 | 뜻 |
|---|---|
| `HashingTF` | 단어 빈도 벡터를 만든다. `CountVectorizer`와 역할이 같지만 단어 목록을 만들지 않아서 **`fit` 없이 바로 `transform`** |
| `IDF` | 위 결과에 드문 정도를 곱한다. 전체를 봐야 하므로 **`fit` 한 다음 `transform`** |

`fit`이 필요한지 정리하면:

| 바로 `transform` | `fit` 한 다음 `transform` |
|---|---|
| `Tokenizer`, `StopWordsRemover`, `HashingTF` | `CountVectorizer`, `IDF` |

| 찾는 것 | 코드 검색 | 한국어 검색 |
|---|---|---|
| HashingTF | `hashTF = HashingTF(inputCol="nostops", outputCol="hash")` (2번 나온다. 주석이 아닌 줄) | `Spark를 사용한 TF-IDF` |
| IDF | `idf = IDF(inputCol="hash", outputCol="idf")` (2번 나온다. 첫 번째) | `IDF는 estimator이다` |

### 문제 7 (wk14형)

`practice.ipynb`의 맨 아래에 이어서 푼다.

```python
data = [
    (0, "The movie was really great and fun", 1),
    (1, "I did not like the movie at all", 0),
    (2, "Great acting and a great story", 1),
    (3, "The story was boring and slow", 0)
]
```

이 데이터는 id, 영화 리뷰, 긍부정(1 긍정, 0 부정)이다.

1. 컬럼 이름이 `id`, `review`, `label`인 DataFrame `df`를 만들고, 글자가 잘리지 않게 출력한다.
2. `review`를 단어로 나눠 `words` 컬럼을 만든다.
3. `words`에서 불용어를 지워 `nostops` 컬럼을 만들고, `words`와 `nostops`를 잘리지 않게 출력한다.
4. `nostops`로 단어 빈도 벡터를 만들어 `features` 컬럼에 넣고, 단어 목록을 출력한다.
5. `label`, `features` 컬럼만 잘리지 않게 출력한다.
6. `nostops`로 TF-IDF를 구해 `tfidf` 컬럼에 넣고, `label`, `tfidf` 컬럼만 잘리지 않게 출력한다.

풀고 나면 Kernel → Restart & Run All로 전부 실행하고 저장한 뒤 "확인해줘"라고 한다.


---

<!-- 2026-12-10 12:20 문제 6 고친 답안 확인: (4)(5) 코드 정답. (5) 셀 미실행 저장, (2)(3) 셀 삭제됨을 알림 -->


---

<!-- 2026-12-10 13:01 -->

# 시험 당일 압축: 문제 7 채점 → 마무리

지금 13시, 시험은 15시다. 새로 배울 내용은 끝났다. 아래 두 곳만 고치면 된다.

| 순서 | 내용 | 목표 시각 |
|---|---|---|
| 1부 | 문제 7에서 빠진 두 곳 채우기 | ~13:15 |
| 2부 | 시험 직전 확인 목록 읽기 | ~13:25 |
| 마무리 | "마무리"라고 말하기 → 고친 원문을 GitHub에 올림 | 늦어도 14:00 |

원문의 `pandas_ta_classic` 수정은 아직 GitHub에 올라가 있지 않다. **나가기 전에 꼭 "마무리"라고 말해야** 올라간다.

---

## 1부. 문제 7 채점

### 채점

| 항목 | 결과 | 내용 |
|---|---|---|
| (1) `df` 만들기 | 맞음 | 컬럼 `id`, `review`, `label` |
| (2) `words` | 맞음 | `Tokenizer` |
| (3) `nostops` | 맞음 | `[movie, really, great, fun]` 등 기대값과 같다 |
| (4) `features`와 단어 목록 | 맞음 | 단어 9개. 순서는 기대값과 조금 달라도 된다(빈도가 같은 단어끼리는 순서가 바뀔 수 있다) |
| (5) `label`, `features` 출력 | **빠짐** | 주석만 있고 코드가 없다 |
| (6) TF-IDF | **틀림** | 컬럼 이름이 `tfidf`가 아니라 `idf`이고, 출력이 없다 |

### 정답 코드 (틀린 (5), (6))

```python
# (5) label, features 컬럼만 잘리지 않게 출력
cvDf.select('label', 'features').show(truncate=False)
```

결과 모양(대괄호 안 번호는 단어 목록 순서에 따라 달라질 수 있다):

```
+-----+-------------------------------+
|label|features                       |
+-----+-------------------------------+
|1    |(9,[0,2,5,6],[1.0,1.0,1.0,1.0])|
|0    |(9,[2,3],[1.0,1.0])            |
|1    |(9,[0,1,7],[2.0,1.0,1.0])      |
|0    |(9,[1,4,8],[1.0,1.0,1.0])      |
+-----+-------------------------------+
```

셋째 줄에 `2.0`이 하나 있으면 맞다(`great`가 두 번 나온 문장).

```python
# (6) TF-IDF를 tfidf 컬럼에 넣고 label, tfidf만 출력
from pyspark.ml.feature import HashingTF, IDF

hashTF = HashingTF(inputCol="nostops", outputCol="hash")
hashDf = hashTF.transform(stopDf)

idf = IDF(inputCol="hash", outputCol="tfidf")     # outputCol만 문제에 맞게 바꾼다
idfModel = idf.fit(hashDf)
idfDf = idfModel.transform(hashDf)

idfDf.select('label', 'tfidf').show(truncate=False)
```

결과에는 `(262144,[...],[0.916...,0.510...,...])` 모양의 벡터가 4줄 나온다. 셋째 줄에는 `great`가 두 번 나와서 `1.021...`이 하나 있다.

### ① 만들기만 하고 출력하지 않으면 채점할 것이 없다

(5)와 (6) 모두 DataFrame은 만들었는데 **보여 주는 줄**이 없다. 문제에 "출력한다"가 있으면 마지막 줄은 항상 출력이다.

| 문제의 말 | 마지막에 쓸 코드 |
|---|---|
| "잘리지 않게 출력" | `.show(truncate=False)` |
| "~ 컬럼만 출력" | `.select('컬럼1', '컬럼2').show(truncate=False)` |
| RDD "출력" | `.collect()` |

`select`는 고른 컬럼만 남긴다. `truncate`는 "자르다"라는 뜻이고, `False`로 하면 긴 글자를 자르지 않고 다 보여 준다.

| 찾는 것 | 코드 검색 | 한국어 검색 |
|---|---|---|
| 컬럼을 골라 출력 | `cvDf.select('sent','nostops','cv').show()` | `Spark CountVectorizer` |
| label, features만 출력 | `myDf.select('label', 'features').show()` | `S.5.14 Pipeline` |

### ② 원문을 복사한 뒤 컬럼 이름을 문제에 맞게 바꾼다

원문은 `outputCol="idf"`인데 문제는 `tfidf` 컬럼을 요구했다. 복사한 코드에서 **`inputCol`, `outputCol` 두 곳은 매번 문제와 맞춰 본다.** 이번에 `features`, `words`, `nostops`는 잘 바꿨고 마지막 하나만 놓쳤다.

| 단계 | `inputCol` (재료) | `outputCol` (결과) |
|---|---|---|
| `Tokenizer` | `review` | `words` |
| `StopWordsRemover` | `words` | `nostops` |
| `CountVectorizer` | `nostops` | `features` |
| `HashingTF` | `nostops` | `hash` |
| `IDF` | `hash` | `tfidf` |

앞 단계의 `outputCol`이 다음 단계의 `inputCol`이 된다.

| 찾는 것 | 코드 검색 | 한국어 검색 |
|---|---|---|
| TF-IDF | `idf = IDF(inputCol="hash", outputCol="idf")` (2번 나온다. 첫 번째) | `IDF는 estimator이다` |

고친 뒤 "확인해줘"라고 하면 확인한다.

---

## 2부. 시험 직전 확인 목록

지금까지 반복해서 틀린 것만 모았다.

| 실수 | 막는 방법 |
|---|---|
| 셀을 고치고 다시 실행하지 않음 | 제출 전 Kernel → Restart & Run All, 모든 셀에 출력이 있는지 훑어본다 |
| 출력 줄이 없음 | 문제의 "출력한다"마다 `show`, `collect`, `print`가 있는지 본다 |
| 셀 중간의 식은 화면에 안 나옴 | 보여 줄 식은 셀의 마지막 줄에 두거나 `print`로 감싼다 |
| 맞게 푼 셀을 덮어씀 | 새 셀을 아래에 만들어 이어 쓴다 |
| `range(5, 25, 5)`에 25가 없음 | 끝 값은 포함되지 않는다. 25까지면 `range(5, 30, 5)` |
| 계산 결과를 변수에 안 담음 | RDD는 바뀌지 않는다. `새이름 = 원래Rdd.map(...)` |
| `collect()`를 붙인 뒤 RDD 기능을 씀 | `collect()`는 맨 마지막에만 |
| `\` 뒤에 빈칸 | `\`는 줄의 마지막 글자여야 한다 |
| 원문을 복사하고 이름·값을 안 바꿈 | 컬럼 이름, 종목, 기간, `local[*]` 같은 값을 문제와 맞춰 본다 |
| `spark`가 없다는 오류 | SparkSession 만드는 셀부터 실행한다 |

시험 시작 순서: cmd → `cd C:\Users\wneh2\Code` → `env3.9\Scripts\activate` → `start jupyter notebook`

오류가 나면 맨 아래 줄(오류 이름과 설명)부터 읽는다.


---

<!-- 2026-12-10 13:15 -->

# 시험 당일 압축: 문제 7 확인 완료 → TF-IDF 다시 보기 (문제 8)

지금 13시 15분, 시험은 15시다.

| 순서 | 내용 | 목표 시각 |
|---|---|---|
| 1부 | 문제 7 고친 답안 확인 (끝) | |
| 2부 | TF-IDF 코드 한 줄씩 다시 보기 | ~13:25 |
| 3부 | 문제 8 (TF-IDF 비슷한 문제) | ~13:45 |
| 마무리 | "마무리"라고 말하기 → 고친 원문을 GitHub에 올림 | 늦어도 14:00 |

원문의 `pandas_ta_classic` 수정은 아직 GitHub에 올라가 있지 않다. **나가기 전에 꼭 "마무리"라고 말해야** 올라간다.

---

## 1부. 문제 7 고친 답안 확인

**둘 다 맞게 고쳤다.**

| 항목 | 결과 | 내용 |
|---|---|---|
| (5) `label`, `features` 출력 | 맞음 | 4줄이 나왔고 셋째 줄에 `2.0`(great 두 번)이 있다 |
| (6) TF-IDF | 맞음 | 컬럼 이름 `tfidf`, 값 `0.916`, `0.510`, `1.021` |

---

## 2부. TF-IDF 코드 한 줄씩 다시 보기

### 약자

| 약자 | 풀어 쓴 말 | 뜻 |
|---|---|---|
| TF | Term Frequency | 단어 빈도. 그 문장에 그 단어가 몇 번 나왔나 |
| IDF | Inverse Document Frequency | 역문서 빈도. 여러 문장에 흔하게 나오는 단어일수록 작아지는 가중치 |
| TF-IDF | TF × IDF | 그 문장에 많이 나오고, 다른 문장에는 드문 단어일수록 큰 값 |

### 코드가 하는 일 (문제 7의 실제 출력으로)

코드는 두 단계다. **1단계는 세기(TF), 2단계는 가중치 곱하기(IDF).**

```python
hashTF = HashingTF(inputCol="nostops", outputCol="hash")   # 1단계 도구 만들기
hashDf = hashTF.transform(stopDf)                          # 1단계 실행: nostops → hash
```

`HashingTF`는 단어마다 번호를 하나 정해 주고(hash, 단어를 숫자로 바꾸는 계산), 그 번호 칸에 나온 횟수를 적는다. 번호는 0부터 262143까지 있다. 문제 7에서 `great`의 번호는 261870, `movie`는 210223이었다.

| 문장 (`nostops`) | `hash` 컬럼 | 읽는 법 |
|---|---|---|
| `[like, movie]` | `(262144,[208258,210223],[1.0,1.0])` | 칸 262144개 중 208258번(like) 1번, 210223번(movie) 1번 |
| `[great, acting, great, story]` | `(262144,[95685,111767,261870],[1.0,1.0,2.0])` | 261870번(great)이 2번 |

단어마다 번호가 이미 정해져 있어서 다른 문장을 볼 필요가 없다. 그래서 **`transform`만** 한다.

```python
idf = IDF(inputCol="hash", outputCol="tfidf")   # 2단계 도구 만들기
idfModel = idf.fit(hashDf)                      # 전체 문장을 훑어 단어별 가중치를 계산
idfDf = idfModel.transform(hashDf)              # 2단계 실행: hash → tfidf
```

`IDF`는 "이 단어가 문장 몇 개에 나오는가"를 알아야 가중치를 정할 수 있다. 전체를 한 번 훑어야 하므로 **`fit`을 먼저** 하고, 그 결과(`idfModel`)로 `transform`한다.

가중치 = ln((문장 수 + 1) ÷ (그 단어가 나온 문장 수 + 1)). 문제 7은 문장이 4개였다.

| 단어 | 나온 문장 수 | 가중치(IDF) | 그 문장에서의 횟수(TF) | TF × IDF |
|---|---|---|---|---|
| `like` | 1개 | ln(5 ÷ 2) = 0.916 | 1 | 0.916 |
| `movie` | 2개 | ln(5 ÷ 3) = 0.511 | 1 | 0.511 |
| `great` (셋째 문장) | 2개 | 0.511 | 2 | 1.022 |

드문 단어(`like`)는 가중치가 크고, 여러 문장에 나오는 단어(`movie`)는 작다. 문제 7 출력의 `0.916`, `0.510`, `1.021`이 이 값들이다.

```python
idfDf.select('label', 'tfidf').show(truncate=False)   # 필요한 컬럼만 골라 출력
```

### 컬럼이 이어지는 모양

```
stopDf ──HashingTF.transform──▶ hashDf ──IDF.fit──▶ idfModel
(nostops)                       (+ hash)             │
                                   └───────idfModel.transform──▶ idfDf (+ tfidf)
```

| 줄 | 넣는 DataFrame | `inputCol` | `outputCol` | 나오는 DataFrame |
|---|---|---|---|---|
| `hashTF.transform(stopDf)` | `stopDf` | `nostops` | `hash` | `hashDf` |
| `idf.fit(hashDf)` | `hashDf` | `hash` | | `idfModel` (DataFrame이 아니다) |
| `idfModel.transform(hashDf)` | `hashDf` | `hash` | `tfidf` | `idfDf` |

**바꿀 곳은 네 군데뿐이다:** `HashingTF`의 `inputCol`·`outputCol`, `IDF`의 `inputCol`·`outputCol`. `HashingTF`의 `outputCol`과 `IDF`의 `inputCol`은 같은 이름이어야 한다. 그리고 `fit`과 `transform`에 넣는 것은 둘 다 `hashDf`다(`stopDf`가 아니다).

| 찾는 것 | 코드 검색 | 한국어 검색 |
|---|---|---|
| 1단계 TF | `hashTF = HashingTF(inputCol="nostops", outputCol="hash")` (2번 나온다. 첫 번째) | `Spark를 사용한 TF-IDF` |
| TF 결과 보기 | `hashDf.select("nostops", "hash").show(truncate=False)` | `Spark를 사용한 TF-IDF` |
| 2단계 IDF | `idf = IDF(inputCol="hash", outputCol="idf")` (2번 나온다. 첫 번째) | `IDF는 estimator이다` |

---

## 3부. 문제 8 (TF-IDF 비슷한 문제)

원문 `ds6_spark_tran.ipynb`만 보고 푼다. 컬럼 이름이 원문과 전부 다르니 하나씩 맞춰 바꾼다.

```python
data = [
    (0, "Spark is fast and Spark is fun", 1),
    (1, "Python is easy and fun", 1),
    (2, "The exam was hard", 0),
    (3, "The exam was long and hard", 0)
]
```

1. 컬럼 이름이 `id`, `title`, `label`인 DataFrame `df`를 만든다.
2. `title`을 단어로 나눠 `tokens` 컬럼을 만든다.
3. `tokens`에서 불용어를 지워 `clean` 컬럼을 만든다.
4. `clean`으로 단어 빈도(TF)를 구해 `tf` 컬럼에 넣고, `clean`, `tf` 컬럼만 잘리지 않게 출력한다.
5. `tf`로 TF-IDF를 구해 `weight` 컬럼에 넣고, `label`, `weight` 컬럼만 잘리지 않게 출력한다.

다 풀면 "확인해줘"라고 한다.

---

## 시험 직전 확인 목록

| 실수 | 막는 방법 |
|---|---|
| 셀을 고치고 다시 실행하지 않음 | 제출 전 Kernel → Restart & Run All, 모든 셀에 출력이 있는지 훑어본다 |
| 출력 줄이 없음 | 문제의 "출력한다"마다 `show`, `collect`, `print`가 있는지 본다 |
| 셀 중간의 식은 화면에 안 나옴 | 보여 줄 식은 셀의 마지막 줄에 두거나 `print`로 감싼다 |
| 맞게 푼 셀을 덮어씀 | 새 셀을 아래에 만들어 이어 쓴다 |
| `range(5, 25, 5)`에 25가 없음 | 끝 값은 포함되지 않는다. 25까지면 `range(5, 30, 5)` |
| 계산 결과를 변수에 안 담음 | RDD는 바뀌지 않는다. `새이름 = 원래Rdd.map(...)` |
| `collect()`를 붙인 뒤 RDD 기능을 씀 | `collect()`는 맨 마지막에만 |
| `\` 뒤에 빈칸 | `\`는 줄의 마지막 글자여야 한다 |
| 원문을 복사하고 이름·값을 안 바꿈 | 컬럼 이름, 종목, 기간, `local[*]` 같은 값을 문제와 맞춰 본다 |
| `spark`가 없다는 오류 | SparkSession 만드는 셀부터 실행한다 |

시험 시작 순서: cmd → `cd C:\Users\wneh2\Code` → `env3.9\Scripts\activate` → `start jupyter notebook`

오류가 나면 맨 아래 줄(오류 이름과 설명)부터 읽는다.
