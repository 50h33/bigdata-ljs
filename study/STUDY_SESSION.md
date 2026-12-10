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
