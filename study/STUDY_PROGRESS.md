# 기말고사 학습 진도

## 벼락치기 계획 (2026-12-09 저녁 ~ 12-10 15:00 시험) — 현재 적용 중

사용자 결정(2026-12-09): 처음부터 다시, **과제 중심 압축**으로 진행한다. 아래 "이전 계획"의 개념별 읽기 순서는 쓰지 않는다.

- 시험: 12-10(목) 15:00, 90분 추정(중간고사 형식: Jupyter 답안 1개, 문항번호, 소스+실행결과). 범위 wk9~wk14 과제와 해당 수업 자료. 실제 API 문제 = 주가 수집(FinanceDataReader/yfinance).
- 시험 환경: cmd에서 `cd C:\Users\wneh2\Code` → `env3.9\Scripts\activate` → `start jupyter notebook`. 원문은 **사용자 본인 GitHub 저장소(50h33/bigdata-ljs)** 로 본다 → 원문 오류 수정은 시험 전에 반드시 push되어 있어야 한다.
- 단계별 흐름: 과제 문제 확인 → 필요한 원문 위치 표(코드 검색 | 한국어 검색) → 새 용어 쉬운 설명 → 종목·기간을 바꾼 과제형 문제를 원문만 보고 Jupyter에서 풀기 → 틀린 부분만 정답 코드 + 설명. 복습 문제는 내지 않고(2026-12-09 사용자 지시), 사용자가 고친 답안이 맞는지만 확인한다.
- **말하는 곳(사용자 지시, 2026-12-09):** 설명·문제·채점은 터미널이 아니라 `study/STUDY_SESSION.md`에 쓴다. 새 내용으로 넘어갈 때는 이 파일을 지우고 새로 쓴다. 쓴 내용은 매번 `study/STUDY_LOG.md` 끝에 그대로 이어 붙여 모아 둔다(나중에 다시 읽기용, 사용자의 답도 채점과 함께 남긴다). 터미널에는 "파일을 갱신했다"는 한 줄만 쓴다.
- **설명 형식(사용자 지시, 2026-12-09):** 용어 설명과 코드를 따로 나누지 않는다. 개념마다 "뜻 + 숫자 예시 + 원문 코드 블록 + 한국어 검색어"를 한 묶음으로 쓴다.
- **약자·그래프(사용자 지시, 2026-12-09):** 코드에 약자(SMA, RSI, RDD, cv 등)가 나오면 무엇의 약자인지와 뜻을 함께 적는다. 그림으로 보면 쉬운 개념은 그래프를 그려 `study/img/`에 저장하고 세션 파일에 넣는다.
- 주가 수집은 과제와 같은 FinanceDataReader를 주력으로, yfinance는 수집 + `droplevel` 두 줄만.
- 중간고사 분석(2026-12-09): 5문제 중 3문제는 과제 주제를 데이터만 바꾼 변형(+수업 자료의 이웃 기능, 예: map 과제 → map+reduce), 2문제(파일 저장·읽기, MongoDB)는 과제에 없고 수업 자료에만 있던 내용. 문제 3→4→5는 앞 문제 코드를 고쳐 쓰는 연결형. → 각 단계에서 과제형 문제를 푼 뒤 **원문의 이웃 기능**(wk10: 캔들차트·csv 저장, wk11: optimize·RSI 전략, wk13: filter·reduce·reduceByKey, wk14: TF-IDF·RegexTokenizer 등)을 짧게라도 짚는다. 시간이 밀려도 이웃 기능을 통째로 빼지 않는다.

