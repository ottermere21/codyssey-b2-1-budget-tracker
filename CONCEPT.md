목차
- [1. 제너레이터 스트리밍 (Generator Streaming)](#1-제너레이터-스트리밍-generator-streaming)
- [2. 'yield'](#2-yield)
- [3. 데코레이터 (Decorator)](#3-데코레이터-decorator)  
- [4. JSONL, CSV](#4-jsonl-csv)
- [5. CRUD](#5-crud)
- [6. Stack Trace](#6-stack-trace)
- [7. 모델, 저장소, 서비스, CLI의 structure](#7-모델-저장소-서비스-cli의-structure)


------


## 1. 제너레이터 스트리밍 (Generator Streaming)
데이터를 조각 단위(한 줄)씩 처리하는 방식

- 한 번에 다 읽는 방식
    - 데이터 전체가 메모리(RAM)에 올라감
    - 데이터가 조금이라도 많아지면 -> MemoryError 발생
    - 상위 5개(--limit 5)만 보고 싶어도 파일 끝까지 다 읽어야 함

- 제너레이터 스트리밍 방식
    - yield가 실행되면 데이터를 하나 건내주고 함수 실행이 잠깐 pause됨
    - 호출하는 쪽에서 다음 데이터를 요구할 때, 다음 줄을 읽음

- 장점
    1. **메모리 절약** (공간 복잡도: O(1)): 데이터가 10건이든, 100만건이든 메모리에는 항상 현재 처리 중인 1줄만 올라감
    2. **빠른 초기 응답 속도**: 파일 전체 파싱이 끝날 때까지 화면이 멈춰져있지 않고, 첫번째 줄을 읽자마자 바로 콘솔 출력 가능
    3. `--limit` 옵션 처리 시 극대화: 5개만 조회하고 싶으념 5개만 `yield`로 받아 출력하여 즉시 파일 읽기를 끝낼 수 있음


## 2. `yield`
파이썬에서 값을 밖으로 하나 던져주고, 그 자리에 잠시 멈춰 대기하는 키워드

- return VS yield
| 구분    | **return**                  | **yield**                           |
| :----- | :----------------------- | :------------------------------- |
| 행동    | 값을 돌려주고 함수 **종료**       | 값을 돌려주고 **일시 정지**               |
| 상태    | 함수의 지역 변수, 진행 위치 전부 사라짐 | 어디까지 실행했는지 상태 기억함               |
| 다음 호출 | 다시 호출하면 **처음**부터        | 다시 호출하면 **멈췄던 줄의 다음줄**부터 이어서 실행 |
| 비유    |                         |                                 |


## 3. 데코레이터 (Decorator)
기존 함수를 수정하지 않고, 앞뒤로 추가 기능(장식)을 덧붙여주는 문법.

- 함수 위에 `@데코레이터이름` 형태로 붙임

```
import time
# 1. 포장지(데코레이터) 만들기
def timer(func):
    def wrapper(*args, **kwargs):
        start = time.time()
        
        result = func(*args, **kwargs)  # 원래 함수 실행!
        
        print(f"[{func.__name__}] 실행 시간: {time.time() - start:.4f}초")
        return result
    return wrapper

# 2. 필요한 함수 위에 @ 붙이기 (장식하기)
@timer
def add_transaction():
    # 이제 순수한 '핵심 로직'만 남음!
    print("거래 추가 완료")

@timer
def search_transactions():
    print("거래 검색 완료")

```


## 4. JSONL, CSV
### 4.1 JSONL (JSON Lines)
한 줄마다 독립된 하나의 완결된 JSON 객체를 저장하는 포맷 (줄바꿈 \n 기준)

- JSON과의 차이점
    - JSON은 전체 파일이 [로 시작해서 ]로 끝나는 거대한 배열임
    - 파일 전체를 다 읽기 전까지는 파싱(해석) 못 함
    - JSONL은 한 줄 자체가 완전한 JSON이기 때문에 파일 전체를 안읽더라도, 한 줄씩 읽어서 바로 객체로 변환할 수 있음

- 장점
    - 태그 리스트(`tags: [...]`) 같은 중첩 데이터 구조를 깔끔하게 저장 가능
    - 제너레이터 스트리밍과 찰떡궁합
        - Why? 한 줄 읽고 yield, 한 줄 읽고 yield

### 4.2 CSV


### 4.3 프로젝트 내
1. 내부 영구 데이터 저장소 = JSONL
- 선택 이유: 
    - 거래 데이터에 태그 리스트 같은 복잡한 데이터가 들어가기 때문
    - 제너레이터 스트리밍으로 한 줄씩 안전하게 읽기쓰기에 최적화되어있음
-  `./data/transactions.jsonl` (거래 내역)
   `./data/categories.jsonl` (카테고리 목록)
   `./data/budgets.jsonl` (월별 예산)
- `python -m budget_app export --out result.csv`
  `python -m budget_app import --from data.csv`


2. 외부 데이터 가져오기/내보내기 = CSV
- 선택 이유:
    - 사용자의 엑셀 시트를 가져오고, 내보내기 쉽기 때문(호환성)

- 단점
    - CSV는 모든 데이터를 문자로 저장하기 때문에 만약 금액과 같은 정수는 한 번 더 변환해줘야 함.

| 구분 | CSV | JSONL |
| :--- | :--- | :--- |
| **형식** | 콤마(`,`)로 구분된 표 형태 | 한 줄당 온전한 JSON 1개 |
| **복잡한 데이터** | 리스트/객체 저장하기 번거로움 | 리스트(`["a", "b"]`), 딕셔너리 쉽게 저장 가능 |
| **스트리밍 처리** | 가능하지만 파싱 규칙 까다로움 | 한 줄씩 읽어 `json.loads()` 하면 끝 |
| **호환성** | 엑셀에서 바로 열림 | 엑셀에서 바로는 안 열림 (텍스트 에디터나 전용 도구 필요) |


## 5. CRUD
- CREATE
- READ
- UPDATE
- DELETE



## 6. Stack Trace
- 프로프램 실행 중 에러가 발생했을 때, 에러가 터진 지점까지 어떤 함수들이 어떤 순서로 호출되었는지를 역순으로 기록한 호출 경로(Call Stack) 목록
    - 역순: 실행순으로 스택에 넣었다가 하나씩 빼기 때문에


## 7. 'list --limit 2'동작 단계
- 최신 순으로 2개의 데이터만 보려고 함. 이 때, 전체 파일을 `.reverse()`를 통해서 역순으로 변경XXX
    - 파일이 커지면 시간이 오래 걸리게 되고, 메모리에 전체 다 안올라감? 
- 동작 단계
    1. 파일 끝으로 포인터 이동: 파일을 바이너리모드('rb')로 연 뒤, 파일 포인터를 파일의 가장 끝 위치(os.SEEK_END)로 이동
    2. 역방향 바이트 탐색 및 줄바꿈(\n) 감지: 포인터를 끝에서 앞쪽으로 한 바이트씩/고정된 작은 청크 단위로 이동시키며 \n의 바이트 오프셋을 찾음
    3. 단일 라인 추출 및 디코딩: 두 개의 연속된 줄바꿈 사이(또는 마지막 줄바꿈 문자와 파일 끝 사이)의 바이트 구간이 특정 되면, 해당 구간만 읽어 UTF-8 문자열로 디코딩
    4. JSON 파싱 및 yield 반환: 추출된 한 줄을 json.loads()로 파싱하여 Transaction 객체로 변환한 뒤 제너레이터(yield)를 통해 호출부로 즉시 전달
    5. 반복 및 조기 종료: 호출부에서 다음 데이터가 필요할 때마다 2~4단계를 반복하여 이전 줄을 역순으로 읽음. 2개의 최신 내역만 요청받은 경우, 2번째 객체가 yield된 직후 스캔을 멈추고 파일 닫음
- 이런 방식을 통해 100만건 데이터가 쌓여도, 전체 데이터를 리스트에 담에 `.reverse()` 수행할 필요 없이, 필요한 개수만큼만 뒤에서 부터 잘라 읽어 시간,메모리 절약 가능

---

### 7.1 `stream_all`, `list_transactions`, `cmd_list` 실제 코드 실행 흐름

[repository.py](file:///Users/ys/Desktop/STUDY/Codyssey/codyssey-b2-1-budget-tracker/budget_app/repository.py#L110-L118)의 `stream_all`과 [service.py](file:///Users/ys/Desktop/STUDY/Codyssey/codyssey-b2-1-budget-tracker/budget_app/service.py#L90-L100)의 `list_transactions`, 그리고 이를 호출하는 [cli.py](file:///Users/ys/Desktop/STUDY/Codyssey/codyssey-b2-1-budget-tracker/budget_app/cli.py#L114-L124)의 `cmd_list`가 실제로 **탁구공을 주고받듯** 어떻게 번갈아 실행되는지 따라가 보겠습니다.

#### 관련 코드 나란히 보기

```python
# 1. repository.py (L110-118)
def stream_all(self, reverse: bool = False) -> Generator[Transaction, None, None]:
    line_gen = reverse_readline_generator(self.file_path) if reverse else forward_readline_generator(self.file_path)
    for line in line_gen:                    # (R1) 줄 제너레이터에게 다음 1줄 요청
        try:
            data = json.loads(line)
            yield Transaction.from_dict(data) # (R2) Transaction 1개 건네고 일시 정지!
        except (json.JSONDecodeError, KeyError, ValueError):
            continue

# 2. service.py (L90-100)
def list_transactions(self, limit: int = 20) -> Generator[Transaction, None, None]:
    if limit <= 0:
        raise ValidationError(...)
    count = 0
    for tx in self.tx_repo.stream_all(reverse=True):  # (S1) stream_all에게 다음 1건 요청
        yield tx                                      # (S2) 호출자에게 1건 건네고 일시 정지!
        count += 1                                    # (S3) 다음 요청 오면 여기서 재개
        if count >= limit:
            break                                     # (S4) limit 채우면 종료!

# 3. cli.py (L116-117)
limit = args.limit if args.limit is not None else 20
transactions = list(self.service.list_transactions(limit=limit))  # (C1) 값을 하나씩 끝까지 요구
```

#### `limit = 2`일 때 단계별 실행 추적

##### 0단계: 준비만 해두는 시점 (파일 읽기 시작 안 함)
- `cli.py`에서 `self.service.list_transactions(limit=2)`를 호출하면, 안에 `yield`가 있기 때문에 **함수 본문은 한 줄도 실행되지 않고** 제너레이터 객체만 만들어집니다.
- `list(...)`가 내부적으로 첫 번째 값을 꺼내기 위해 `next()`를 호출하는 순간 비로소 실행이 시작됩니다.

##### 1단계: 첫 번째 거래(`TX-000010`) 꺼내기
1. **(S1)** `list_transactions`가 `stream_all(reverse=True)`에게 첫 번째 `tx`를 달라고 요청합니다.
2. **(R1)** `stream_all`이 `reverse_readline_generator`에게 파일 맨 끝에서 첫 번째 줄을 달라고 요청합니다. (이때 파일 끝부분 8KB만 읽고 첫 줄 문자열을 얻음)
3. **(R2)** `stream_all`이 `json.loads(line)` → `Transaction.from_dict(data)`로 첫 번째 객체를 만든 뒤 `yield`를 만나 **값을 `list_transactions`에 건네주고 `stream_all`은 그 줄(L116)에 책갈피를 꽂고 일시 정지**합니다.
4. **(S2)** `list_transactions`는 받은 `tx`를 `yield tx`로 `cli.py`의 `list(...)`에 건네주고 **자기 자신도 L97에 책갈피를 꽂고 일시 정지**합니다. (`count`는 아직 `0`)

##### 2단계: 두 번째 거래(`TX-000009`) 꺼내기
1. `cli.py`의 `list(...)`가 결과 리스트에 `TX-000010`을 넣고, **"다음 거 하나 더 줘!"**라고 요청합니다.
2. **(S3)** `list_transactions`가 아까 멈췄던 L97 바로 다음 줄(`count += 1`)부터 실행을 재개합니다. `count`가 `1`이 되고 `1 >= 2`는 거짓이므로 `for`문의 다음 바퀴로 돌아갑니다.
3. **(S1)** `list_transactions`가 다시 `stream_all`에게 **"다음 거 줘!"**라고 요청합니다.
4. **(R1 → R2)** `stream_all`은 아까 멈췄던 L116 바로 다음부터 재개해 `for line in line_gen:`의 다음 바퀴를 돕니다. `reverse_readline_generator`에서 두 번째 줄을 받아 `Transaction`으로 만든 뒤 다시 `yield`하고 **일시 정지**합니다.
5. **(S2)** `list_transactions`가 두 번째 `tx`를 `cli.py`에 건네주고 다시 **일시 정지**합니다.

##### 3단계: `limit = 2` 도달 및 조기 종료
1. `cli.py`의 `list(...)`가 `TX-000009`를 담고, 또 **"다음 거 줘!"**라고 요청합니다.
2. **(S3)** `list_transactions`가 L97 다음 줄부터 재개해 `count += 1`을 실행합니다. 이제 `count`는 `2`가 됩니다.
3. **(S4)** `if count >= limit:` (`2 >= 2`)가 참이 되어 **`break`**가 실행되고, `list_transactions` 함수가 끝납니다(`StopIteration` 발생).
4. **결과**: `stream_all`과 `reverse_readline_generator`는 **세 번째 줄을 요청받지 못했으므로 나머지 수만 줄의 파일 내용은 아예 읽지도 않고** 제너레이터가 닫힙니다.

#### 한 줄 요약
`stream_all`은 **파일의 JSON 한 줄을 `Transaction` 객체 1개로 바꿔서 멈추는 역할**, `list_transactions`는 **그걸 `limit`번만 받아서 넘기고 `break`로 파이프라인을 끊는 역할**을 합니다. 둘 다 `yield`로 연결되어 있기 때문에, 10만 줄짜리 파일이어도 `limit 2`면 딱 **2줄만 파싱하고 즉시 끝납니다.**




------

- 파일 전체를 한번에 로드하지 않고 제너레이터 기반 스트리밍 처리로 구현한 이유
    - 메모리 효율성
    - --ㅣimit 5의 경우

