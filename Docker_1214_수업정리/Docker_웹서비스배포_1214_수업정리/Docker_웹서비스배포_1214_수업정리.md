# 2026-12-14 Docker를 활용한 웹 서비스 배포

과정 목표: Docker로 FastAPI 서비스를 컨테이너화하고, AI 모델(LLM)을 안정적으로 서빙할 수 있는 아키텍처를 구축한다.

오늘의 큰 줄기

1. Docker 기초 복습 (Dockerfile, Image, Container)
2. Docker Compose와 볼륨 (FastAPI + MySQL 배포)
3. Redis 기초 (key-value, 리스트 큐, Pub/Sub)
4. 모델 서빙 동시성 문제와 해결 (FastAPI → Queue → Worker → Pub/Sub)

> (보충) 표시가 붙은 부분은 수업 자료 외에 이해를 돕기 위해 덧붙인 내용입니다.

---

## 목차

1. [Docker 기초](#1-docker-기초)
2. [Docker Compose](#2-docker-compose)
3. [볼륨(Volume)](#3-볼륨volume)
4. [Redis](#4-redis)
5. [모델 서빙 동시성 문제](#5-모델-서빙-동시성-문제)
6. [해결 아키텍처: Queue + Worker + Pub/Sub](#6-해결-아키텍처-queue--worker--pubsub)
7. [실습 코드](#7-실습-코드)
8. [실행과 확인](#8-실행과-확인)
9. [오늘 만난 오류 모음](#9-오늘-만난-오류-모음)
10. [용어 정리](#10-용어-정리)

---

## 1. Docker 기초

### 1-1. Docker란?

애플리케이션과 실행 환경을 함께 묶어서 배포하는 도구다.

- 어디서나 동일한 환경에서 실행된다.
- OS 위에서 격리된 실행 환경을 제공한다.
- "제 컴퓨터에서는 되는데요" 문제를 해결한다.
- 핵심: 실행 환경을 코드(파일)로 만든다.

왜 필요한가? 개발자 A는 Python 3.11, 개발자 B는 3.9, 서버는 3.8이면 같은 코드라도 다르게 동작할 수 있다. Docker는 환경을 파일로 고정하고, 그 파일만 공유하면 누구나 같은 환경에서 실행할 수 있게 해준다.

### 1-2. 핵심 개념: Image와 Container

![Docker 기본 흐름](images/01_docker_flow.png)

| 개념 | 설명 | 비유 |
|---|---|---|
| Image | 실행 환경의 설계도. OS + 라이브러리 + 앱 코드. 정적인 파일 | 붕어빵 틀 |
| Container | 이미지를 실제로 실행한 것. 독립된 프로세스 | 붕어빵 |

기본 흐름: Dockerfile 작성 → Image 빌드 → Container 실행 → 앱 동작 → 컨테이너 종료/삭제

### 1-3. Dockerfile

이미지를 만들기 위한 스크립트다. 어떤 OS(베이스 이미지)를 쓰고, 어떤 라이브러리를 설치하고, 어떤 명령으로 실행할지 적는다.

```dockerfile
FROM python:3.13-slim                  # 베이스 이미지
WORKDIR /app                           # 컨테이너 안 작업 폴더
COPY . .                               # 내 폴더 파일 → 컨테이너로 복사
RUN pip install -r requirements.txt    # 빌드할 때 실행 (설치)
CMD ["fastapi", "run"]                 # 컨테이너가 시작될 때 실행
```

| 명령 | 의미 | 실행 시점 |
|---|---|---|
| FROM | 베이스 이미지 | 빌드 |
| WORKDIR | 컨테이너 내 작업 디렉토리 | 빌드 |
| COPY | 파일 복사 | 빌드 |
| RUN | 설치 명령 | 빌드 |
| CMD | 컨테이너 시작 시 실행할 명령 | 실행(run) |

(보충) `CMD`와 `[` 사이에는 반드시 띄어쓰기가 필요하다. `CMD["python", ...]`로 붙여 쓰면 `unknown instruction: CMD["python",` 에러가 난다. 오늘도 이 실수가 나왔다(9장 참고).

### 1-4. 기본 명령어

```bash
docker run -it python:3.10-slim bash     # 이미지로 컨테이너 실행 + 안으로 접속
docker build -t myapp .                  # 현재 폴더의 Dockerfile로 myapp 이미지 생성
docker run -p 8000:8000 -d --rm myapp    # myapp 이미지를 컨테이너로 실행
docker images                            # 로컬 이미지 목록
docker ps                                # 실행 중인 컨테이너 목록
docker stop <컨테이너명 or ID>            # 중지
docker rm <컨테이너명 or ID>              # 삭제
```

- `-p <내 컴퓨터 포트>:<컨테이너 내부 포트>`: 포트 연결
- `-d`: 백그라운드(detached) 실행
- `--rm`: 컨테이너가 종료되면 자동 삭제
- `-it`: 터미널로 상호작용 (interactive + tty)

---

## 2. Docker Compose

### 2-1. 왜 필요한가?

현실적인 웹 서비스는 여러 부품으로 이루어진다.

- API 서버: FastAPI
- DB: MySQL, PostgreSQL
- Redis: 캐싱, 큐, Pub/Sub
- Nginx: Reverse Proxy
- AI 추론 서버: 모델 서빙 전용

이걸 전부 `docker run`으로 따로 띄우면 네트워크 설정이 복잡하고, 실행 순서를 신경 써야 하고, 관리가 어렵다.

Docker Compose는 여러 컨테이너를 하나의 서비스처럼 관리하는 도구다.

- 여러 컨테이너를 한 번에 실행/중지
- 컨테이너 실행 구조를 코드(yml)로 정의
- 실행 순서 관리(`depends_on`)
- 자동 네트워크 구성: 컨테이너끼리 서비스 이름으로 통신 (`db`, `redis`)

### 2-2. 오늘 만든 구성

![compose 구성](images/05_compose_arch.png)

| 서비스 | 역할 | 이미지 |
|---|---|---|
| api | 사용자 요청 받기·응답 (FastAPI) | `./api`의 Dockerfile로 빌드 |
| db | 데이터 저장 (MySQL) | `mysql:8.0` |
| redis | 대기열(Queue)과 채널(Pub/Sub) | `redis:8` |
| worker | Llama 모델 추론 전담 | `./worker`의 Dockerfile로 빌드 |

(보충) 밖(내 컴퓨터)에서는 `localhost:포트`로 접속하고, 컨테이너끼리는 서비스 이름이 주소가 된다. 그래서 코드 안에서 DB 주소는 `db:3306`, Redis 주소는 `redis://redis:6379`가 된다.

### 2-3. Compose 명령어

```bash
docker compose up -d            # yml의 모든 서비스를 백그라운드로 실행
docker compose up -d --build    # 이미지를 다시 빌드하고 실행 (Dockerfile·패키지 바꿨을 때)
docker compose ps               # 서비스 상태 확인
docker compose logs -f          # 로그 계속 보기 (worker만: logs -f worker)
docker compose down             # 모든 컨테이너 중지 + 삭제
docker exec -it docker-db-1 bash        # 컨테이너 안으로 접속
docker compose exec redis redis-cli     # (보충) 서비스 이름으로 바로 접속
```

(보충) 컨테이너 이름은 `<폴더명>-<서비스명>-<번호>` 규칙으로 만들어진다. 폴더가 `docker`라서 `docker-db-1`, `docker-redis-1`이 된다.

### 2-4. MySQL 컨테이너 접속 (지난 시간 복습)

```bash
docker exec -it docker-db-1 bash
mysql -u root -p          # 비밀번호: compose의 MYSQL_ROOT_PASSWORD 값 (password)
```

```sql
USE fastapi;              -- MYSQL_DATABASE 값
CREATE TABLE user (
  id INT PRIMARY KEY AUTO_INCREMENT,
  name VARCHAR(50)
);
INSERT INTO user (name) VALUES ('alex'), ('bob'), ('chris');
```

FastAPI에서 DB 연결 주소는 `mysql+pymysql://root:password@db:3306/fastapi`처럼 호스트 자리에 서비스 이름 `db`를 쓴다.

---

## 3. 볼륨(Volume)

### 3-1. 데이터 유실 문제

`docker compose down`을 하면 컨테이너가 삭제되고, 컨테이너 안에 저장된 데이터도 함께 사라진다. 다시 up하면 `(1146, "Table ... doesn't exist")` 에러가 난다.

![볼륨](images/02_volume.png)

볼륨은 데이터 디렉토리를 컨테이너 밖 저장소에 연결하는 방식이다. 컨테이너가 삭제되어도 데이터는 볼륨에 남는다.

```yaml
  db:
    image: mysql:8.0
    volumes:
      - local_db:/var/lib/mysql   # 볼륨이름:컨테이너 안 경로

volumes:            # 맨 아래에 볼륨 이름 선언
  local_db:
```

### 3-2. 볼륨의 3가지 활용

![볼륨 활용](images/03_volume_uses.png)

1. 데이터 유지: `local_db:/var/lib/mysql` (이름 있는 볼륨)
2. 코드 동기화: `./api:/app` (내 폴더를 컨테이너 폴더에 연결, bind mount). 코드를 고치면 재빌드 없이 컨테이너에 바로 반영된다. `--reload`와 함께 쓰면 서버도 자동 재시작된다.
3. 큰 모델 연결: `./worker:/app` 안의 `models/` 폴더

### 3-3. 큰 모델은 이미지에 넣지 않는다

![모델 볼륨](images/04_model_volume.png)

Llama 모델 파일(gguf, 약 1GB)을 이미지에 넣으면 빌드가 느리고 이미지가 무거워진다. 그래서

- `.dockerignore`에 `models/`를 적어서 빌드할 때 이미지에서 제외하고
- 실행할 때 볼륨으로 연결해서 컨테이너가 읽을 수 있게 한다.

```bash
echo "models/" >> worker/.dockerignore
```

`.dockerignore`는 이미지를 빌드할 때 포함하지 않을 파일·폴더를 지정하는 파일이다. `.gitignore`의 Docker 버전이라고 생각하면 된다.

---

## 4. Redis

### 4-1. Redis란?

Redis = Remote Dictionary Server

- key:value 형태로 데이터를 RAM(메모리)에 저장하는 저장소
- 장점: 읽고 쓰기가 매우 빠르다.
- 단점: 휘발성(전원이 꺼지면 사라질 수 있음). 메모리 용량에 한계가 있다.
- Queue, Pub/Sub 같은 메시징 패턴을 지원한다.

오늘은 FastAPI 서버와 Inference Worker 사이를 이어 주는 중간 매개체로 쓴다. 필요한 조건(대기열, Pub/Sub, 비동기 처리)을 Redis가 모두 지원한다.

### 4-2. Compose에 Redis 추가 + 접속

```yaml
  redis:
    image: redis:8
    ports:
      - "6379:6379"
```

```bash
docker exec -it docker-redis-1 bash     # ① 컨테이너(리눅스)로 접속
redis-cli                               # ② 그 안에서 Redis로 접속
127.0.0.1:6379>                         # 이 프롬프트가 보이면 성공
```

처음에는 컨테이너로 접속했고(`root@...:/data#`), `redis-cli`로 Redis에 접속한 것이다. `Ctrl + D`나 `exit`을 누르면 한 단계씩 빠져나온다.

### 4-3. 기본 명령 (보충)

```
SET name jisu        # 저장
GET name             # 조회 → "jisu"
INCR count           # 숫자 1 증가 (없으면 0에서 시작)
DEL name             # 삭제
```

### 4-4. 리스트로 만드는 대기열(Queue)

![Redis 큐](images/08_redis_queue.png)

```
LPUSH task_queue "task1"    # 왼쪽에 넣기
LPUSH task_queue "task2"
RPOP task_queue             # 오른쪽에서 꺼내기 → "task1"
BRPOP task_queue 0          # 비어 있으면 들어올 때까지 대기 (0 = 무한 대기)
```

- LPUSH + RPOP = 먼저 넣은 게 먼저 나온다 → FIFO(선입선출)
- 캐치테이블 웨이팅, 키오스크 주문처럼 대기열은 일을 순서대로 쌓아두는 구조다.
- `BRPOP`의 B는 Blocking. worker는 `while True` 안에서 BRPOP으로 기다리기만 하면 된다.

### 4-5. Pub/Sub (발행/구독)

터미널 두 개를 띄워서 실습했다.

```
# 왼쪽 터미널 (구독자)
SUBSCRIBE news

# 오른쪽 터미널 (발행자)
PUBLISH news "hello"      # → (integer) 1  = 받은 구독자 수
```

왼쪽 터미널에 `hello`가 바로 나타난다.

### 4-6. Queue와 Pub/Sub의 차이

![Queue vs Pub/Sub](images/09_queue_vs_pubsub.png)

| | Queue (리스트) | Pub/Sub (채널) |
|---|---|---|
| 메시지 1개를 받는 쪽 | 1명 (먼저 꺼낸 worker) | 구독 중인 모두 |
| 저장 | 꺼낼 때까지 저장됨 | 저장 안 됨, 듣고 있을 때만 받음 |
| 오늘의 용도 | api → worker로 일 나눠 주기 | worker → api로 결과 돌려주기 |

---

## 5. 모델 서빙 동시성 문제

### 5-1. 웹 서버는 동시에 여러 요청을 처리해야 한다

FastAPI 서버에는 여러 사용자의 요청(회원가입 1, 회원가입 2 …)이 동시에 들어온다. 수업에서 "두 요청이 들어오면 어떻게 처리될까?"라는 질문이 나왔다.

1. 순서대로 된다
2. 비동기로 동시에 된다
3. 핸들러가 동기식/비동기식인지에 따라 다르다

(보충) 정답에 가까운 것은 3번이다. FastAPI는 비동기 프레임워크이고, 핸들러 종류에 따라 동시 처리 방식이 다르다.

- `async def` 핸들러: 하나의 이벤트 루프에서 실행된다. `await`로 기다리는 동안 다른 요청에 실행권을 넘겨서 동시에 처리한다.
- `def` 핸들러: FastAPI가 별도 스레드(스레드풀)에서 실행해서 동시에 처리한다.
- 주의: `async def` 안에서 `await` 없이 오래 걸리는 일을 하면 이벤트 루프가 막혀서 다른 요청이 모두 기다리게 된다.

### 5-2. CPU Bound vs I/O Bound

![CPU vs IO](images/13_cpu_io.png)

- CPU Bound: 계산이 오래 걸리는 작업. 머신러닝·LLM 추론이 여기에 해당한다.
- I/O Bound: 기다리는 시간이 긴 작업. DB 조회, 네트워크 요청, Redis 응답 대기 등.

async/await는 I/O Bound 작업(기다리는 시간)에 효과가 있다. LLM 추론처럼 CPU를 계속 쓰는 작업은 async로 해결되지 않으므로 별도 프로세스(worker)로 분리한다.

### 5-3. FastAPI 안에서 모델을 직접 돌릴 때의 문제

![동시성 문제](images/06_concurrency_problem.png)

FastAPI 안에 `llm = Llama()`를 두고 `fastapi dev`로 실행하면 구조적 한계가 있다: 동시에 추론이 불가능하다.

- 대부분의 LLM/Transformer 모델은 내부 상태(KV cache, attention buffer, context)를 가진다.
- 이런 모델은 동시 요청에 대해 thread-safe 하지 않다.
- 여러 요청이 하나의 모델 인스턴스를 동시에 쓰면 내부 상태를 공유하게 되고, 동시에 수정되면서 race condition이 생긴다.
- 결과: 문맥이 섞이거나 이전 요청이 이어지는 잘못된 응답이 나온다.

재현 방법: 터미널 두 개에서 아래 요청을 동시에 보낸다.

```bash
curl -N -X POST http://127.0.0.1:8000/generate \
  -H "Content-Type: application/json" \
  -d '"너의 신년 계획에 대해서 얘기해줘"'
```

---

## 6. 해결 아키텍처: Queue + Worker + Pub/Sub

### 6-1. 큰 그림

![해결 구조](images/07_solution_arch.png)

모델 추론을 별도 Worker로 분리하고, Queue로 요청을 전달한다.

- FastAPI는 요청을 받아서 추론 작업(Task)을 Queue에 추가한다 (enqueue).
- Worker는 Queue에서 작업을 하나씩 꺼내서 모델 추론을 한다 (dequeue).
  - 모델을 독점 사용하므로 상태가 꼬이지 않는다.
  - 추론 결과는 Pub/Sub으로 다시 FastAPI에 전달한다.
- FastAPI는 그 결과를 클라이언트에게 응답한다.

(보충) 식당으로 비유하면 FastAPI는 주문받는 직원, Queue는 주문표 꽂이, Worker는 주방장, Pub/Sub 채널은 "주문번호 ○번 나왔습니다" 호출이다.

### 6-2. 왜 요청마다 고유 채널(UUID)이 필요한가

![UUID 채널](images/10_uuid_channel.png)

채널을 하나만 쓰면 Pub/Sub 특성상 구독 중인 모두가 같은 답을 받는다. 요청 1과 요청 2가 동시에 기다리고 있으면 서로의 답이 섞인다.

그래서 요청마다 고유한 채널 이름을 붙인다. 주문에 번호를 붙이는 것과 같다.

- UUID(Universally Unique Identifier, 범용 고유 식별자): `a9e86162-d472-11e8-b36c-ccaf789d94a0` 같은 형태
- 경우의 수가 2¹²²개라서 겹칠 걱정은 하지 않아도 된다.
- 파이썬: `str(uuid.uuid4())`

### 6-3. 코루틴

코루틴: 대기하는 동안 실행권을 양보하는 함수 (`async def`로 만든 함수)

요청이 들어올 때마다 FastAPI는 코루틴(코1, 코2)을 하나씩 만든다. 각 코루틴은 자기 채널을 구독하고, Queue에 작업을 넣고, 결과를 기다린다. 기다리는 동안(`await`) 실행권을 양보하므로 여러 요청이 동시에 대기할 수 있다.

### 6-4. 요청 하나의 전체 흐름

![시퀀스](images/11_sequence.png)

1. 클라이언트가 질문을 보낸다.
2. api가 UUID로 채널을 만들고 구독(SUBSCRIBE)한다.
3. api가 `{채널, 질문}`을 JSON으로 Queue에 넣는다(LPUSH).
4. worker가 Queue에서 꺼낸다(BRPOP).
5. worker가 Llama로 추론한다(`stream=True`로 토큰 단위 생성).
6. worker가 토큰이 나올 때마다 채널에 발행(PUBLISH)한다.
7. api가 채널을 listen하다가 토큰을 받는다.
8. api가 StreamingResponse로 토큰을 클라이언트에게 바로바로 보낸다.
9. 추론이 끝나면 worker가 `[DONE]`을 발행한다.
10. api는 `[DONE]`을 받으면 스트림을 끝내고 구독을 해제한다.

(보충) 구독(2)을 Queue에 넣기(3)보다 먼저 하는 이유: Pub/Sub은 메시지를 저장하지 않는다. worker가 아주 빨리 답을 발행했는데 api가 아직 구독 전이면 그 메시지는 사라진다.

---

## 7. 실습 코드

### 7-1. 폴더 구조

```
docker/
├── docker-compose.yml
├── api/
│   ├── Dockerfile
│   ├── connection.py
│   └── main.py
└── worker/
    ├── Dockerfile
    ├── .dockerignore        # models/
    ├── main.py
    └── models/
        └── Llama-3.2-1B-Instruct-Q4_K_M.gguf
```

기존 FastAPI 코드(main.py, connection.py)는 `api/` 폴더로 옮겼다. 그래서 compose에서 `build: ./api`, `volumes: - ./api:/app`이 된다.

### 7-2. docker-compose.yml

```yaml
services:
  api:
    build: ./api
    ports:
      - "9000:8000"
    depends_on:
      - db
      - redis
    volumes:
      - ./api:/app

  db:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: password
      MYSQL_DATABASE: fastapi
    volumes:
      - local_db:/var/lib/mysql

  redis:
    image: redis:8
    ports:
      - "6379:6379"

  worker:
    build: ./worker
    depends_on:
      - redis
    volumes:
      - ./worker:/app

volumes:
  local_db:
```

- `depends_on`: 이 서비스보다 먼저 띄울 서비스. api는 db와 redis 다음에, worker는 redis 다음에 실행된다.
- (보충) YAML 규칙: `-` 뒤와 `:` 뒤에는 반드시 한 칸 띄운다. 들여쓰기는 같은 단계끼리 맞춘다.

### 7-3. Dockerfile

api/Dockerfile

```dockerfile
FROM python:3.14-slim
WORKDIR /app
COPY main.py main.py
COPY connection.py connection.py
RUN pip install "fastapi[standard]" sqlalchemy pymysql cryptography redis
CMD ["fastapi", "run", "--reload"]
```

worker/Dockerfile

```dockerfile
FROM python:3.14
WORKDIR /app
COPY . .
RUN pip install llama-cpp-python redis
CMD ["python", "-u", "main.py"]
```

- 강의 자료에서는 `requirements.txt`에 패키지를 적고 `RUN pip install -r requirements.txt`로 설치한다. 위처럼 직접 적어도 결과는 같다.
- `-u`: 출력 버퍼링을 끈다(unbuffered). `print`가 바로 `docker compose logs`에 보이게 된다.
- (보충) worker는 `python:3.14-slim`이 아니라 `python:3.14`를 쓴다. `llama-cpp-python`은 설치할 때 C++ 코드를 컴파일하는데, slim 이미지에는 컴파일러가 없기 때문이다. 그래서 worker 빌드는 몇 분 걸릴 수 있다.

### 7-4. worker/main.py

수업에서 주석으로 잡은 뼈대

```python
#[1] 기본 준비 (모델 띄우기)
#[2] 작업 큐에서 작업을 dequeue
#[3] 추론
#[4] 결과를 publish
#[2]~[4] 반복
```

완성 코드 (강사님 저장소 기준)

```python
import json
import redis
from llama_cpp import Llama

# [1] 기본 준비: Redis 연결 + 모델 띄우기 (한 번만)
redis_client = redis.from_url(
    "redis://redis:6379",       # 호스트 = compose 서비스 이름
    decode_responses=True,      # bytes 대신 str로 받기
    socket_timeout=None,        # BRPOP으로 오래 기다려도 끊기지 않게
)

llm = Llama(
    model_path="./models/Llama-3.2-1B-Instruct-Q4_K_M.gguf",
    n_ctx=4096,          # 한 번에 다룰 수 있는 토큰 길이
    n_threads=2,         # 추론에 쓸 CPU 스레드 수
    verbose=False,
    chat_format="llama-3",
)

SYSTEM_PROMPT = (
    "You are a concise assistant. "
    "Always reply in the same language as the user's input. "
    "Do not change the language. "
    "Do not mix languages."
)


def run():
    while True:                                          # [2]~[4] 반복
        # [2] Queue에서 task를 dequeue (없으면 대기)
        _, task = redis_client.brpop("queue")
        task_data: dict = json.loads(task)               # JSON 문자열 → dict

        # [3] 추론 (stream=True: 토큰을 하나씩 생성)
        response_generator = llm.create_chat_completion(
            messages=[
                {"role": "system", "content": SYSTEM_PROMPT},
                {"role": "user", "content": task_data["user_input"]},
            ],
            max_tokens=256,
            temperature=0.7,
            stream=True,
        )

        # [4] 토큰이 나올 때마다 그 요청의 채널에 publish
        channel = task_data["channel"]
        for chunk in response_generator:
            token = chunk["choices"][0]["delta"].get("content")
            if token:
                redis_client.publish(channel, token)

        # 추론 종료 알림
        redis_client.publish(channel, "[DONE]")


if __name__ == "__main__":   # 이 파일을 직접 실행한 경우에만 run() 호출
    run()
```

포인트

- 모델 로드는 반복문 밖에서 한 번만 한다. 안에 두면 요청마다 1GB 모델을 다시 읽는다.
- `brpop`은 `(큐이름, 값)` 튜플을 돌려준다. 그래서 `_, task =`로 값만 받는다.
- `while True`: worker는 꺼지지 않고 계속 다음 작업을 기다려야 한다. 처음에 `print("Worker")`만 있을 때 컨테이너가 바로 종료(Exited)된 이유가 이것이다.

### 7-5. api/main.py

수업에서 주석으로 잡은 뼈대 (내 코드)

```python
def llama_chat_handler(user_prompt: str = Body(embed=True)):
    #[0] 채널 구독(subscribe)
    task_id = str(uuid.uuid4())
    #[1] 대기열에 작업을 enqueue
    task = {"task_id": task_id, "prompt": user_prompt}
    redis_client.lpush("task_queue", json.dumps(task))
    #[2] 채널에서 결과를 기다림 (listen)
    #[3] 클라이언트에게 응답
    return
```

완성 코드 (강사님 저장소 기준)

```python
import uuid
import json

from fastapi import FastAPI, Body
from fastapi.responses import StreamingResponse
from redis import asyncio as aredis          # 비동기용 redis 클라이언트

redis_client = aredis.from_url("redis://redis:6379", decode_responses=True)

app = FastAPI()

@app.post("/chats")
async def generate_chat_handler(
    user_input: str = Body(..., embed=True),   # 요청 본문 {"user_input": "..."}
):
    # [0] 고유 채널 만들고 구독
    channel = str(uuid.uuid4())
    pubsub = redis_client.pubsub()
    await pubsub.subscribe(channel)

    # [1] Queue를 통해 Worker에 Task 전달 (enqueue)
    task = {"channel": channel, "user_input": user_input}
    await redis_client.lpush("queue", json.dumps(task))

    # [2] 채널 메시지를 읽고 토큰을 하나씩 내보냄
    async def event_generator():
        async for message in pubsub.listen():
            if message["type"] != "message":   # 구독 확인 메시지 등은 건너뜀
                continue
            token = message["data"]
            if token == "[DONE]":
                break
            yield token

        await pubsub.unsubscribe(channel)
        await pubsub.close()

    # [3] 클라이언트에게 스트리밍 응답
    return StreamingResponse(
        event_generator(),
        media_type="text/event-stream",
    )
```

`Body(embed=True)`의 의미

- 요청 본문(JSON)에서 값을 꺼낸다.
- `embed=True`면 `{"user_input": "Python이 뭐야?"}`처럼 키로 감싼 JSON을 받는다.
- `embed=True`가 없으면 `"Python이 뭐야?"` 문자열만 보내야 한다.

내 코드와 강사님 저장소의 이름 차이

| 항목 | 내 수업 코드 | 강사님 저장소 |
|---|---|---|
| 경로 | `/llama` | `/chats` |
| 입력 변수 | `user_prompt` | `user_input` |
| 큐 이름 | `task_queue` | `queue` |
| task의 키 | `task_id`, `prompt` | `channel`, `user_input` |
| 핸들러 | `def` + 동기 redis | `async def` + `redis.asyncio` |

이름은 무엇을 쓰든 상관없지만, api와 worker에서 큐 이름과 키 이름이 정확히 같아야 한다. 하나라도 다르면 worker가 작업을 못 찾거나 `KeyError`가 난다.

(보충) api를 `async def`로 바꾼 이유: 결과를 기다리는 일(listen)은 I/O Bound다. 비동기로 기다리면 기다리는 동안 다른 요청을 받을 수 있다(6-3 코루틴).

(보충) StreamingResponse: 답을 다 만든 뒤 한 번에 보내지 않고, 토큰이 생길 때마다 바로 보낸다. ChatGPT처럼 글자가 조금씩 나타나는 효과다.

---

## 8. 실행과 확인

```bash
cd docker
docker compose up -d --build       # 빌드 + 실행
docker compose ps                  # api, db, redis, worker 모두 Up인지
docker compose logs -f worker      # worker 로그
```

요청 보내기

```bash
curl -N -X POST http://localhost:9000/chats \
  -H "Content-Type: application/json" \
  -d '{"user_input": "Python이 뭐야?"}'
```

- `-N`: 버퍼링 없이 받은 즉시 출력 (스트리밍 확인용)
- `http://localhost:9000/docs`(Swagger)에서 직접 보내도 된다.
- 경로와 키 이름은 자기 코드에 맞춘다 (`/llama`, `user_prompt` 등).

### worker 늘리기

![scale](images/12_scale_worker.png)

```bash
docker compose up --scale worker=2
```

worker 컨테이너가 2개 뜬다. 각자 모델을 1개씩 가지고 Queue에서 번갈아 작업을 꺼내 가므로, 상태가 섞이지 않으면서 동시에 2개씩 처리할 수 있다.

(보충) worker 수만큼 모델이 메모리에 올라간다. 1B 모델도 하나당 1GB 이상 메모리를 쓰므로, 노트북에서는 너무 많이 늘리지 않는다.

---

## 9. 오늘 만난 오류 모음

| 에러 메시지 | 원인 | 해결 |
|---|---|---|
| `services.redis must be a mapping` | `image:redis:8` (콜론 뒤 띄어쓰기 없음) | `image: redis:8` |
| `unknown instruction: CMD["python",` | `CMD`와 `[`가 붙어 있음 | `CMD ["python", "-u", "main.py"]` |
| `volumes must be a array` / `mapping values are not allowed` | `-./worker:/app` (`-` 뒤 띄어쓰기 없음) | `- ./worker:/app` |
| api 코드가 컨테이너에 반영 안 됨 | `- ..api:/app` (점 두 개, 슬래시 없음) | `- ./api:/app` |
| `No such container` | `docker exec -it docker redis-1 bash` (이름 사이 공백) | `docker exec -it docker-redis-1 bash` |
| `NameError: name 'Body' is not defined` | import 누락 | `from fastapi import FastAPI, Body` |
| `1146 Table doesn't exist` | down으로 컨테이너와 데이터가 삭제됨 | db에 볼륨 연결, 테이블 다시 생성 |
| worker가 바로 Exited | main.py가 `print` 한 줄이라 끝나 버림 | `while True` 반복 구조로 작성 |
| `ModuleNotFoundError: redis` | 이미지에 패키지 미설치 | Dockerfile의 `pip install`에 추가 후 `--build` |
| redis-cli에서 갑자기 쉘로 나옴 | `Ctrl + D`를 누름 | `redis-cli` 다시 입력, 또는 `docker compose exec redis redis-cli` |

(보충) Dockerfile이나 설치 패키지를 바꾼 뒤에는 꼭 `--build`를 붙인다. 붙이지 않으면 예전 이미지가 그대로 쓰인다. 반면 볼륨으로 연결한 코드(main.py)는 재빌드 없이 반영된다.

---

## 10. 용어 정리

| 용어 | 뜻 |
|---|---|
| Image | 실행 환경의 설계도 (정적 파일) |
| Container | 이미지를 실행한 독립 프로세스 |
| Dockerfile | 이미지를 만드는 스크립트 |
| Docker Compose | 여러 컨테이너를 yml로 정의해 한 번에 관리 |
| Volume | 컨테이너 밖에 데이터를 보관하는 저장소 |
| .dockerignore | 이미지 빌드에서 제외할 파일 목록 |
| depends_on | 먼저 실행되어야 할 서비스 지정 |
| Redis | 메모리 기반 key-value 저장소 (Remote Dictionary Server) |
| Queue (대기열) | 작업을 순서대로 쌓아두고 하나씩 처리하는 구조 (FIFO) |
| enqueue / dequeue | 대기열에 넣기 / 꺼내기 (LPUSH / BRPOP) |
| Pub/Sub | 발행자가 채널에 보내면 구독자 모두가 받는 통신 방식 |
| Worker | Queue에서 작업을 꺼내 처리하는 별도 프로세스 (여기선 추론 전담) |
| 동시성 (concurrency) | 여러 작업을 동시에 진행하는 것 |
| race condition | 여러 작업이 같은 자원을 동시에 수정해서 결과가 꼬이는 현상 |
| thread-safe | 여러 스레드가 동시에 써도 안전한 상태 |
| CPU Bound / I/O Bound | 계산이 오래 걸리는 작업 / 기다림이 긴 작업 |
| 코루틴 | 대기하는 동안 실행권을 양보하는 함수 (`async def`) |
| UUID | 범용 고유 식별자. 요청마다 고유 채널 이름으로 사용 |
| StreamingResponse | 결과를 조각(토큰)마다 바로 보내는 FastAPI 응답 |
| KV cache | LLM이 앞서 처리한 토큰 정보를 저장해 두는 내부 상태 |
