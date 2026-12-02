# 기말고사 학습 진도

방식: 루트 `AGENTS.md`의 "학습 진행 지침"을 그대로 따른다 (원문 같이 읽기 → 코드만 묻는 확인 문제 → 틀리면 정답 코드 먼저 + 설명 + 맞힐 때까지 복습 문제 → 단원 끝 코딩·과제 유사 문제, 원문 오류는 말없이 즉시 수정, 위치는 코드·한국어 검색어 두 가지로).

## 계획
- A `ds3_stockAnalysis.ipynb`: A-1 시계열 DataFrame(인덱스·슬라이싱·마스크) / A-2 shift·diff·pct_change·rolling·cumsum·cumprod·np.where → **wk9·wk10형** / A-3 데이터 수집·차트 / A-4 기술지표(SMA·EMA·RSI·볼린저·MACD) / A-5 성과지표·벡터 백테스트 → **wk11 준비형** / A-6 몬테카를로
- B `ds3_stockQuantBacktest.ipynb`: B-7 Strategy·Backtest / B-8 optimize·RSI·sl/tp → **wk11형** / B-9 기계학습 백테스트
- C `ds3_spark_rdd.ipynb`: C-10 SparkSession → **wk12형** / C-11 RDD 생성·transformation/action / C-12 map·filter·reduce·pipeline → **wk13형** / C-13 Paired RDD / C-14 문제 S-2~S-5 → **RDD 집계 응용형**
- D 시험 시뮬레이션

## 진도
- 2026-12-01: A-1(시계열 DataFrame) 완료 — 생성·인덱스·멀티인덱스·컬럼 삭제/재명명/추가·iloc/loc·마스크, 단원 끝 코딩(W4). 다음: A-2 `## 변환`(map, apply, resample) → `## 통계`(shift·diff·pct_change·rolling·cumsum·cumprod·np.where) → wk9·wk10형
- 2026-12-01: A-2(변환·통계·병합·구조·결측치) 완료, wk9형(W9) 풀이. 다음: A-3 `# 2. 데이터 수집` (yfinance → 캔들스틱 → FinanceDataReader → pykrx → 기본지표) → matplotlib 후 wk10형
- 2026-12-02: A-3 진행 — 개념 1 yfinance Ticker/history/download·to_csv, 개념 2 mplfinance, 개념 3 matplotlib 선 그래프 완료, wk10형(W13) 풀이·①~⑤ 복습 완료. 개념 4 FinanceDataReader 설명 후 확인 문제 답변 대기 중 (세션 종료).

## 다음 진행 순서 (재개 위치)
1. A-3 개념 4 FinanceDataReader 확인 문제 (아래 답변 대기) — `ds3_stockAnalysis.ipynb` `## 2.4 FinanceDataReader`
2. A-3 나머지: `## 2.5 Pandas data reader`(FRED, World Bank는 짧게) → `## 2.6 Alpha Vantage`, `## 2.7 DART-fss`는 짧게 짚고 넘어감 → `## 2.8 pykrx` → `# 3. 기본 지표`(ROE, 부채비율, EPS/PER/PBR, pykrx 기본지표, 네이버 금융) → `## 문제: 병합 - OHLCV 챠트에 기본지표 추가`, `## 문제: 환율과 GDP`
3. A-4 `# 4. 기술 지표` → A-5 `# 5. 성과지표`(→ wk11 준비형) → A-6 몬테카를로 → B → C → D (위 계획 참고)

## 환경
- 실행은 env3.9(`C:\Users\wneh2\Code\env3.9\Scripts\python.exe`). 2026-12-02 사용자가 FinanceDataReader 0.9.202, plotly 7.1.0을 설치함(확인 완료). yfinance 1.2.0, pandas 2.3.3.

## 답변 대기 문제
- **A-3 개념 4 (FinanceDataReader)** 위치: `## 2.4 FinanceDataReader` / 코드 검색 `fdr.DataReader('005930', '20230101', '20231231')` / 한국어 검색 `한국주가를 읽어오자`, `종가의 변화율`. 설명 요점: 종목 코드는 숫자만(`'005930'`), 날짜 `'20230101'`·`'2023-01-01'` 둘 다 가능, 컬럼이 처음부터 한 줄(droplevel 불필요), end 날짜 포함, `Change` 컬럼 = 일별 단순수익률(`Close.pct_change()`와 같음), `fdr.StockListing('KRX')`로 전체 종목 목록.
  1. FinanceDataReader로 SK하이닉스의 2024년 전체(1/1~12/31) 주가를 받아 `hx2024`에 저장하라.
  2. `hx2024`에 `ret` 컬럼(일별 단순수익률)을 `pct_change`로 추가하라.