| 순서 | 시간(대략) | 단계 | 원문 | 상태 |
|---|---|---|---|---|
| 1 | ~21:00 | wk9형 수익률 | `ds3_stockAnalysis.ipynb` | 완료 (문제 1 → W14, 복습 1-2 정답) |
| 2 | ~22:00 | wk10형 crossover·차트 | `ds3_stockAnalysis.ipynb` | 완료 (문제 2 → W15, 문제 2-2 → W16, 복습 2-3 → W17에 포함) |
| 3 | ~00:30 | wk11형 백테스트(Buy&Hold vs crossover, 누적수익률·MDD·샤프) | `ds3_stockQuantBacktest.ipynb`, `ds3_stockAnalysis.ipynb` 5장 | 완료 (3-3 고친 답안 23:50 확인, 전부 정답) (문제 3 → W17. 수정본 확인(22:50): `first3`의 `['Close']` 누락, 클래스 셀을 고친 뒤 재실행하지 않아 B가 옛 값 163.56 → Restart & Run All 안내. 재확인(22:51): 전부 정답. 복습 3-2는 건너뜀. 옆 기능 문제 3-3 → W18, 고친 답안 확인 대기) |
| 4 | ~01:00 | wk12형 SparkSession·버전 | `ds3_spark_rdd.ipynb` | 문제 4 채점(00:04) → W19 (`local` → `local[*]`만 틀림). 00:10 확인: `\` 뒤 빈칸으로 SyntaxError. 00:13 재확인: 정답(`'local[*]'`). 완료 |
| 5 | ~03:00 | wk13형 RDD map·filter·reduce·Paired RDD | `ds3_spark_rdd.ipynb` | 12-10 11:30 재개(밤에 중단). 문제 5 → W20, 고친 답안 11:54 확인 완료(정답). 문제 6 12:16 채점 → W21((4) 평균, (5) 정렬), 고친 답안 12:21 확인 완료(코드 정답, (5) 셀은 실행 안 한 채 저장) |
| 6 | ~04:30 | wk14형 DataFrame label/features | `ds6_spark_tran.ipynb` | 문제 7 13:00 채점 → W22((5) 출력 빠짐, (6) `tfidf` 컴럼 이름·출력), 고친 답안 13:15 확인 완료(정답). 사용자 요청으로 TF-IDF 다시 설명 + 문제 8 출제(13:16), 답변 대기 |
| 7 | 12-10 10:30~12:00 | 모의시험(90분, 원문만) | | 시간 부족으로 취소 |
| 8 | 12-10 12:00~13:30 | 오답 복습 → 시험 준비 | | 14:00까지 "마무리" → 커밋·푸시 필수(원문 `pandas_ta_classic` 수정이 GitHub에 있어야 함) |

환경 확인(2026-12-09): env3.9에서 fdr·yfinance 수집, backtesting.py, SparkSession, RDD map/reduceByKey, Tokenizer→StopWordsRemover→CountVectorizer 모두 정상. mplfinance 0.12.10b0, pykrx 1.0.51, pandas_datareader 0.10.0 설치함(talib은 미설치).

## 이전 계획 (2026-12-01~02, 참고용)
- A `ds3_stockAnalysis.ipynb`: A-1 시계열 DataFrame(인덱스·슬라이싱·마스크) / A-2 shift·diff·pct_change·rolling·cumsum·cumprod·np.where → **wk9·wk10형** / A-3 데이터 수집·차트 / A-4 기술지표(SMA·EMA·RSI·볼린저·MACD) / A-5 성과지표·벡터 백테스트 → **wk11 준비형** / A-6 몬테카를로
- B `ds3_stockQuantBacktest.ipynb`: B-7 Strategy·Backtest / B-8 optimize·RSI·sl/tp → **wk11형** / B-9 기계학습 백테스트
- C `ds3_spark_rdd.ipynb`: C-10 SparkSession → **wk12형** / C-11 RDD 생성·transformation/action / C-12 map·filter·reduce·pipeline → **wk13형** / C-13 Paired RDD / C-14 문제 S-2~S-5 → **RDD 집계 응용형**
- D 시험 시뮬레이션

## 진도
- 2026-12-01: A-1(시계열 DataFrame) 완료 — 생성·인덱스·멀티인덱스·컬럼 삭제/재명명/추가·iloc/loc·마스크, 단원 끝 코딩(W4). 다음: A-2 `## 변환`(map, apply, resample) → `## 통계`(shift·diff·pct_change·rolling·cumsum·cumprod·np.where) → wk9·wk10형
- 2026-12-01: A-2(변환·통계·병합·구조·결측치) 완료, wk9형(W9) 풀이. 다음: A-3 `# 2. 데이터 수집` (yfinance → 캔들스틱 → FinanceDataReader → pykrx → 기본지표) → matplotlib 후 wk10형
- 2026-12-02: A-3 진행 — 개념 1 yfinance Ticker/history/download·to_csv, 개념 2 mplfinance, 개념 3 matplotlib 선 그래프 완료, wk10형(W13) 풀이·①~⑤ 복습 완료. 개념 4 FinanceDataReader 설명 후 확인 문제 답변 대기 중 (세션 종료).

## 다음 진행 순서 (재개 위치)
위 "벼락치기 계획" 표의 순서대로 진행한다. 현재: 1단계 wk9형 문제(아래 답변 대기).

## 환경
- 실행은 env3.9(`C:\Users\wneh2\Code\env3.9\Scripts\python.exe`). 2026-12-02 사용자가 FinanceDataReader 0.9.202, plotly 7.1.0을 설치함(확인 완료). yfinance 1.2.0, pandas 2.3.3.

## 답변 대기 문제