## 틀린 문제 (다시 풀기)

다시 풀 때는 정답을 열지 말고 먼저 코드를 작성한다. 다시 풀어서 맞히면 `[x]`로 표시한다.

- [ ] **W1. (A-1 컬럼 삭제)** `hynix`(Close, High, Low, Open, Volume)에서 `High`, `Low` 두 컬럼을 삭제하라. 원본은 그대로 두고 결과는 `hynix2`에 저장한다.
  - 틀린 답: `hynix.reset_index(hynix.columns[[1, 2]], drop=True)` → `reset_index`는 인덱스를 0,1,2…로 되돌리는 함수이고 컬럼을 지우지 않는다.
  <details><summary>정답</summary>

  `hynix2 = hynix.drop(['High', 'Low'], axis=1)` 또는 `hynix2 = hynix.drop(hynix.columns[[1, 2]], axis=1)`
  </details>

- [ ] **W2. (A-1 yfinance)** SK하이닉스의 2025년 9월 한 달 주가를 yfinance로 받아 `hynix`에 저장하고, 컬럼을 한 줄로 만들어라.
  - 틀린 답: 종목코드를 `'00060.KS'`로 씀 (6자리 오타).
  - 반복(A-3 Ticker 문제): SK하이닉스에 `005930.KS`(삼성전자)를 씀. **삼성전자 005930 / SK하이닉스 000660**
  <details><summary>정답</summary>

  `hynix = yf.download('000660.KS', start='2025-09-01', end='2025-10-01')` 후 `hynix.columns = hynix.columns.droplevel(1)`
  </details>

- [ ] **W3. (A-1 마스크)** `hynix`에서 종가가 시가보다 크면서 `High`가 **300000 이상**인 날을 골라라.
  - 틀린 답: `(hynix['High'] > 300000)` → "이상"은 300000을 포함하므로 `>=`이다. (`>`는 "초과")
  <details><summary>정답</summary>

  `hynix[(hynix['증가'] > hynix['Open']) & (hynix['High'] >= 300000)]`
  </details>

- [ ] **W4. (A-1 단원 끝 코딩)** 삼성전자(`005930.KS`) 2025-07-01~2025-08-29 주가를 yfinance로 받아 `sse`에 저장. (1) 컬럼 한 줄로 (2) `Volume` 삭제, 원본 직접 (3) `Close`→`close`, 원본 직접 (4) 월을 담은 `month` 컬럼 추가 (5) 8월 중 `close`>`Open`인 행을 `aug_up`에 (6) `aug_up`의 첫 행 `close` 출력.
  - 틀린 부분: `end='2025-08-29'`(end는 미포함 → 08-30), `inplace=1`(ValueError, bool만 허용 → True), `sse('Open')`(TypeError, 컬럼은 대괄호), `aug_up['close'][0]`(FutureWarning → `.iloc[0]`)
  <details><summary>정답</summary>

  ```python
  sse = yf.download('005930.KS', '2025-07-01', '2025-08-30')
  sse.columns = sse.columns.droplevel(1)
  sse.drop('Volume', axis=1, inplace=True)
  sse.rename(columns={'Close': 'close'}, inplace=True)
  sse['month'] = sse.index.month
  aug_up = sse[(sse['month'] == 8) & (sse['close'] > sse['Open'])]
  print(aug_up['close'].iloc[0])
  ```
  </details>

- [ ] **W5. (A-2 apply axis)** `hynix`(`증가`, `High`, `Low`, `Open`, `월`)에서 날마다 `High - Low`를 `apply`와 `axis`로 계산해 `hynix['range']`에 저장하라.
  - 못 푼 이유: `axis=1`이면 lambda의 `x`가 **하루치 행(Series)** 이라서 `x['High']`처럼 컬럼 이름으로 값을 꺼낼 수 있다는 점을 몰랐다.
  - 재시도(`증가 - Open`)에서 `x.['증가']`로 써서 SyntaxError → 점과 대괄호는 하나만: `x['증가']`
  <details><summary>정답</summary>

  `hynix['range'] = hynix.apply(lambda x: x['High'] - x['Low'], axis=1)`
  </details>

- [ ] **W6. (A-2 shift)** `hynix['증가']`(종가)로 (1) 전날 종가를 담은 `prev_close` 컬럼 추가 (2) 오늘 종가 − 2일 전 종가를 담은 `chg2` 컬럼 추가 (`shift` 사용).
  - 틀린 답: `prev_close = hynix['증가'].Close.shift(1)`, `chg2 = hynix['증가'].Close - hynix.Close.shift(2)`
  - 이유: 원문 `_df10.Close`는 `_df10['Close']`와 같은 뜻(컬럼 꺼내기)이므로 통째로 `hynix['증가']`로 바꿔야 한다. `.Close`를 덧붙이면 AttributeError. 또 `변수 = ...`는 컬럼 추가가 아니다 → `hynix['새컬럼'] = ...`
  <details><summary>정답</summary>

  ```python
  hynix['prev_close'] = hynix['증가'].shift(1)
  hynix['chg2'] = hynix['증가'] - hynix['증가'].shift(2)
  ```
  </details>

- [ ] **W7. (A-2 np.where)** `hynix`에 `signal` 컬럼 추가: `ret`(일별 단순수익률)이 0.02 초과면 2, 0 초과 0.02 이하면 1, 그 외 0.
  - 틀린 답: `np.where(ret > 0.02, 2, np.where(ret > 0, 1, 0))` → 조건 논리는 맞지만 `ret`은 컬럼이라 `hynix['ret']`로 꺼내야 한다 (NameError). W6과 같은 "컬럼 ↔ 변수" 혼동.
  <details><summary>정답</summary>

  `hynix['signal'] = np.where(hynix['ret'] > 0.02, 2, np.where(hynix['ret'] > 0, 1, 0))`
  </details>

- [ ] **W8. (A-2 조건부 누적합, wk10 핵심)** `hynix`에 `upCum` 컬럼 추가: 양봉(`Close > Open`)인 날의 `ret`만 누적해서 더하고, 아닌 날은 이전 누적값 유지 (`NaN` 없이).
  - 틀린 답: `hynix.ret.where(hynix.Close > hynix.Open).cumsum()` → `.fillna(0)`이 없어 조건이 아닌 날(과 첫날)이 `NaN`으로 남는다.
  <details><summary>정답</summary>

  `hynix['upCum'] = hynix.ret.where(hynix.Close > hynix.Open).fillna(0).cumsum()`
  </details>

- [ ] **W9. (wk9형 과제 유사 문제)** 카카오(`035720.KS`) 2025-09-01~09-30 일간 주가를 yfinance로 `kakao`에 저장(컬럼 한 줄). (1) `MA3` 3일 이동평균, `ret` 일별 단순수익률, `logret` 일별 로그수익률 추가 (2) 출력 (3) 첫·마지막 종가로 기간 단순/로그수익률 → `simple_total`, `log_total` (4) `ret`, `logret` 누적으로 같은 값 → `simple_col`, `log_col`, 비교.
  - 틀린 부분: `import yfinace` 오타, `import numpy as np` 누락, `ret = (1 + kakao.Close).cumprod() - 1`·`logret = kakao.Close.cumsum()` → **가격에 누적을 적용**함 (일별 수익률은 `pct_change()`, `np.log(Close/Close.shift(1))`; `cumprod`/`cumsum`은 수익률에 쓰는 2단계). 3·4번은 기간 수익률이 **값 하나**라는 점과 `iloc[0]`/`iloc[-1]` 사용을 몰라 못 풂.
  - 재시도(SK하이닉스 10월): 방법 A·logret은 정답. 남은 실수 → `droplevel` 누락, `import numpy` 누락, `ret`에 `diff()`(원 단위 변화량) 사용 → 수익률은 `pct_change()`(비율), `simple_col`에 `.iloc[-1]` 누락, `ilot` 오타.
  <details><summary>정답</summary>

  ```python
  import numpy as np
  import yfinance as yf
  kakao = yf.download('035720.KS', start='2025-09-01', end='2025-10-01')
  kakao.columns = kakao.columns.droplevel(1)
  kakao['MA3'] = kakao.Close.rolling(window=3).mean()
  kakao['ret'] = kakao.Close.pct_change()
  kakao['logret'] = np.log(kakao.Close / kakao.Close.shift(1))
  kakao
  first, last = kakao.Close.iloc[0], kakao.Close.iloc[-1]
  simple_total = last / first - 1
  log_total = np.log(last / first)
  simple_col = ((1 + kakao.ret).cumprod() - 1).iloc[-1]
  log_col = kakao.logret.cumsum().iloc[-1]
  print(simple_total, simple_col, log_total, log_col)
  ```
  </details>