- **문제 8 (6단계, TF-IDF 비슷한 문제, 사용자가 요청)** — 2026-12-10 13:16 출제. 위치(`ds6_spark_tran.ipynb`): `hashTF = HashingTF(inputCol="nostops", outputCol="hash")`(2번, 첫 번째) / `Spark를 사용한 TF-IDF`, `idf = IDF(inputCol="hash", outputCol="idf")`(2번, 첫 번째) / `IDF는 estimator이다`.
  - 데이터 `(0, "Spark is fast and Spark is fun", 1)`, `(1, "Python is easy and fun", 1)`, `(2, "The exam was hard", 0)`, `(3, "The exam was long and hard", 0)`, 컬럼 `id`, `title`, `label`. (2) `tokens` (3) `clean` (4) `HashingTF` → `tf`, `clean`·`tf` 출력 (5) `IDF` → `weight`, `label`·`weight` 출력.
  - 기대: `clean` = [spark, fast, spark, fun] / [python, easy, fun] / [exam, hard] / [exam, long, hard]. `tf` 1행 `(262144,[23087,113503,173558],[1.0,1.0,2.0])`. `weight` 1행 `[0.511, 0.916, 1.833]`, 2행 `[0.511, 0.916, 0.916]`, 3행 `[0.511, 0.511]`, 4행 `[0.511, 0.511, 0.916]`.- 사용자는 답을 `C:\Users\wneh2\Code\practice.ipynb`(시험 실행 환경)에 저장하고 "확인해줘"라고 한다. 그 노트북의 셀과 출력을 읽어 채점한다.
- (12:16 채점 완료 → W21, 고친 답안 12:21 확인 완료: (4) `combineByKey` 평균, (5) `sortByKey(True)`) **문제 6 (5단계 후반, 키별 집계)** — 2026-12-10 11:50 출제. 위치(`ds3_spark_rdd.ipynb`): `_testRdd.reduceByKey(lambda x,y:x+y).collect()` / `groupByKey, reduceByKey, mapValues`, `_marksbyname=_marksRdd\` / `문제 S-3: 성적 합계 및 평균`, `sum_counts = _marksbyname2.combineByKey(` / `문제 3-3`(두 번째), `averageByKey = sum_counts\` / `문제 3-4`(두 번째), `wc=myRdd2\` / `단어빈도 예제`, `flatMap vs map`.
  - 데이터 `"강남,커피,4500"`, `"강남,케이크,6000"`, `"홍대,커피,4000"`, `"홍대,케이크,5500"`, `"강남,커피,5000"`, `"잠실,커피,4800"`, `"홍대,커피,4200"` → `salesRdd2`. (2) 지점별 합계 (3) 상품별 합계 (4) 지점별 평균 (5) `"spark is fast"`, `"spark is fun"`, `"python is fun"` 단어 빈도, 오름차순.
  - 기대: 지점별 강남 15500, 홍대 13700, 잠실 4800 / 상품별 커피 22500, 케이크 11500 / 평균 강남 5166.67, 홍대 4566.67, 잠실 4800.0 / 단어 fast 1, fun 2, is 3, python 1, spark 2.
- (13:00 채점 완료 → W22, 고친 답안 13:15 확인 완료: (5) `cvDf.select('label','features').show(truncate=False)`, (6) `outputCol="tfidf"` + 출력) **문제 7 (6단계 wk14형)** — 2026-12-10 11:50 출제. 위치(`ds6_spark_tran.ipynb`): `(0, "a b c d e spark", 1.0),` / `S.5.14 Pipeline`, `tokenizer = Tokenizer(inputCol="sent", outputCol="words")` / `S.5.4 Tokenizer`, `stop = StopWordsRemover(inputCol="wordsReg", outputCol="nostops")` / `S.5.6 Stopwords`, `cv = CountVectorizer(inputCol="nostops", outputCol="cv", vocabSize=30, minDF=1.0)` / `Spark CountVectorizer`, `cvModel.vocabulary` / `단어 목록을 출력할 수 있다`, `hashTF = HashingTF(inputCol="nostops", outputCol="hash")` / `Spark를 사용한 TF-IDF`, `idf = IDF(inputCol="hash", outputCol="idf")` / `IDF는 estimator이다`.
  - 데이터 `(0, "The movie was really great and fun", 1)`, `(1, "I did not like the movie at all", 0)`, `(2, "Great acting and a great story", 1)`, `(3, "The story was boring and slow", 0)`, 컬럼 `id`, `review`, `label`. (2) `Tokenizer` → `words` (3) `StopWordsRemover` → `nostops` (4) `CountVectorizer` → `features`, `cvModel.vocabulary` (5) `select('label','features').show(truncate=False)` (6) `HashingTF` → `IDF(outputCol="tfidf")`, `label`·`tfidf` 출력.
  - 기대: `nostops` = [movie, really, great, fun] / [like, movie] / [great, acting, great, story] / [story, boring, slow]. 단어 9개(great, story, movie가 앞쪽, 동률은 순서가 달라도 됨). `features` 3행에 great 2.0: `(9,[0,1,8],[2.0,1.0,1.0])`. `tfidf`는 262144 크기 벡터, 값 0.916·0.511·1.022.
- (채점 완료 → W20, 고친 답안 11:54 확인 완료: `salesRdd` 변수에 담아 판정·`filter().count()` 3·`reduce` 31600) **5단계 전반 문제 5 (wk13형 + filter, reduce)** — 2026-12-10 00:06 출제. 개념 1 `parallelize`/`collect`/`take`, 2 `map`·`lambda`·lazy, 3 split → int 파이프라인, 4 `map`에 `def` 함수, 5 `filter`·`count`, 6 `reduce`·통계 함수 설명 후 출제. 위치(`ds3_spark_rdd.ipynb`): `myRdd1 = spark.sparkContext.parallelize(myList)` / `List에서 RDD 생성하기`, `myRdd4.map(lambda x: x.split(","))\` / `이들을 더해보자`, `def mySplit(x):` / `사용자 함수를 이용해서 단어 분리`, `myRdd_spark=myRdd2.filter(lambda line: "Spark" in line)` / `조건에 맞는 문장만 분리`, `myRdd100.reduce(lambda subtotal, x: subtotal + x)` / `입력 데이터를 하나씩 서로 더해서`.
  - 데이터 `"1200, 3"`, `"500, 10"`, `"3000, 2"`, `"800, 5"`, `"2500, 4"`, `"150, 20"`. (1) `myRdd` 생성·`collect()` (2) 매출 = 가격 × 수량, 5000 이상/미만 판정, 매출과 판정 출력 (3) 매출 5000 이상 개수 (4) 전체 매출 합계를 `reduce`로.
  - 기대: 매출 3600, 5000, 6000, 4000, 10000, 3000 / 판정 미만, 이상, 이상, 미만, 이상, 미만 (5000은 "이상") / 개수 3 / 합계 31600.
  - 같이 확인할 것: 문제 4 고친 답안(W19) — `.master("local[*]")`, `spark.conf.get('spark.master')`가 `'local[*]'`(Restart 필요).
  - 맞으면 5단계 후반(Paired RDD: `flatMap`, `reduceByKey`, `groupByKey`·`mapValues`, `sortByKey`, `combineByKey` 평균, 원문 문제 S-3·S-4)으로.
- (채점 완료 → W19) **4단계 문제 4 (wk12형)** — 2026-12-09 23:40 출제. 개념 1 SparkSession 만들기, 2 버전·환경변수 출력, 3 `spark.conf.get` 설명 후 출제. 위치(`ds3_spark_rdd.ipynb`): `myConf=pyspark.SparkConf() # 기본 설정 객체 생성` / `필요한 설정은 SparkSession이 만들어지기 전에`, `!javac -version` / `오류: spark-warehouse 설정`(바로 위), `spark.conf.get('spark.sql.warehouse.dir')` / `spark-warehouse 디렉토리는`. (1) 환경변수 2개를 `sys.executable`로, `spark` 생성(`.master("local[*]")`, `.appName("final")`) (2) `sys.version`, `sys.executable`, 두 환경변수 출력 (3) `spark.version` (4) `!java -version`, `!javac -version` (5) `spark.conf.get('spark.sql.warehouse.dir')`.
  - 기대: Python 3.9.13, `C:\Users\wneh2\Code\env3.9\Scripts\python.exe`, Spark `4.0.4`, java·javac 21.0.6, `file:/C:/Users/wneh2/Code/spark-warehouse`. 한 셀에 여러 값을 쓰면 `print` 필요(W15).
  - (23:50 확인 완료, 전부 정답) 같이 확인할 것: 문제 3-3 고친 답안(W18) — `range(5,30,5)`, `range(20,70,10)`(진행 막대 23), `opt['Return [%]']` 534.22, `stats_rsi['# Trades']` 2(`finalize_trades=True`).
  - 맞으면 5단계 wk13형(RDD)으로.
- (채점 완료 → W18) **3단계 문제 3-3 (wk11형 옆 기능)** — 개념 1 `bt.optimize`, 2 RSI 전략(그래프 `study/img/rsi.png`), 3 샤프 지수 직접 계산, 4 `bt.plot()` 설명 후 출제. 문제 3의 `data`(SK하이닉스 000660, 2025-01-02~2026-10-30), `SmaCross`(10·30, `position.close()`), `bt_b`(commission .002, cash 1000만, `exclusive_orders=True`, `finalize_trades=True`)를 그대로 사용. (1) `opt = bt_b.optimize(n1=range(5,30,5), n2=range(20,70,10), maximize='Return [%]', constraint=lambda param: param.n1 < param.n2)`, `opt._strategy`와 `opt['Return [%]']` 출력 (2) `RsiOscillator`(14, 70, 30) cash 1000만·수수료 0.2% → `stats_rsi`, 누적 수익률·거래 횟수 출력 (3) `data.Close.pct_change()`로 샤프 지수 직접 계산(무위험 3%, 250일) → `sharpe_ratio`.
  - 기대: (1) `SmaCross(n1=5,n2=40)`, 534.22% (2) 43.59%, 거래 1회 (`finalize_trades=True`면 48.61%, 2회) (3) 1.874 (returnYearly 1.483, stdYearly 0.775).
  - 맞히거나 고친 답안이 맞으면 4단계 wk12형(SparkSession·버전)으로.
- (건너뜀: 사용자가 복습 문제를 풀지 않기로 함) **3단계 wk11형 복습 문제 3-2** (문제 3은 W17로 기록. 틀린 것: 슬라이싱 `cel[-5:0]`, 하향 이탈에 `self.sell()`, A/B 뒤바뀜, 표 행·열 반대). 현대차(005380) 2025-03-03~2026-09-30을 fdr로 `data`에. A Buy & Hold, B 이동평균 (5, 20) crossover(하향 이탈 시 현금). cash 500만, 수수료 0.1%, `exclusive_orders=True`. (1) 최근 10거래일 `Close`만 `recent`에 저장·출력 (2) `stats_a`(A), `stats_b`(B) (3) 행 2개(A, B), 열이 전략 이름·누적 수익률·MDD·샤프 지수인 표 `result`.
  - 기대: 386거래일, `recent = data[-10:]['Close']`(첫 값 369500, 마지막 347000). A `Return [%]` 73.80 (`finalize_trades=True`면 75.13), MDD -53.69 (-53.34), Sharpe 0.482 (0.488) / B 83.15, -25.73, 0.655, 거래 11회. B에 `self.sell()`을 쓰면 값이 다름 → 오답.
  - 맞히면 이웃 기능(아래 문제 3 항목의 마지막 줄)으로.
- (참고, 문제 3의 위치와 이웃 기능 목록) **3단계 wk11형 문제 3** 위치(`ds3_stockQuantBacktest.ipynb`): 전략 `from backtesting.test import SMA, GOOG` / `첫 시도: MA 투자전략`, 청산 `self.position.close() #self.close() -> Error` / `RSI가 적정구간 이하`, 보유 확인 `if not self.position:` / `포지션이 없는지 확인`, 실행 `bt = Backtest(sse2010_2024df, SmaCross, commission=.002, cash=1000000, exclusive_orders=True)` / `백테스트 run!`, 지표 이름 `출력 설명`. 표는 `ds3_stockAnalysis.ipynb`의 `_df2=pd.DataFrame({"c1": [1, 2, 3, 4, 5], "c2": [6, 7, 8, 9, 10]})` / `연습: np.where 조건식`.
  - SK하이닉스(000660) 2025-01-02~2026-10-30을 fdr로 `data`에 저장. 전략 A Buy & Hold, 전략 B 이동평균 (10, 30) crossover(상향 돌파 매수, 하향 이탈 시 전량 매도해 현금). 둘 다 cash 1000만, 수수료 0.2%, `exclusive_orders=True`. (1) 두 전략 클래스 (2) `stats_a`, `stats_b` (3) 누적 수익률·MDD·샤프 지수 표 `result` 출력.
  - 기대(기준 풀이: BuyHold는 `next`에서 `if not self.position: self.buy()`, B는 하향 이탈 시 `self.position.close()`): 444거래일. A `Return [%]` 651.36, `Max. Drawdown [%]` -59.22, `Sharpe Ratio` 0.755 / B 379.10, -37.82, 0.924, 거래 6회. (A를 `init`에서 사거나 `trade_on_close`를 쓰면 A 값은 조금 달라질 수 있음. `self.sell()`을 쓰면 B 값이 다름 → 오답.)
  - 맞히면 이웃 기능(샤프 지수 직접 계산 `sharpe_ratio = (returnYearly - riskFreeRate) / stdYearly` / `(4) 위험 조정 수익`, `bt.optimize`, RSI 전략, `bt.plot()`)을 짚고 4단계 wk12형으로.
- 환경 주의: env3.9에는 `pandas_ta`가 없고 `pandas_ta_classic`이 있다. 사용자 지시(2026-12-09)로 `ds3_stockAnalysis.ipynb` 4곳, `ds3_stockQuantBacktest.ipynb` 3곳, `ds3_stockQuantBack.ipynb` 3곳의 `import pandas_ta as ta`를 모두 `import pandas_ta_classic as ta`로 고쳤다(미커밋 → 시험 전 push 필요). 원문이 쓰는 `ta.sma`·`rsi`·`ema`·`bbands`·`macd`·`mom`·`stoch`·`adx`·`ichimoku`, `df.ta.strategy` 모두 그 패키지에 있음을 확인.
- 사용자가 `ds3_stockAnalysis.ipynb` 원문에 자기 풀이 셀을 넣어 커밋·푸시함. 시험 규정("추가 메모 없는 강의자료")과 어긋날 수 있다고 한 번 알렸고, 사용자가 **그대로 두라고 결정**함(2026-12-09) → 건드리지 않는다. 원문 검색어 횟수를 셀 때 이 풀이 셀 때문에 늘어날 수 있으니 주의.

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

- [ ] **W14. (wk9형, 2026-12-09 벼락치기 문제 1)** 현대차(`005380`) 2026-11-01~11-30 일간 주가를 FinanceDataReader로 `hmc`에 저장. (1) `MA5`, `ret`, `logret` 추가 (2) 출력 (3) 첫·마지막 종가로 `simple_total`, `log_total` (4) 누적으로 `simple_col`, `log_col`, 네 값 print.
  - 맞은 부분: `MA5`, `ret`, `logret` 컬럼, 출력.
  - 틀린 부분: 끝 날짜 `'20261201'`(fdr은 끝 날짜 포함 → `'20261130'`, 하루 더하기는 yfinance만), `closeFirst`/`closeLast` 이름을 반대로 넣음(`iloc[0]`이 처음), `log_total = np.log(마지막 - 처음)`(빼기 → NaN, 수익률은 나누기), `simple_col`·`log_col`에 `.iloc[-1]` 누락(W9 반복, 컬럼 전체가 나옴), 네 값 `print` 누락.
  <details><summary>정답</summary>

  ```python
  import FinanceDataReader as fdr
  import numpy as np
  hmc = fdr.DataReader('005380', '20261101', '20261130')
  hmc['MA5'] = hmc.Close.rolling(window=5).mean()
  hmc['ret'] = hmc.Close.pct_change()
  hmc['logret'] = np.log(hmc['Close'] / hmc['Close'].shift(1))
  hmc
  closeFirst = hmc.Close.iloc[0]
  closeLast = hmc.Close.iloc[-1]
  simple_total = closeLast / closeFirst - 1
  log_total = np.log(closeLast / closeFirst)
  simple_col = ((1 + hmc['ret']).cumprod() - 1).iloc[-1]
  log_col = hmc['logret'].cumsum().iloc[-1]
  print(simple_total, simple_col, log_total, log_col)
  ```
  </details>

- [ ] **W15. (wk10형, 2026-12-09 벼락치기 문제 2)** 셀트리온(`068270`) 2026-09-01~10-31을 `cel`에 받아 `ma5`, `ma20`, `position`, `ret`, `retCum`을 추가하고, `cel`을 출력하고, 종가·ma5·ma20 차트를 그려라.
  - 맞은 부분: 수집, 모든 컬럼 계산, 차트(figsize·범례·제목).
  - 틀린 부분: 표 출력용 `cel`을 셀 **중간**에 두고 뒤에 차트 코드를 이어 써서 표가 출력되지 않음. Jupyter는 셀의 마지막 줄 값만 자동 출력한다 → 표 출력과 차트를 다른 셀로 나눈다.
  <details><summary>정답</summary>

  셀 1의 마지막 줄을 `cel`로 끝내고, 차트(`plt.figure(figsize=(12, 6))` ~ `plt.show()`)는 다음 셀에 쓴다.
  </details>

- [ ] **W16. (wk10 이웃 기능, 2026-12-09 문제 2-2)** `cel`의 **최근** 20거래일을 캔들 모양으로, 거래량 포함, 5일·10일 이동평균선, 제목 `"Celltrion"`으로 그려라.
  - 틀린 답: `mpf.plot(cel[:20], ...)` → `[:20]`은 처음 20일이다. 최근 N일은 `[-N:]`. (W12와 같은 실수)
  <details><summary>정답</summary>

  `mpf.plot(cel[-20:], type='candle', volume=True, mav=(5,10), title="Celltrion")`
  </details>

- [ ] **W17. (wk11형, 2026-12-09 벼락치기 문제 3)** SK하이닉스(`000660`) 2025-01-02~2026-10-30을 `data`에 받아, 전략 A(Buy & Hold)와 전략 B(이동평균 10·30 crossover, 하향 이탈 시 전부 팔아 현금)를 cash 1000만, 수수료 0.2%, `exclusive_orders=True`로 백테스트하고, 누적 수익률·MDD·샤프 지수를 행 2개(A, B)짜리 표 `result`로 출력하라.
  - 맞은 부분: 두 전략 클래스의 뼈대, `n1`/`n2`, `Backtest` 인자, `stats['이름']`으로 값 꺼내기.
  - 틀린 부분: 하향 이탈에 `self.sell()`을 쓰고 `self.position.close()`를 주석 처리(공매도가 되어 163.56%, 정답 379.10%), `stats_a`에 crossover·`stats_b`에 Buy & Hold(A/B 뒤바뀜), 표의 키를 `"A"`, `"B"`로 써서 행·열이 반대이고 지표 이름이 없음(`pd.DataFrame`의 키는 열 이름). 복습 2-3에서 `cel[-5:0]`(빈 표, 정답 `cel[-5:]`), `cel[:3]`에 `['Close']` 누락.
  <details><summary>정답</summary>

  ```python
  class BuyHold(Strategy):
      def init(self):
          pass
      def next(self):
          if not self.position:
              self.buy()

  class SmaCross(Strategy):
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

  stats_a = Backtest(data, BuyHold, commission=.002, cash=10000000, exclusive_orders=True).run()
  stats_b = Backtest(data, SmaCross, commission=.002, cash=10000000, exclusive_orders=True).run()
  result = pd.DataFrame({
      '전략': ['A: Buy & Hold', 'B: SMA(10, 30) crossover'],
      '누적 수익률 (%)': [stats_a['Return [%]'], stats_b['Return [%]']],
      'MDD (%)': [stats_a['Max. Drawdown [%]'], stats_b['Max. Drawdown [%]']],
      '샤프 지수': [stats_a['Sharpe Ratio'], stats_b['Sharpe Ratio']]
  })
  result
  ```
  </details>

- [ ] **W18. (wk11형 옆 기능, 2026-12-09 벼락치기 문제 3-3)** 문제 3의 `bt_b`를 `n1` 5~25(5 간격), `n2` 20~60(10 간격), `n1 < n2`, 누적 수익률 최대로 최적화해 `opt`에 저장하고 최적 조합과 누적 수익률을 출력하라. RSI 전략(14, 70, 30)을 cash 1000만, 수수료 0.2%로 실행해 `stats_rsi`에 저장하고 누적 수익률과 거래 횟수를 출력하라. `data` 종가의 일별 수익률로 샤프 지수를 직접 계산하라(무위험 3%, 250일).
  - 맞은 부분: `maximize`, `constraint`, `RsiOscillator` 클래스 전체, 샤프 지수 직접 계산(1.874).
  - 틀린 부분: `range(5,25,5)`, `range(20,60,10)`으로 써서 25와 60이 빠짐(`range`의 끝 값은 포함되지 않음. 조합 15개, 정답 23개). `opt['Return [%]']` 출력 누락, 거래 횟수 `stats_rsi['# Trades']` 누락(이름을 몰라 `stats_rsi['']`로 비워 둠).
  <details><summary>정답</summary>

  ```python
  opt = bt_b.optimize(n1=range(5,30,5),
                      n2=range(20,70,10),
                      maximize='Return [%]',
                      constraint=lambda param: param.n1 < param.n2)
  print("최적화된 매개변수 조합:", opt._strategy)
  print(opt['Return [%]'])

  print(stats_rsi['Return [%]'])
  print(stats_rsi['# Trades'])
  ```
  </details>

- [ ] **W19. (wk12형, 2026-12-10 벼락치기 문제 4)** 환경변수 두 개를 현재 Python 경로로 설정하고, 실행 위치는 "쓸 수 있는 모든 코어", 앱 이름은 `"final"`인 SparkSession을 `spark`에 저장하라. Python·Spark·java·javac 버전과 spark-warehouse 위치를 출력하라.
  - 맞은 부분: 환경변수, `.appName("final")`, 버전 출력 전부, `spark.conf.get('spark.sql.warehouse.dir')`.
  - 틀린 부분: `.master("local")`로 씀(코어 1개). 모든 코어는 `local[*]`. 고친 뒤에는 `getOrCreate()` 때문에 Kernel → Restart를 해야 적용된다.
  <details><summary>정답</summary>

  ```python
  spark = pyspark.sql.SparkSession\
      .builder\
      .master("local[*]")\
      .appName("final")\
      .config(conf=myConf)\
      .getOrCreate()
  spark.conf.get('spark.master')   # 'local[*]'
  ```
  </details>

- [x] **W20. (wk13형, 2026-12-10 벼락치기 문제 5)** `"1200, 3"`, `"500, 10"`, `"3000, 2"`, `"800, 5"`, `"2500, 4"`, `"150, 20"`(가격, 수량)으로 RDD `myRdd`를 만들고, map 파이프라인으로 매출(가격 × 수량)과 5000 이상/미만 판정을 출력하고, 5000 이상인 개수와 전체 매출 합계(`reduce`)를 구하라.
  - 맞은 부분: RDD 생성·`collect()`, split → int 곱하기, `judge` 함수.
  - 틀린 부분: 매출 계산 결과를 변수에 담지 않고 판정·합계를 원래 `myRdd`(문자열)에 함(`myRdd.map(judge)`, `myRdd.sum()` → `TypeError: ... 'int' and 'str'`). `ret`에 `collect()`를 안 붙여 RDD 이름만 출력. `filter`·`count` 비어 있음. 합계를 `reduce`가 아닌 `sum()`으로 씀. 사용자가 정답 코드를 요청함.
  <details><summary>정답</summary>

  ```python
  myList = ["1200, 3", "500, 10", "3000, 2", "800, 5", "2500, 4", "150, 20"]
  myRdd = spark.sparkContext.parallelize(myList)
  myRdd.collect()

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

  salesRdd.filter(lambda x: x >= 5000).count()        # 3
  salesRdd.reduce(lambda subtotal, x: subtotal + x)   # 31600
  ```
  </details>

- [x] **W21. (키별 집계, 2026-12-10 벼락치기 문제 6)** `"강남,커피,4500"`, `"강남,케이크,6000"`, `"홍대,커피,4000"`, `"홍대,케이크,5500"`, `"강남,커피,5000"`, `"잠실,커피,4800"`, `"홍대,커피,4200"`으로 `salesRdd2`를 만들고 (4) 지점별 매출 평균을 구해 출력하라. (5) `"spark is fast"`, `"spark is fun"`, `"python is fun"`의 단어별 빈도를 단어 순서(오름차순)로 정렬해 출력하라.
  - 맞은 부분: RDD 생성, 지점별 합계, 상품별 합계, 단어 빈도 계산(`flatMap` → `map` → `reduceByKey`).
  - 틀린 부분: (4) `collect()`까지 붙인 합계 결과 `salesbyname`(list, 이미 합친 값)에 `combineByKey`를 써서 `AttributeError: 'list' object has no attribute 'combineByKey'`. 평균은 `reduceByKey`·`collect()` 전의 `(지점, 금액)` RDD에서 시작해야 함. 평균 출력 줄도 없음. (5) `sortByKey(True)` 빠짐.
  <details><summary>정답</summary>

  ```python
  salesbyname2 = salesRdd2\
      .map(lambda x: x.split(','))\
      .map(lambda x: (x[0], int(x[2])))

  sum_counts = salesbyname2.combineByKey(
      (lambda x: (x, 1)),
      (lambda acc, value: (acc[0]+value, acc[1]+1)),
      (lambda acc1, acc2: (acc1[0]+acc2[0], acc1[1]+acc2[1]))
  )

  averageByKey = sum_counts\
      .map(lambda x: (x[0], x[1][0]/x[1][1]))\
      .collect()

  for i in averageByKey:
      print(i[0], i[1])        # 강남 5166.67, 홍대 4566.67, 잠실 4800.0

  senRdd\
      .flatMap(lambda x: x.split())\
      .map(lambda x: (x, 1))\
      .reduceByKey(lambda x, y: x+y)\
      .sortByKey(True)\
      .collect()               # [('fast', 1), ('fun', 2), ('is', 3), ('python', 1), ('spark', 2)]
  ```
  </details>

- [x] **W22. (wk14형, 2026-12-10 벼락치기 문제 7)** `(0, "The movie was really great and fun", 1)`, `(1, "I did not like the movie at all", 0)`, `(2, "Great acting and a great story", 1)`, `(3, "The story was boring and slow", 0)`으로 `df`(컬럼 `id`, `review`, `label`) → `words` → `nostops` → `features`를 만든 뒤 (5) `label`, `features` 컬럼만 잘리지 않게 출력하라. (6) `nostops`로 TF-IDF를 구해 `tfidf` 컬럼에 넣고 `label`, `tfidf`만 출력하라.
  - 맞은 부분: `createDataFrame`, `Tokenizer`, `StopWordsRemover`, `CountVectorizer` fit/transform, `cvModel.vocabulary`, `HashingTF`·`IDF` fit/transform 흐름.
  - 틀린 부분: (5) 주석만 쓰고 `select(...).show(truncate=False)` 코드 없음. (6) 원문 그대로 `outputCol="idf"`(문제는 `tfidf`), 출력 줄 없음.
  <details><summary>정답</summary>

  ```python
  cvDf.select('label', 'features').show(truncate=False)

  from pyspark.ml.feature import HashingTF, IDF
  hashTF = HashingTF(inputCol="nostops", outputCol="hash")
  hashDf = hashTF.transform(stopDf)
  idf = IDF(inputCol="hash", outputCol="tfidf")
  idfModel = idf.fit(hashDf)
  idfDf = idfModel.transform(hashDf)
  idfDf.select('label', 'tfidf').show(truncate=False)
  ```
  </details>