- [ ] **W10. (A-2 merge how)** `price = pd.DataFrame({'date': ['10-01','10-02','10-03'], 'Close': [100,110,99]})`, `per = pd.DataFrame({'day': ['10-01','10-03'], 'PER': [12.5,13.0]})`. `price`의 모든 날짜를 남기고 PER이 없는 날은 NaN이 되도록 합쳐 `merged`에 저장하라.
  - 틀린 답: `how='outer'` → 이번 데이터에선 결과가 같지만, `per`에만 있는 날짜가 있으면 그 행도 끼어든다. "한쪽 기준 전부 유지"는 `left`/`right`.
  - 재시도(인덱스 병합 `hynix`+`fund`, hynix 날짜 모두 유지)에서도 `how='outer'` → 같은 실수 반복. 정답 `how='left'`.
  <details><summary>정답</summary>

  `merged = pd.merge(price, per, left_on='date', right_on='day', how='left')`
  </details>

- [ ] **W11. (A-2 pivot_table)** `hynix`(날짜 인덱스, `Close`, `Volume`)로 `pivot_table`을 써서 **월별 거래량 합계**를 구해 `month_vol`에 저장하라.
  - 틀린 답: `hynix.pivot_table(index=hynix.index.month, values="Close", aggfunc("sum"))` → 거래량은 `Volume`(Close는 종가), 인자는 `aggfunc="sum"` (괄호는 함수 호출 → SyntaxError).
  <details><summary>정답</summary>

  `month_vol = hynix.pivot_table(index=hynix.index.month, values="Volume", aggfunc="sum")`
  </details>

- [ ] **W12. (A-3 mplfinance)** `hynix`(단일 컬럼, 날짜 인덱스, OHLCV)의 최근 60거래일을 캔들 모양으로, 거래량과 함께, 10일·30일 이동평균선을 얹어 그려라.
  - 틀린 답: `mpf.plot(hynix, type='candle', volume=True, mav(10, 30))` → `mav(10, 30)`은 함수 호출 문법(SyntaxError) → `mav=(10, 30)` (**W11 `aggfunc("sum")`과 같은 실수: 인자는 항상 `이름=값`**). "최근 60거래일"은 `hynix[-60:]`.
  <details><summary>정답</summary>

  `mpf.plot(hynix[-60:], type='candle', volume=True, mav=(10, 30))`
  </details>

- [ ] **W13. (wk10형 과제 유사 문제)** 삼성전자(`005930.KS`) 2025-07-01~08-31 일간 주가를 yfinance로 `sse`에 저장(컬럼 한 줄). (1) `ma5`, `ma10`, `position`(ma5>ma10이면 1, 같으면 0, 작으면 −1), `ret`(일별 단순수익률), `retCum`(position이 1인 날의 ret만 누적합, 아닌 날은 이전 값 유지, NaN 없음) (2) 데이터프레임 출력 (3) 종가·ma5·ma10 세 선, 범례, 제목 `"Samsung Jul-Aug 2025"`, figsize (12, 6).
  - 틀린 부분: `import numpy as np` 누락, `np.where` 안에서 `=`(대입) 사용 → 비교는 `==`, `ret`에 `diff()` 사용(W9 반복 → `pct_change()`), `retCum`을 `np.cumprod(1 + sse.Close, axis=1)`로 씀(조건부 누적합 모름, W8), 데이터프레임 출력 누락, `figsize`·`plt.legend()` 누락.
  <details><summary>정답</summary>

  ```python
  import numpy as np
  import matplotlib.pyplot as plt
  import yfinance as yf
  sse = yf.download('005930.KS', start='2025-07-01', end='2025-09-01')
  sse.columns = sse.columns.droplevel(1)
  sse['ma5'] = sse.Close.rolling(window=5).mean()
  sse['ma10'] = sse.Close.rolling(window=10).mean()
  sse['position'] = np.where(sse['ma5'] > sse['ma10'], 1, np.where(sse['ma5'] == sse['ma10'], 0, -1))
  sse['ret'] = sse.Close.pct_change()
  sse['retCum'] = sse.ret.where(sse.position == 1).fillna(0).cumsum()
  sse
  plt.figure(figsize=(12, 6))
  plt.plot(sse.Close, label='Close')
  plt.plot(sse.ma5, label='ma5')
  plt.plot(sse.ma10, label='ma10')
  plt.title("Samsung Jul-Aug 2025")
  plt.legend()
  plt.show()
  ```
  </details>
