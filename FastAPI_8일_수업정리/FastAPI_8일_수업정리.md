# FastAPI 8일 수업 정리 (12/1 ~ 12/10)

---

## 목차

0. 먼저 한 장으로 보는 웹 서비스 (가장 중요)
1. HTTP: 클라이언트와 서버가 대화하는 규칙
2. 1일차(12/1) FastAPI 시작하기
3. 2일차(12/2) 요청 데이터 받기, 응답 형식 정하기, 설정 파일
4. 3일차(12/3) 데이터베이스 연결: SQLAlchemy와 CRUD
5. 4일차(12/4) 세션 관리와 의존성 주입(Depends), BackgroundTasks
6. 5일차(12/7) 동기와 비동기: asyncio, 코루틴, 이벤트 루프
7. 6일차(12/8) FastAPI 안에서 비동기가 실제로 동작하는 방식
8. 7일차(12/9) LLM을 서버에 올리기: llama.cpp와 스트리밍
9. 8일차(12/10) 대화 문맥, OpenAI API 호출, 동시 요청 문제와 Docker
10. Docker 정리 (배포 수업 PDF)
11. 다시 한 번: 요청 하나가 처리되는 전체 순서
12. 자주 하는 실수 모음
13. 용어 사전

---

## 0. 먼저 한 장으로 보는 웹 서비스

### 0-1. 핵심 한 줄

웹 서비스는 "요청(Request) → 처리(Server) → 응답(Response)"의 반복입니다.

사용자가 화면에서 버튼을 누르면, 브라우저(클라이언트)가 그 행동을 HTTP 요청으로 바꿔 서버에 보냅니다. 서버(FastAPI)는 요청을 읽고, 필요하면 데이터베이스(DB)에서 데이터를 꺼내거나 저장한 뒤, 결과를 JSON 형태의 HTTP 응답으로 돌려줍니다. 브라우저는 그 응답을 받아 화면을 다시 그립니다.

![웹 서비스 한 장 요약](images/01_web_overview.png)

판서의 ①요청 ②저장·조회요청 ③처리결과 ④응답 그림이 바로 이 흐름입니다.

### 0-2. 식당으로 비유하면 (보충)

| 웹 서비스 | 식당 | 하는 일 |
|---|---|---|
| 사용자 | 손님 | 원하는 것을 고른다 |
| 브라우저 / 프론트엔드 (HTML·CSS·JS) | 메뉴판 + 홀 직원 | 손님이 고른 것을 "주문서"로 바꿔 주방에 전달하고, 나온 음식을 테이블에 차려 준다 |
| HTTP 요청 | 주문서 | 정해진 양식: 무엇을(URL) 어떻게(메서드) 얼마나(데이터) |
| 서버 (FastAPI) | 주방 | 주문서를 읽고 요리(비즈니스 로직)를 한다 |
| 라우팅 | 주문서 분류 | "파스타 주문은 파스타 담당에게" = 어떤 요청을 어떤 함수가 처리할지 정하는 것 |
| DB | 창고 | 재료(데이터)를 보관한다. 주방이 필요할 때 꺼내 온다 |
| HTTP 응답 (JSON) | 완성된 음식 | 정해진 그릇(형식)에 담겨 나간다 |
| API | 메뉴판에 적힌 주문 규칙 | "이 메뉴는 이렇게 주문하세요"라는 약속 |

### 0-3. 구성 요소별 역할

| 구성 요소 | 정체 | 역할 |
|---|---|---|
| 사용자(User) | 사람 | 화면을 보고 조작한다. HTTP를 몰라도 된다 |
| 브라우저 | 크롬, 사파리 같은 프로그램 | HTML·CSS·JS를 받아 화면을 그리고, JS를 실행해서 서버에 요청을 보낸다 |
| 클라이언트(Client) | 요청을 보내는 쪽 프로그램 | 브라우저, 모바일 앱, curl, Swagger(/docs) 화면 모두 클라이언트가 될 수 있다 |
| 프론트엔드 | 브라우저에서 실행되는 코드 | 화면 구조(HTML), 꾸밈(CSS), 동작(JS). 사용자 행동을 HTTP 요청으로 바꾸고 응답을 화면에 반영한다 |
| HTTP | 통신 규칙 | 요청/응답 메시지를 어떤 모양으로 주고받을지 정한 약속 |
| 서버(Server) | 요청을 받아 처리하는 쪽 | 항상 켜져서 요청을 기다린다. 물리적인 컴퓨터를 뜻하기도 하고, 그 위에서 도는 프로그램을 뜻하기도 한다 |
| 백엔드 | 서버에서 실행되는 코드 | 요청 해석, 비즈니스 로직, DB 조작, 인증·권한, 오류 처리 |
| FastAPI | 파이썬 웹 프레임워크 | "이 주소로 이런 요청이 오면 이 함수를 실행해라"를 쉽게 쓰게 해 준다 |
| uvicorn | ASGI 웹 서버 프로그램 | 실제로 네트워크 포트(8000번)를 열고 요청을 받아 FastAPI에게 넘긴다 |
| DB | 데이터 저장소 | 데이터를 체계적으로 저장·조회·수정·삭제. 서버가 꺼져도 남는다(영속성) |
| SQLAlchemy | 파이썬 ORM 라이브러리 | 파이썬 클래스/객체로 DB를 다룰 수 있게 SQL로 번역해 준다 |
| JSON | 데이터 형식 | 서버와 클라이언트가 주고받는 공통 데이터 모양. `{ }`는 객체, `[ ]`는 배열 |

### 0-4. 역할은 "누가 요청하느냐"로 정해진다

클라이언트·서버는 고정된 기계 이름이 아니라 통신에서의 역할입니다.

- 브라우저 → FastAPI: 브라우저가 클라이언트, FastAPI가 서버
- FastAPI → DB: FastAPI가 클라이언트, DB가 서버
- FastAPI → OpenAI API (8일차): FastAPI가 클라이언트, OpenAI가 서버

그래서 우리 FastAPI 서버는 "앞에서는 서버, 뒤에서는 클라이언트"인 중간 다리 역할을 자주 합니다.

### 0-5. 한 번의 요청을 끝까지 따라가 보기

예: 블로그 화면에서 "게시물 목록 보기"를 누른다.

![요청 하나가 처리되는 11단계](images/02_request_sequence.png)

1. 사용자가 버튼을 클릭한다.
2. 브라우저의 JS가 `fetch("http://127.0.0.1:8000/posts")`를 실행한다. 즉 `GET /posts` HTTP 요청 메시지를 만든다.
3. 요청이 네트워크를 타고 서버 컴퓨터의 8000번 포트에 도착한다.
4. uvicorn이 요청을 받아 FastAPI 앱(`app`)에게 넘긴다.
5. FastAPI(정확히는 내부의 starlette)가 "GET + /posts"에 등록된 함수 `get_posts_handler`를 찾는다. 이것이 라우팅.
6. 함수를 실행하기 전에 `Depends(get_session)`을 보고 DB 세션을 먼저 만들어 넣어 준다.
7. 함수 안에서 `select(Post)`가 SQLAlchemy를 통해 `SELECT * FROM posts` SQL로 바뀌어 DB(SQLite 파일 app.db)에서 실행된다.
8. DB가 행(row)들을 돌려주고, SQLAlchemy가 그것을 `Post` 객체 리스트로 바꾼다.
9. 함수가 리스트를 `return`하면, FastAPI가 `response_model=list[PostResponse]`에 맞춰 검사·정리하고 JSON 배열로 바꾼다.
10. uvicorn이 상태 코드 200과 함께 HTTP 응답을 보낸다. 요청이 끝났으니 세션도 자동으로 닫힌다.
11. 브라우저의 JS가 JSON을 받아 게시물 카드들을 화면에 그린다.

이 11단계가 머릿속에 그려지면 웹 서비스 전체 흐름을 이해한 것입니다. 이후 모든 수업 내용은 이 단계들 중 어딘가를 자세히 들여다본 것입니다.

| 수업 | 위 흐름 중 어디? |
|---|---|
| HTML/CSS/JS 수업 | 1, 2, 11 (화면과 요청 보내기) |
| 웹 서비스 기초 PDF | 2~3, 10 (HTTP, URL, 메서드, 상태 코드) |
| FastAPI 1~2일차 | 4, 5, 9 (라우팅, 요청 데이터, 응답 형식) |
| FastAPI 3~4일차 | 6, 7, 8 (DB, SQLAlchemy, 세션, Depends) |
| FastAPI 5~6일차 | 4~10 전체를 "동시에 여러 명" 처리하는 방법 (비동기) |
| FastAPI 7~8일차 | 7번 자리에 DB 대신 LLM 모델이나 외부 API가 들어간 경우 |
| Docker | 이 서버 전체를 어느 컴퓨터에서든 똑같이 실행하는 방법 |

### 0-6. 우리 팀 프로젝트에 대입해 보면 (보충)

3조 프로젝트(Oz_codingSchool)도 똑같은 구조입니다.

- 프론트: `static/apis.js`의 `request()` 함수가 모든 요청이 지나가는 공통 관문(2번 단계). 토큰을 헤더에 붙여 `fetch`한다.
- 서버 입구: `app/main.py`의 `app = FastAPI(...)`와 `app.include_router(...)` 14줄이 "어떤 주소를 어떤 파일의 함수가 처리할지" 등록하는 곳(5번 단계).
- 처리: `apis`(주소 받기) → `services`(로직) → `repositories`(DB 접근) → `schemas`(데이터 형식) 순서로 역할을 나눠 놓은 것뿐, 수업의 main.py 한 파일에 있던 내용을 쪼갠 것이다.

---

## 1. HTTP: 클라이언트와 서버가 대화하는 규칙

### 1-1. 핵심

HTTP(HyperText Transfer Protocol)는 클라이언트와 서버가 요청·응답 메시지를 어떻게 주고받을지 정한 통신 규칙입니다. 서로 다른 언어(JS와 Python), 다른 운영체제(macOS와 Linux)여도 이 규칙만 지키면 대화할 수 있습니다.

### 1-2. 요청 메시지의 구성과 데이터를 담는 자리

![HTTP 요청 메시지 구조](images/03_http_message.png)

응답 메시지는 시작 줄에 상태 코드가 들어갑니다. 예: `HTTP/1.1 201 Created`.

### 1-3. 클라이언트의 의도 = 자원(URL) + 행위(메서드)

| CRUD | HTTP 메서드 | 예시 | 의미 |
|---|---|---|---|
| Create | POST | `POST /posts` | 게시물 생성 |
| Read | GET | `GET /posts`, `GET /posts/1` | 목록 조회, 1번 조회 |
| Update | PUT / PATCH | `PATCH /posts/1` | 1번 수정 |
| Delete | DELETE | `DELETE /posts/1` | 1번 삭제 |

- PUT: 자원 전체를 통째로 바꾼다(안 보낸 칸은 비워지는 것이 원칙).
- PATCH: 보낸 칸만 일부 바꾼다. 수업 코드의 수정 API가 PATCH인 이유.
- REST API 설계 원칙: 행위는 URL이 아니라 메서드로 표현한다(`/createUser` ✗, `POST /users` ○). 자원은 복수형 명사(`/users`, `/posts`). 개별 자원은 ID로 구분(`/posts/1`).
- CRUD로 깔끔히 안 나뉘는 행위(로그인, 주문 취소 등)는 관례적으로 POST를 쓴다. 예: `POST /auth/login`.

### 1-4. 데이터를 서버로 보내는 3가지 자리

| 자리 | 모양 | 주로 쓰는 경우 | FastAPI에서 받는 법 |
|---|---|---|---|
| Path(경로) | `/posts/3` | 어떤 자원인지 지정 | `post_id: int = Path(ge=1)` |
| Query Parameter | `/posts/search?q=python&page=2` | 조회 조건, 필터, 정렬, 페이지 | `q: str = Query(min_length=2)` |
| Request Body | 요청 본문의 JSON | 생성·수정할 실제 데이터 | pydantic 모델 타입의 매개변수 |

한 줄 정리: URL과 메서드로 "무엇을 어떻게"를 정하고, Query는 "어떻게 보고 싶은지", Body는 "무엇을 보낼지".

### 1-5. 상태 코드

| 코드 | 의미 | 수업 코드에서 |
|---|---|---|
| 200 OK | 정상 처리 | 조회·수정 성공(기본값) |
| 201 Created | 생성 성공 | `POST /posts`의 `status_code=201` |
| 204 No Content | 성공, 응답 본문 없음 | `DELETE /posts/{id}`의 `status_code=204` |
| 400 Bad Request | 요청 형식 오류 | |
| 401 Unauthorized | 인증 필요(로그인 안 함) | 팀 프로젝트 토큰 없음 |
| 403 Forbidden | 권한 없음(로그인은 했지만 금지) | 팀 프로젝트 권한 가드 |
| 404 Not Found | 자원 없음 | 없는 게시물 → `HTTPException(404)` |
| 409 Conflict | 상태 충돌(중복 등) | |
| 422 Unprocessable Entity | 유효성 검증 실패 | `Path(ge=1)`에 0을 넣으면 FastAPI가 자동으로 422 |
| 500 Internal Server Error | 서버 코드 오류 | 내 코드에서 예외가 났을 때 |

외우는 요령: 2xx 성공, 3xx 다른 곳으로 이동, 4xx 클라이언트 잘못, 5xx 서버 잘못.

### 1-6. JSON 변환

파이썬과 JSON은 이렇게 대응됩니다. FastAPI가 `return` 값을 자동으로 바꿔 줍니다.

| Python | JSON |
|---|---|
| `dict` `{"id": 1}` | 객체 `{"id": 1}` |
| `list` `[1, 2]` | 배열 `[1, 2]` |
| `str`, `int`, `float` | 문자열, 숫자 |
| `True` / `False` / `None` | `true` / `false` / `null` |

---

## 2. 1일차(12/1) FastAPI 시작하기

### 2-1. FastAPI란?

FastAPI는 파이썬으로 API 서버를 빠르게 만들 수 있게 해 주는 웹 프레임워크입니다. "이 주소로 이 메서드 요청이 오면 이 함수를 실행해서 결과를 JSON으로 돌려줘"를 몇 줄로 쓸 수 있게 해 줍니다.

이름의 Fast에는 두 가지 뜻이 있습니다(판서).

1. Fast to Run: 실행이 빠르다. 현대적인 비동기(async) 방식을 쓰기 때문.
2. Fast to Code: 개발이 빠르다. 타입 힌트와 Pydantic을 활용해서 작성할 코드 양이 적다.

### 2-2. FastAPI를 이루는 층(스택)

![FastAPI 스택과 실행 순서](images/04_fastapi_stack.png)

| 이름 | 역할 | 비유 (보충) |
|---|---|---|
| uvicorn | 포트를 열고 HTTP 요청을 실제로 받아서 앱에 전달하는 ASGI 서버 | 가게 문 앞의 문지기 |
| starlette | 라우팅, 요청/응답 객체, 미들웨어 등 웹 기본 기능 | 주방 설비 |
| FastAPI | starlette 위에 타입 힌트 기반 검증, 자동 문서, Depends 등을 얹은 것 | 주방 매뉴얼 |
| pydantic | 데이터가 정해진 형식인지 검사하고 변환 | 재료 검수 담당 |

### 2-3. 설치와 가상환경

- 가상환경: 프로젝트마다 독립된 파이썬 + 라이브러리 공간. 판서 그림처럼 프로젝트 폴더 안 `.venv`에 python3.14 복사본과 라이브러리가 따로 들어간다.
- anaconda의 `(base)`도 하나의 가상환경이지만, 모든 프로젝트가 공유하는 기본 환경이라 라이브러리 버전이 섞이기 쉽다. 프로젝트별 `.venv`를 쓰는 편이 안전하다.

```bash
python3 -m venv .venv            # 가상환경 만들기
source .venv/bin/activate        # 켜기 (프롬프트 앞에 (.venv)가 보이면 성공)
pip install "fastapi[standard]"  # FastAPI + uvicorn + fastapi CLI 등 표준 묶음 설치
```

`"fastapi[standard]"`의 `[standard]`는 "FastAPI와 함께 자주 쓰는 추가 패키지(uvicorn, fastapi-cli 등)도 같이 설치해 줘"라는 뜻입니다. zsh에서는 대괄호 때문에 따옴표로 감싸야 합니다.

### 2-4. 서버 실행: `fastapi dev`

```bash
fastapi dev main.py
```

판서: cli.py → main.py의 `app` → 서버. 즉 "개발 서버를 실행해줘"라는 명령입니다.

1. `fastapi`라는 명령(CLI 프로그램)이 실행된다.
2. `main.py`를 열어 `app = FastAPI()`로 만든 `app` 객체를 찾는다.
3. 내부에서 uvicorn을 실행해 `http://127.0.0.1:8000`에서 요청을 기다린다.

| 명령 | 용도 | 차이 |
|---|---|---|
| `fastapi dev` | 개발용 | 코드를 저장하면 자동 재시작(reload). 내 컴퓨터(127.0.0.1)에서만 접속 |
| `fastapi run` | 운영(배포)용 | 자동 재시작 없음. `0.0.0.0`으로 열어서 다른 컴퓨터도 접속 가능 |

판서의 "내 컴퓨터(2.2.2.2) ↔ 다른 컴퓨터(1.1.1.1)" 그림: 내 컴퓨터에서만 접속되는 127.0.0.1과 달리, 실제 서비스는 다른 컴퓨터(다른 IP)에서 들어오는 요청을 받아야 합니다.

- `http://127.0.0.1:8000/docs`: Swagger UI. FastAPI가 코드만 보고 자동으로 만든 API 문서이자 테스트 화면. 여기서 "Try it out"을 누르는 것도 클라이언트로서 요청을 보내는 것.

### 2-5. 첫 코드와 그 원리

```python
from fastapi import FastAPI

app = FastAPI()          # FastAPI 클래스로 app 인스턴스(객체)를 만든다

@app.get("/")            # 데코레이터: "GET / 요청이 오면 아래 함수를 실행해라"라고 등록
def root_handler():      # 핸들러 함수: 요청을 실제로 처리하는 함수
    return {"message": "Hello World"}   # dict를 return → FastAPI가 JSON으로 바꿔 응답
```

- 클래스와 인스턴스: `FastAPI`는 설계도(클래스), `app`은 그 설계도로 만든 실제 물건(인스턴스). 서버 하나 = app 하나.
- 데코레이터(`@`): 함수 위에 붙여 그 함수에 기능을 덧입히는 문법. `@app.get("/")`은 함수를 `app`의 라우팅 표에 "GET /"으로 등록한다.
- 라우팅: 판서 `GET /users` = "어떤 요청을 어떤 함수에서 처리할지 결정하는 것".
- 핸들러가 `list`나 `dict`를 return하면, FastAPI가 JSON 배열 `[]` 또는 객체 `{}`로 바꿔 HTTP 응답에 담는다.

### 2-6. 선언형(Declarative) API

FastAPI는 "이렇게 처리해라"를 하나하나 코드로 쓰는 대신 "이런 모양이어야 한다"를 선언하면 나머지를 알아서 해 주는 방식입니다.

```python
@app.get("/posts/{post_id}")
def get_post_handler(post_id: int = Path(ge=1)):
    ...
```

- `post_id: int`라고 타입만 선언하면, 주소의 문자열 `"3"`을 숫자 `3`으로 바꿔 준다.
- `ge=1`(greater than or equal)을 선언하면, 0이나 음수가 오면 함수 실행 전에 422 오류로 막아 준다.
- 같은 정보로 `/docs` 문서도 자동 생성한다.

직접 if문으로 검사 코드를 짜지 않아도 되므로 "Fast to Code"가 됩니다.

---

## 3. 2일차(12/2) 요청 데이터 받기, 응답 형식 정하기, 설정 파일

### 3-1. 핵심

FastAPI는 함수의 매개변수 선언을 보고 데이터를 어디서 꺼낼지(Path/Query/Body) 결정하고, Pydantic 모델로 들어오는 데이터와 나가는 데이터의 형식을 검사합니다.

### 3-2. Pydantic BaseModel: 데이터의 모양 정의

```python
from pydantic import BaseModel, Field

class CreatePostRequest(BaseModel):       # 요청 Body의 모양
    title: str = Field(examples=["Python"])
    content: str = Field(examples=["Python 배우기"])

class PostResponse(BaseModel):            # 응답의 모양
    id: int
    title: str
    content: str
    created_at: datetime
```

- 클라이언트가 `{"title": "Python"}`만 보내고 content를 빠뜨리면 FastAPI가 422로 막는다.
- `Field(examples=...)`는 `/docs`에 예시 값을 보여 준다. `Field(description=...)`은 설명을 붙인다.
- 기본값 규칙: 기본값이 있는 필드(`= None`)는 "선택 입력", 없는 필드는 "필수 입력"이 된다. 판서의 `Post(BaseModel)` 예시가 이 내용.

(보충) 노션 필기의 "기본값이 없는 변수가 먼저 올 수 없음?"은 일반 파이썬 함수 매개변수 규칙(기본값 없는 매개변수가 기본값 있는 매개변수보다 앞에 와야 함)입니다. Pydantic 모델의 필드는 이 순서 제약이 없습니다. FastAPI 핸들러 함수에서는 `Path()`, `Query()`, `Depends()` 등을 기본값 자리에 쓰기 때문에 순서 문제가 거의 생기지 않습니다.

### 3-3. 매개변수가 어디서 오는지 FastAPI가 정하는 규칙

```python
@app.patch("/posts/{post_id}")
def update_post_handler(
    post_id: int = Path(ge=1),            # {post_id}와 이름이 같다 → 경로에서
    body: UpdatePostRequest = Body(),     # Pydantic 모델 → 요청 본문(JSON)에서
    session = Depends(get_session),       # Depends → FastAPI가 만들어서 넣어 줌
):
```

| 선언 | 값이 오는 곳 |
|---|---|
| 경로의 `{이름}`과 같은 이름의 매개변수, 또는 `Path()` | URL 경로 |
| `int`, `str` 같은 단순 타입이면서 경로에 없는 이름, 또는 `Query()` | `?key=value` |
| Pydantic 모델 타입, 또는 `Body()` | 요청 본문 JSON |
| `Depends(함수)` | 그 함수의 결과 (5장) |

`Body(embed=True)` (8일차 코드에서 사용): 단순 값 하나를 받을 때 `{"user_prompt": "안녕"}`처럼 이름 붙은 JSON으로 감싸서 받겠다는 뜻. embed가 없으면 본문 전체가 그냥 `"안녕"` 문자열이어야 한다.

### 3-4. response_model과 HTTPException

```python
@app.get("/posts/{post_id}", response_model=PostResponse)
def get_post_handler(...):
    ...
    if post is None:
        raise HTTPException(status_code=404, detail="존재하지 않는 게시물입니다.")
    return post
```

- `response_model`: 응답이 이 모양이 되도록 정리한다. 모델에 없는 칸(예: 비밀번호)은 응답에서 빠진다. 문서에도 응답 예시가 표시된다.
- `raise HTTPException(...)`: 함수를 즉시 멈추고 해당 상태 코드와 `{"detail": "..."}`를 응답한다. `return`이 아니라 `raise`(예외 던지기)라는 점에 주의.

### 3-5. 설정 파일 `.env`와 pydantic-settings

API 키, DB 비밀번호 같은 비밀 값은 코드에 직접 쓰지 않고 `.env` 파일에 둡니다.

```
# .env  (GitHub에 올리면 안 됨 → .gitignore에 .env 추가)
OPENAI_API_KEY=sk-...
```

```python
# config.py
from pydantic_settings import BaseSettings, SettingsConfigDict

class Settings(BaseSettings):
    openai_api_key: str        # .env의 OPENAI_API_KEY를 읽어 온다 (대소문자 무시)

    model_config = SettingsConfigDict(env_file=".env")

settings = Settings()          # 이 시점에 .env를 읽음. 값이 없으면 바로 오류
```

다른 파일에서는 `from config import settings` 후 `settings.openai_api_key`로 씁니다.
강사님 예제는 옛 방식인 `class Config: env_file = ".env"`를 썼는데, 지금 버전에서는 위의 `model_config = SettingsConfigDict(...)`가 권장 방식입니다.

### 3-6. ERD (Entity Relationship Diagram)

DB에 어떤 테이블이 있고 서로 어떻게 연결되는지 그린 설계도입니다. 판서 예시: users, patients, medical_records, xray_images, ai_analysis_results.

- 기본 키(PK, Primary Key): 각 행을 구별하는 고유 값. 보통 `id`.
- 외래 키(FK, Foreign Key): 다른 테이블의 PK를 가리키는 칸. 예: `medical_records.patient_id` → `patients.id`. 이걸로 "어느 환자의 진료 기록인지" 연결된다.

---

## 4. 3일차(12/3) 데이터베이스 연결: SQLAlchemy와 CRUD

### 4-1. 핵심

서버는 데이터를 스스로 기억하지 않고, 필요할 때마다 DB에 물어봅니다(질의, Query). 파이썬에서 DB를 편하게 다루려고 SQLAlchemy(ORM)를 쓰며, 연결 구조는 "서버 코드 → 세션 → 엔진 → DB"입니다.

### 4-2. 관계형 DB와 SQL

- 관계형 데이터베이스(RDB): 데이터를 표(테이블)로 저장하고 테이블끼리 키로 연결한다. 행(row) = 데이터 한 건, 열(column) = 속성.
- RDBMS: RDB를 실제로 운영하는 소프트웨어. MySQL, PostgreSQL, Oracle, SQLite 등. (RDB는 "자동차"라는 개념, RDBMS는 "소나타" 같은 구현체)
- SQLite: 파일 하나(`app.db`)로 동작하는 가벼운 DB. 별도 서버가 필요 없어 실습용으로 좋다.
- SQL: DB에 명령하는 언어.

```sql
SELECT * FROM posts;                               -- 조회
INSERT INTO posts (title, content) VALUES (...);   -- 생성
UPDATE posts SET title = '새 제목' WHERE id = 1;    -- 수정
DELETE FROM posts WHERE id = 1;                    -- 삭제
```

### 4-3. ORM이란?

ORM(Object Relational Mapping)은 "파이썬 클래스 ↔ DB 테이블", "객체 ↔ 행"을 짝지어 주는 기술입니다. SQL을 직접 쓰지 않고 파이썬 코드로 DB를 다룰 수 있습니다.

```python
# model.py — posts 테이블과 짝이 되는 클래스
from datetime import datetime
from sqlalchemy import String, Text, Integer, DateTime, func
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column

class Base(DeclarativeBase):     # 모든 테이블 클래스의 부모
    pass

class Post(Base):
    __tablename__ = "posts"      # 실제 테이블 이름

    id: Mapped[int] = mapped_column(Integer, primary_key=True, autoincrement=True)  # PK, 자동 증가
    title: Mapped[str] = mapped_column(String(100))   # 최대 100자 문자열
    content: Mapped[str] = mapped_column(Text)         # 긴 문자열
    created_at: Mapped[datetime] = mapped_column(
        DateTime, server_default=func.now()            # 값을 안 주면 DB가 현재 시각을 넣음
    )
```

- `Mapped[int]`: 파이썬 쪽 타입. `mapped_column(Integer, ...)`: DB 쪽 컬럼 설정.
- `Post(title="a", content="b")`로 객체를 만드는 것이 곧 "행 하나"를 준비하는 것.

### 4-4. 엔진과 세션: connection.py

![서버-세션-엔진-DB와 ORM](images/05_orm_session.png)

```python
# connection.py
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker

DATABASE_URL = "sqlite:///./app.db"          # DB 주소: 현재 폴더의 app.db 파일

engine = create_engine(DATABASE_URL, echo=True)   # 엔진: DB와의 연결을 관리. echo=True면 실행되는 SQL을 터미널에 출력

SessionFactory = sessionmaker(               # 세션을 찍어내는 공장
    bind=engine,
    autoflush=False,
    autocommit=False,                        # commit()을 직접 불러야 저장 확정
    expire_on_commit=False,                  # commit 후에도 객체 값을 계속 읽을 수 있게
)

def get_session():                           # 요청마다 세션 하나를 빌려주고, 끝나면 닫는 함수 (4장)
    with SessionFactory() as session:
        yield session
```

| 이름 | 하는 일 | 비유 (보충) |
|---|---|---|
| engine | DB와 실제 연결(커넥션)을 만들고 관리. 앱 전체에 하나 | 창고로 가는 도로 |
| SessionFactory | 세션을 만드는 틀 | 배달 트럭 공장 |
| session | 요청 하나 동안 쓰는 작업 단위. 조회·추가·수정·삭제를 모아 뒀다가 commit 때 확정 | 배달 트럭 한 대 (일 끝나면 반납) |

### 4-5. CRUD 코드: 무엇이 어떤 SQL이 되나

```python
from sqlalchemy import select, or_

# 조회: SELECT * FROM posts
stmt = select(Post)
result = session.execute(stmt)       # DB에 SQL 실행
posts = result.scalars().all()       # Post 객체 리스트로 꺼내기

# 조건 조회: SELECT * FROM posts WHERE id = 3
stmt = select(Post).where(Post.id == post_id)
post = session.execute(stmt).scalar()     # 한 개 (없으면 None)

# 검색: WHERE title LIKE '%q%' OR content LIKE '%q%'
stmt = select(Post).where(or_(Post.title.contains(q), Post.content.contains(q)))

# 생성: INSERT
new_post = Post(title=body.title, content=body.content)
session.add(new_post)                # 세션에 "추가 예정"으로 올림
session.commit()                     # 이때 실제로 INSERT 실행 + 확정

# 수정: 객체의 값을 바꾸고 commit → UPDATE
post.title = body.title
session.commit()

# 삭제: DELETE
session.delete(post)
session.commit()
```

- `commit()`: 지금까지의 변경을 DB에 확정 저장. 안 하면 저장되지 않는다.
- `stmt`는 statement(SQL 문장)의 줄임말. `select(...)`는 SQL을 "만들기만" 하고, `session.execute(stmt)`가 실제로 DB에 보낸다.

### 4-6. Alembic: DB 테이블 구조 변경 이력 관리

클래스(model.py)를 바꿨을 때 실제 DB 테이블도 맞춰 바꿔 주는 도구입니다. Git이 코드 변경 이력을 관리하듯, Alembic은 테이블 구조(스키마) 변경 이력을 관리합니다.

```bash
alembic init migrations                                  # 처음 한 번 설정
alembic revision --autogenerate -m "create posts"        # model.py와 DB를 비교해서 변경 스크립트 자동 생성 (versions 폴더)
alembic upgrade head                                     # 최신 버전까지 실제 DB에 적용
```

---

## 5. 4일차(12/4) 세션 관리와 의존성 주입(Depends), BackgroundTasks

### 5-1. 핵심

`Depends`는 "이 핸들러를 실행하기 전에 이 함수를 먼저 실행해서 결과를 넣어 줘"라는 선언입니다. DB 세션처럼 여러 API가 공통으로 필요한 것을 매번 만들고 닫는 코드를 한 곳(get_session)에 모아 둡니다.

### 5-2. 실행 결과 꺼내기: `all()` vs `scalars().all()` vs `scalar()`

판서: `session.execute(stmt)`의 결과를 `result.all()`로 꺼내면 튜플의 리스트가 나옵니다.

```python
result = session.execute(select(Post))

result.all()              # [(Post1,), (Post2,)]   ← 행마다 튜플로 감싸져 있음
result.scalars().all()    # [Post1, Post2]         ← 튜플을 벗기고 첫 칸만 (가장 많이 씀)
result.scalar()           # Post1 또는 None        ← 첫 행의 첫 칸 하나
```

`scalar`는 "값 하나"라는 뜻입니다. `select(Post)`는 한 행에 Post 하나만 들어 있으니 scalars로 벗겨 내면 쓰기 편합니다. 이 변환은 DB가 아니라 파이썬 메모리 안에서 일어납니다.

### 5-3. 컨텍스트 매니저 `with`

`with`는 "시작할 때 준비, 끝날 때 정리"를 자동으로 해 주는 문법입니다.

```python
with open("a.txt") as f:      # 파일 열기
    data = f.read()
# 블록을 벗어나면 에러가 나도 자동으로 f.close()

with SessionFactory() as session:   # 세션 열기
    ...
# 블록을 벗어나면 자동으로 session.close()
```

### 5-4. `get_session`의 `yield`가 하는 일

```python
def get_session():
    with SessionFactory() as session:   # ① 세션 생성
        yield session                    # ② 세션을 빌려주고 여기서 "일시정지"
    # ③ 요청 처리가 끝나면 다시 여기로 돌아와 with 블록 종료 → 세션 닫힘
```

- `return`은 값을 주고 함수가 완전히 끝난다. 그러면 `with`도 끝나서 세션이 닫힌 채로 전달되어 버린다.
- `yield`는 값을 주고 그 자리에서 멈췄다가, 나중에 이어서 실행된다. 그래서 "빌려주고 → 다 쓰면 정리"가 가능하다.

### 5-5. Depends가 실제로 동작하는 순서

```python
@app.get("/posts")
def get_posts_handler(session = Depends(get_session)):
    ...
```

![Depends와 yield 순서](images/06_depends_yield.png)

판서의 "핸들러 함수를 세션 관리가 감싸고 있는" 그림을 순서로 풀면:

1. `GET /posts` 요청 도착.
2. FastAPI가 매개변수에 `Depends(get_session)`이 있는 것을 확인.
3. `get_session()`을 실행 → `yield session`까지 진행 → 세션을 받아 둔다.
4. 그 세션을 `session` 매개변수에 넣어 `get_posts_handler`를 실행.
5. 핸들러가 return → 응답 준비.
6. FastAPI가 `get_session`의 `yield` 뒤를 마저 실행 → `with` 종료 → 세션 닫힘.

이렇게 "필요한 것을 함수가 직접 만들지 않고 밖에서 넣어 주는 것"을 의존성 주입(Dependency Injection)이라고 합니다.

장점:
- 세션을 만들고 닫는 코드가 한 곳에만 있다. 닫는 걸 잊을 일이 없다.
- 팀 프로젝트의 `get_current_user`(토큰 확인), `require_admin`(권한 확인)도 같은 원리. 핸들러 앞에 "먼저 통과해야 할 검사"를 끼워 넣을 수 있다.
- 테스트할 때 진짜 DB 대신 가짜 세션을 넣기 쉽다.

### 5-6. BackgroundTasks: 응답 먼저, 일은 나중에

```python
from fastapi import BackgroundTasks
import time

def send_email(email_list):
    for email in email_list:
        time.sleep(3)                            # 메일 한 통에 3초 걸린다고 가정
        print(f"{email}에게 새로운 이메일이 전송되었습니다.")

@app.post("/posts", status_code=201)
def create_new_post_handler(body: CreatePostRequest, background_tasks: BackgroundTasks, session = Depends(get_session)):
    new_post = Post(title=body.title, content=body.content)
    session.add(new_post)
    session.commit()

    background_tasks.add_task(send_email, ["alex@e.com", "bob@e.com", "chris@e.com"])  # 예약만 함
    return new_post                              # 사용자는 9초 기다리지 않고 바로 201 응답을 받음
```

- `add_task(함수, 인자)`: "응답을 보낸 뒤에 이 함수를 실행해 줘"라고 예약.
- 사용자는 메일 발송(9초)을 기다리지 않는다.
- 한계(필기 내용): 같은 서버 프로세스 안에서 돌기 때문에 서버가 꺼지면 작업이 사라지고, 실패해도 재시도가 없고, 무거운 작업이 많으면 서버 자체가 느려진다. 그래서 큰 작업은 8일차의 Queue + Worker 구조(Redis, Celery 등)로 분리한다.

---

## 6. 5일차(12/7) 동기와 비동기: asyncio, 코루틴, 이벤트 루프

### 6-1. 핵심

비동기(async)는 "기다리는 시간 동안 놀지 말고 다른 일을 하자"는 방식입니다. 웹 서버는 DB 응답, 외부 API 응답처럼 기다리는(I/O) 시간이 대부분이라, 비동기를 쓰면 서버 하나로 훨씬 많은 사용자를 동시에 처리할 수 있습니다.

- 동기 함수: 그냥 하던 대로. 한 줄씩 순서대로, 기다릴 때도 멈춰서 기다린다(기본 함수).
- 비동기 함수: `asyncio.run` → 이벤트 루프 위에서 실행. 다수의 사용자가 쓰는 대규모 웹 서비스에 적합.

### 6-2. I/O란?

I/O(Input/Output)는 CPU 바깥과 데이터를 주고받는 일입니다. 파일 읽기, DB 조회, 네트워크 요청 등. 이때 CPU는 결과가 올 때까지 할 일이 없습니다.

| 종류 | 시간을 잡아먹는 것 | 예 | 비동기 효과 |
|---|---|---|---|
| I/O Bound | 기다림 | DB 조회, OpenAI API 호출, 파일 읽기 | 크다 (기다리는 동안 다른 요청 처리) |
| CPU Bound | 계산 | LLM 직접 추론, 이미지 처리, 큰 반복문 | 거의 없다 (CPU가 계속 바쁨) |

### 6-3. 실습 코드로 비교: sync.py vs async.py

![동기 vs 비동기 타임라인](images/07_sync_vs_async.png)

```python
# async/sync.py — 동기
import time

def task_a():
    print("A 시작")
    time.sleep(2)        # 2초 동안 프로그램 전체가 멈춰서 기다림
    print("A 끝")

def task_b():
    print("B 시작")
    time.sleep(2)
    print("B 끝")

start = time.time()
task_a()                 # A가 완전히 끝나야
task_b()                 # B 시작
end = time.time()
print(f"실행 시간: {end - start:.2f}")   # 약 4초
```

```python
# async/async.py — 비동기
import asyncio
import time

async def task_a():
    print("A 시작")
    await asyncio.sleep(2)   # 2초 기다리는 동안 "실행권"을 이벤트 루프에 돌려줌
    print("A 끝")

async def task_b():
    print("B 시작")
    await asyncio.sleep(2)
    print("B 끝")

async def main():
    coro1 = task_a()                     # 코루틴 객체 생성 (아직 실행 안 됨)
    coro2 = task_b()
    await asyncio.gather(coro1, coro2)   # 둘을 이벤트 루프에 함께 맡기고 둘 다 끝날 때까지 기다림

start = time.time()
asyncio.run(main())                      # 이벤트 루프를 만들고 main()을 실행
end = time.time()
print(f"실행 시간: {end - start:.2f}")   # 약 2초
```

출력 순서: `A 시작 → B 시작 → (2초) → A 끝 → B 끝`. 판서의 "코루틴의 실행 흐름" 그림처럼 A가 sleep에 들어가자마자 B가 시작됩니다.

(보충) 수업 파일 sync.py는 마지막 줄이 `print()`로 비어 있어서 실행 시간이 안 찍힙니다. 위처럼 `print(f"실행 시간: {end - start:.2f}")`로 바꾸면 4초가 확인됩니다.

### 6-4. 코루틴(Coroutine): 협력하는 함수

판서: "코루틴: 협력하는 함수".

```python
# async/coroutine.py
import asyncio

async def hello():
    await asyncio.sleep(2)   # 대기 발생(I/O 흉내) → 실행권 양보
    print("hello")

코루틴객체 = hello()          # 호출해도 실행되지 않고 "코루틴 객체"만 생김
asyncio.run(코루틴객체)       # 이벤트 루프가 이 객체를 실제로 실행
```

| | 일반 함수 | 코루틴 함수 (`async def`) |
|---|---|---|
| 호출하면 | 바로 실행 → 반환값 | 코루틴 객체(할 일 쪽지)만 반환 |
| 실행하려면 | 호출로 끝 | `await` 하거나 `asyncio.run()`, `gather()`로 이벤트 루프에 맡겨야 함 |

- 코루틴은 실행 도중 멈췄다가(일시정지) 나중에 이어서 실행할 수 있는 함수입니다.
- "협력한다"는 뜻: 기다릴 일이 생기면 스스로 실행권을 내려놓고 다른 코루틴에게 양보한다. 이를 협력적 멀티태스킹이라고 한다.

### 6-5. 이벤트 루프와 `await`

![코루틴과 이벤트 루프](images/08_event_loop.png)

- 이벤트 루프: 코루틴들을 관리하며 "지금 누가 실행할 차례인지" 정하는 관리자. 스레드 하나에서 돌아간다.
- `await`: "여기서 기다려야 하니, 그동안 실행권을 이벤트 루프에 돌려줄게. 결과 오면 깨워 줘." 즉 대기 + 실행권 반납.
- 메인 코루틴(`main()`) 안에 코루틴 객체1, 객체2가 있고, 이벤트 루프가 이들을 번갈아 실행한다.

비유 (보충): 요리사(이벤트 루프) 한 명이 라면 물(코루틴1)을 올려 두고, 끓는 동안 기다리지 않고 계란말이(코루틴2)를 만든다. 물이 끓으면(I/O 완료) 다시 라면으로 돌아온다. 요리사는 한 명이지만 여러 요리를 동시에 진행한다.

### 6-6. 주의: 이벤트 루프를 막는(blocking) 코드

```python
async def bad():
    time.sleep(2)            # ✗ 일반 sleep: 실행권을 양보하지 않고 루프 전체를 2초간 멈춤

async def good():
    await asyncio.sleep(2)   # ○ 비동기 sleep: 기다리는 동안 다른 코루틴 실행
```

`async def` 안에서 `time.sleep`, 동기 DB 드라이버, `requests.get` 같은 "기다리지만 await 못 하는" 코드를 쓰면, 이벤트 루프가 통째로 멈춰서 다른 모든 사용자의 요청까지 같이 멈춥니다. 비동기는 끝까지 비동기 라이브러리(`asyncio.sleep`, `aiosqlite`, `AsyncOpenAI`, `httpx.AsyncClient` 등)로 이어져야 효과가 있습니다.

### 6-7. 제너레이터 `yield` 다시 보기

`yield`가 있는 함수는 값을 한 번에 다 돌려주지 않고 하나씩 꺼내 주는 제너레이터가 됩니다.

```python
def count():
    yield 1      # 1을 주고 멈춤
    yield 2      # 다음에 요청받으면 2를 주고 멈춤

for n in count():
    print(n)     # 1, 2
```

`get_session`(4장)의 yield와 7일차 스트리밍의 yield가 모두 이 원리입니다.

---

## 7. 6일차(12/8) FastAPI 안에서 비동기가 실제로 동작하는 방식

### 7-1. 핵심

FastAPI는 핸들러를 `async def`로 쓰면 이벤트 루프에서, 그냥 `def`로 쓰면 스레드 풀(Thread Pool)에서 실행합니다. 어느 쪽이든 여러 요청을 동시에 처리할 수 있지만, 방식이 다릅니다.

![async def와 def의 실행 위치](images/09_async_vs_threadpool.png)

| 핸들러 | 실행 위치 | 동시 처리 방식 | 언제 쓰나 |
|---|---|---|---|
| `async def` | 이벤트 루프 (스레드 1개) | `await` 지점마다 서로 양보 | 안쪽 코드가 전부 비동기 라이브러리일 때 |
| `def` | 스레드 풀 (`run_in_threadpool`) | 요청마다 스레드를 하나씩 배정 (기본 40개) | 동기 라이브러리(동기 SQLAlchemy, llama-cpp 등)를 쓸 때 |

- 스레드: 한 프로그램 안에서 동시에 돌아가는 작업 줄기. 스레드 풀은 미리 만들어 둔 스레드 묶음.
- 그래서 `def` 핸들러 안의 `time.sleep(3)`은 그 스레드 하나만 멈추고 다른 요청은 괜찮다. 하지만 `async def` 안의 `time.sleep(3)`은 이벤트 루프 전체를 멈춘다. (흔한 실수)
- 스레드 풀 기본 크기는 40. 동시에 41번째 동기 요청이 오면 자리가 날 때까지 기다린다.

### 7-2. lifespan으로 스레드 풀 크기 바꾸기

```python
import anyio
from contextlib import asynccontextmanager

@asynccontextmanager
async def lifespan(app: FastAPI):
    # yield 앞: 서버가 시작하자마자 한 번 실행
    limiter = anyio.to_thread.current_default_thread_limiter()
    limiter.total_tokens = 200       # 스레드 풀 크기 40 → 200
    yield                            # 여기서 서버가 요청을 받으며 계속 동작
    # yield 뒤: 서버가 종료되기 직전에 한 번 실행 (정리 작업)

app = FastAPI(title="My Blog", lifespan=lifespan)
```

- lifespan(수명, 생애주기): 서버가 켜질 때와 꺼질 때 할 일을 정하는 곳.
- `yield`를 기준으로 앞은 시작, 뒤는 종료. `get_session`과 같은 모양이다.
- 7일차에는 여기서 LLM 모델을 한 번만 불러와 `app.state`에 넣어 둔다. 팀 프로젝트 `app/main.py`의 lifespan도 같은 역할.

### 7-3. 비동기 DB: connection_async.py

```python
from sqlalchemy.ext.asyncio import create_async_engine, async_sessionmaker

DATABASE_URL = "sqlite+aiosqlite:///./app.db"     # 비동기 SQLite 드라이버 aiosqlite 사용

async_engine = create_async_engine(DATABASE_URL, echo=True)
AsyncSessionFactory = async_sessionmaker(bind=async_engine, autoflush=False, autocommit=False, expire_on_commit=False)

async def get_async_session():
    async with AsyncSessionFactory() as session:  # 비동기 with
        yield session
```

핸들러에서는 DB와 실제로 통신하는 부분에 `await`를 붙입니다.

```python
@app.get("/posts", response_model=list[PostResponse])
async def get_posts_handler(session = Depends(get_async_session)):
    result = await session.execute(select(Post))   # DB 통신 → await
    return result.scalars().all()                   # 메모리 안 변환 → await 불필요

@app.post("/posts", response_model=PostResponse, status_code=201)
async def create_new_post_handler(body: CreatePostRequest, session = Depends(get_async_session)):
    new_post = Post(title=body.title, content=body.content)
    session.add(new_post)                            # 아직 DB에 안 감 → await 불필요
    await session.commit()                           # DB에 INSERT → await
    return new_post

@app.delete("/posts/{post_id}", status_code=204)
async def delete_post_handler(post_id: int = Path(ge=1), session = Depends(get_async_session)):
    post = (await session.execute(select(Post).where(Post.id == post_id))).scalar()
    if post is None:
        raise HTTPException(status_code=404, detail="존재하지 않는 게시물입니다.")
    await session.delete(post)
    await session.commit()
```

규칙: 동기 세션(`get_session`)에는 `await`를 붙이면 안 되고, 비동기 세션(`get_async_session`)에서는 DB와 통신하는 메서드(`execute`, `commit`, `delete`, `refresh`, `flush`)에 반드시 `await`를 붙입니다.

### 7-4. BackgroundTasks와 스레드 풀 (필기 내용 정리)

- `BackgroundTasks`에 넣은 함수가 `def`면 스레드 풀에서, `async def`면 이벤트 루프에서 실행된다.
- 식당 비유(필기): 주문받는 직원(이벤트 루프)은 손님에게 "주문 완료"를 먼저 알려 주고(응답), 설거지 같은 뒷일(백그라운드 작업)은 주방 보조(스레드 풀)에게 맡긴다.

### 7-5. AI 기초 (같은 날 수업, 요약만)

AI ⊃ 머신러닝 ⊃ 딥러닝. 모델은 `y = Wx + b`처럼 입력 x에 가중치(W, weight)와 편향(b, bias)을 계산해 출력 y를 만드는 함수이고, 학습(training)은 좋은 W·b를 찾는 과정, 추론(inference)은 찾은 W·b로 새 입력의 답을 계산하는 과정입니다. LLM(LLaMA, GPT)은 Transformer의 Attention 구조를 쓰며, 서버에서 우리가 하는 일은 "추론"입니다. (자세한 ML/DL 내용은 별도 정리본에서 다룸)

---

## 8. 7일차(12/9) LLM을 서버에 올리기: llama.cpp와 스트리밍

### 8-1. 핵심

LLM은 "지금까지의 글(입력 x)을 보고 다음에 올 토큰 하나(y)를 예측"하는 것을 반복하는 모델입니다. 서버에서는 모델을 한 번 메모리에 올려 두고, 요청이 올 때마다 추론해서 만들어지는 토큰을 하나씩 바로바로 클라이언트에 흘려보냅니다(스트리밍).

### 8-2. 모델 = 파라미터 숫자 덩어리 + 실행 엔진

판서: 모델(파라미터 0.99, 0.54 ...) + python 안의 Llama C++ → 입력 x를 넣으면 y가 나온다.

- 모델 파일(GGUF): 학습된 가중치(파라미터) 숫자들이 저장된 파일. 예: `Llama-3.2-1B-Instruct-Q4_K_M.gguf`
  - 1B: 파라미터 10억 개
  - Instruct: 대화·지시를 따르도록 추가 학습한 버전
  - Q4_K_M: 양자화(Quantization). 숫자 하나를 4비트 정도로 줄여 파일 크기와 메모리 사용을 줄인 것 (정확도는 약간 손해)
- llama.cpp: 이 숫자들로 실제 계산(추론)을 하는 C++ 프로그램. `llama-cpp-python`은 그것을 파이썬에서 쓰게 해 주는 연결 라이브러리.

### 8-3. 하드웨어와 속도

| 장치 | 역할 (비유) | LLM과의 관계 |
|---|---|---|
| CPU | 명령 해석·연산 (요리사) | GPU가 없으면 CPU로 추론. 느리다 |
| RAM | 실행 중 임시 작업 공간 (도마) | 모델 전체가 여기 올라와야 추론 가능 |
| SSD/HDD | 영구 저장 (냉장고/창고) | 모델 파일(.gguf)이 저장된 곳. 서버 시작 시 RAM으로 읽어 옴 |
| GPU | 같은 계산을 대량 병렬로 (요리사 수천 명) | 행렬 곱셈이 많은 LLM에 적합 |
| HBM | GPU 옆 초고속 메모리 | 큰 모델을 빠르게 돌리는 데 핵심 |

모델을 요청마다 SSD에서 읽으면 너무 느리므로, 서버 시작 시(lifespan) 딱 한 번 RAM에 올려 두고 계속 재사용합니다.

### 8-4. 기본 추론 코드 (llama.py)

```python
from llama_cpp import Llama

llm = Llama(
    model_path="./models/Llama-3.2-1B-Instruct-Q4_K_M.gguf",  # 실행 위치 기준 상대 경로
    n_ctx=4096,            # 한 번에 볼 수 있는 최대 토큰 수(문맥 창 크기)
    n_threads=2,           # 추론에 쓸 CPU 스레드 수
    verbose=False,         # 내부 로그 끄기
    chat_format="llama-3", # 대화 메시지를 LLaMA 3 형식으로 변환
)

SYSTEM_PROMPT = "You are a concise assistant. Always reply in the same language as the user's input."

response = llm.create_chat_completion(
    messages=[
        {"role": "system", "content": SYSTEM_PROMPT},   # 모델의 태도·규칙
        {"role": "user", "content": "안녕?"},           # 사용자 질문
    ],
    max_tokens=256,        # 답변 최대 길이
    temperature=0.7,       # 높을수록 다양하고 창의적, 낮을수록 일관됨
)
print(response["choices"][0]["message"]["content"])   # 답변 텍스트
```

| role | 의미 |
|---|---|
| system | 모델에게 주는 규칙·역할 설정 |
| user | 사용자의 말 |
| assistant | 모델이 이전에 한 답변 |

### 8-5. 스트리밍: 토큰을 생기는 대로 보내기

![LLM 스트리밍과 문맥](images/10_llm_stream_context.png)

LLM은 토큰을 하나씩 만들기 때문에 답변 전체를 다 기다렸다 보내면 사용자는 몇 초간 빈 화면을 봅니다. ChatGPT처럼 글자가 타자 치듯 나오게 하려면 스트리밍을 씁니다.

```python
from fastapi import FastAPI, Body
from fastapi.responses import StreamingResponse

@app.post("/generate")
def generate(user_input: str = Body(embed=True)):

    def token_generator():                               # 제너레이터 함수
        response = llm.create_chat_completion(
            messages=[{"role": "system", "content": SYSTEM_PROMPT},
                      {"role": "user", "content": user_input}],
            max_tokens=256,
            temperature=0.7,
            stream=True,                                 # 한 번에 말고 조각(chunk)으로 받기
        )
        for chunk in response:
            token = chunk["choices"][0]["delta"].get("content")   # 스트리밍에서는 message 대신 delta(새로 생긴 조각)
            if token:
                yield token                              # 토큰 하나를 클라이언트로 바로 내보냄

    return StreamingResponse(token_generator(), media_type="text/event-stream")
```

동작 원리:
1. `StreamingResponse`는 제너레이터를 받아서, `yield`가 값을 내놓을 때마다 그 조각을 HTTP 응답으로 즉시 흘려보낸다.
2. HTTP 연결은 답변이 끝날 때까지 열려 있다.
3. `media_type="text/event-stream"`은 "조각조각 이어서 오는 데이터"라는 표시(SSE, Server-Sent Events 방식). 브라우저나 클라이언트는 받은 조각을 이어 붙여 화면에 표시한다.

### 8-6. 문맥(Context)과 비용

판서: 문맥 + 요청 → LLM → y. "방금 뭐라고 했지?"

- LLM은 기억이 없다(stateless). 이전 대화를 기억하는 것처럼 보이게 하려면, 매 요청마다 지금까지의 대화 내역 전체를 messages에 다시 넣어 보내야 한다.
- 그래서 대화가 길어질수록(채팅 1000개) 입력 토큰이 늘어 느려지고, API를 쓰면 비용도 늘고, `n_ctx`를 넘으면 오류가 난다.
- 판서의 LLM을 직접 쓸 때 고민: 1. (대화를) 기억하기 때문에 정보가 유출될 위험이 있다 2. 저장 공간이 너무 많이 필요하다.

---

## 9. 8일차(12/10) 대화 문맥, OpenAI API 호출, 동시 요청 문제와 Docker

### 9-1. 핵심

AI를 쓰는 서비스는 두 가지 방식이 있습니다. 모델을 우리 서버에서 직접 돌리는 "모델 서빙"과, OpenAI 같은 회사의 서버에 요청만 보내는 "API 활용"입니다. 직접 서빙은 CPU를 많이 쓰고 동시에 한 요청씩만 추론할 수 있어서, 여러 사용자를 받으려면 대기열(Queue)과 작업자(Worker)로 구조를 나누고 Docker로 묶어 실행합니다.

### 9-2. 메모리, 컨텍스트, 유저

판서:
- 메모리: 사용자에 대한 기본적인 프로필 (오래 유지)
- 컨텍스트: 지금 대화에서 나눴던 기억, 대화 내역
- 유저: 지금 사용자가 요청하는 것

이 셋을 합쳐 LLM에 넣으면 답이 나옵니다. 컨텍스트 = [시스템, 유저1, AI1, 유저2, ...].

### 9-3. 문맥을 유지하는 채팅 서버 (llm/main.py)

```python
from contextlib import asynccontextmanager
from fastapi import FastAPI, Body, Request, Depends
from fastapi.responses import StreamingResponse
from llama_cpp import Llama

@asynccontextmanager
async def lifespan(app):
    app.state.llm = Llama(                       # 서버 시작 시 모델을 딱 한 번 RAM에 올려 app.state에 보관
        model_path="./models/Llama-3.2-1B-Instruct-Q4_K_M.gguf",
        n_ctx=4096, n_threads=2, verbose=False, chat_format="llama-3",
    )
    yield

app = FastAPI(title="LLM 추론 API", lifespan=lifespan)

context = [{"role": "system", "content": SYSTEM_PROMPT}]   # 대화 내역 (서버 메모리에 보관)

def get_llm(request: Request):                   # Depends용: app.state에 둔 모델을 꺼내 줌
    return request.app.state.llm

@app.post("/chats")
def create_chat_handler(user_prompt: str = Body(embed=True), llm = Depends(get_llm)):
    context.append({"role": "user", "content": user_prompt})     # ① 사용자 말 추가

    def token_generator():
        response = llm.create_chat_completion(messages=context,  # ② 대화 내역 전체를 넣어 추론
                                              max_tokens=256, temperature=0.7, stream=True)
        assistant_prompt = ""
        for chunk in response:
            token = chunk["choices"][0]["delta"].get("content")
            if token:
                assistant_prompt += token        # ③ 토큰을 모아 완성된 답변을 만든다
                yield token                      #    동시에 클라이언트로 흘려보냄
        context.append({"role": "assistant", "content": assistant_prompt})  # ④ 모델 답변도 내역에 추가

    return StreamingResponse(token_generator(), media_type="text/event-stream")
```

- 핸들러가 `def`인 이유: llama-cpp는 동기 라이브러리이고 CPU를 오래 쓰므로, 이벤트 루프를 막지 않도록 스레드 풀에서 실행되게 한 것.
- 한계 (보충): `context`가 전역 리스트 하나라서 모든 사용자의 대화가 섞인다. 서버를 재시작하면 사라진다. 강사님의 `docker/api/main_v2.py`는 이를 해결하기 위해 대화방(Conversation)과 메시지(Message)를 DB에 저장하고, 대화방 id별로 내역을 불러와 넣는다.

### 9-4. 모델 서빙 vs API 활용

![모델 서빙 vs API 활용](images/11_serving_vs_api.png)

| | 모델 직접 서빙 | API 활용 (OpenAI 등) |
|---|---|---|
| 계산하는 곳 | 우리 서버 | OpenAI 서버 |
| 우리 서버 입장 | CPU Bound (계산으로 바쁨) | I/O Bound (응답 기다림) |
| 비동기 효과 | 적음 → 큐·워커 필요 | 큼 → `async def` + `AsyncOpenAI`로 충분 |
| 비용 | 서버·GPU 비용 | 토큰당 사용료 |
| 데이터 | 밖으로 안 나감 | 외부 회사로 전송됨 |

판서의 서비스 예: 클라이언트가 [사진]을 서버에 보내면, 서버가 [사진] + [상품 데이터셋]을 OpenAI에 보내고, 받은 소개글을 클라이언트에 돌려준다. 여기서 서버는 OpenAI의 클라이언트이기도 하다.

### 9-5. OpenAI API 호출 서버 (llm/api.py, 고친 버전)

```python
from fastapi import FastAPI, Body
from fastapi.responses import StreamingResponse
from openai import AsyncOpenAI
from config import settings

client = AsyncOpenAI(api_key=settings.openai_api_key)   # 비동기 OpenAI 클라이언트. 키는 .env에서
app = FastAPI(title="OpenAI API 호출 서버")

@app.post("/chat-gpt")
async def call_chat_gpt(user_prompt: str = Body(embed=True)):
    async def event_generator():                         # 비동기 제너레이터
        async with client.responses.stream(              # OpenAI에 스트리밍 요청
            model="gpt-4.1-mini",
            input=[
                {"role": "system", "content": "한 줄로 짧게 답변"},
                {"role": "user", "content": user_prompt},
            ],
        ) as stream:
            async for event in stream:                   # 이벤트가 올 때마다 (기다리는 동안 다른 요청 처리 가능)
                if event.type == "response.output_text.delta":
                    yield event.delta                    # 새 텍스트 조각을 클라이언트로
                elif event.type == "response.completed":
                    break                                # 답변 완료

    return StreamingResponse(event_generator(), media_type="text/event-stream")
```

- 구조화 출력 (수업 내용): 스트리밍이 아닌 `await client.responses.parse(model=..., input=..., text_format=OpenAIResponse)`를 쓰면, 답변을 pydantic 모델(`result`, `keywords`, `confidence`) 모양의 JSON으로 받을 수 있다. 결과는 `response.output_parsed`.
- API 키는 절대 코드에 직접 쓰지 않는다. `.env` + `.gitignore`.

### 9-6. 동시 요청 문제와 대기열(Queue)

판서: "LLM 모델 - 추론은 동시에 하나씩만 한다 / 웹 서버 - 동시에 여러 명의 요청을 처리할 수 있어야 된다".

- 모델 하나로 동시에 두 추론을 돌리면 내부 상태(KV 캐시)를 같이 써서 결과가 섞이거나 충돌(race condition)할 수 있다.
- 그렇다고 한 명씩만 받으면 200 RPS(초당 요청 200개)를 감당할 수 없다.
- 해결: 클라 → 대기열(queue) → 서버, 그리고 Llama 모델을 여러 개(워커) 띄워서 대기열에서 하나씩 꺼내 처리.

![Queue Worker Redis 구조](images/12_queue_worker.png)

강사님 예제(docker 폴더) 흐름:
1. API 서버가 요청을 받으면 고유 채널 이름(uuid)을 만들고 그 채널을 구독(subscribe)한다.
2. `{"channel": ..., "user_input": ...}` 작업을 Redis 리스트 "queue"에 넣는다(`lpush`, enqueue).
3. Worker는 무한 반복하며 queue에서 작업을 꺼내고(`brpop`, dequeue, 없으면 기다림), 추론해서 토큰마다 그 채널에 발행(publish)한다. 끝나면 `"[DONE]"`을 보낸다.
4. API 서버는 채널에서 토큰을 받는 대로 `yield` → StreamingResponse로 클라이언트에 흘려보낸다. `"[DONE]"`이 오면 종료.

- Redis: 메모리 기반의 아주 빠른 저장소. 여기서는 대기열과 메시지 전달(Pub/Sub) 용도.
- Pub/Sub: 발행(Publish)-구독(Subscribe). 라디오 방송처럼 채널에 보내면 그 채널을 듣는 쪽이 받는다.
- API 서버는 기다리기만 하므로(I/O Bound) `async`로 수많은 요청을 받을 수 있고, 무거운 계산(CPU Bound)은 워커들이 나눠 한다.
- 워커를 늘리려면: `docker compose up --scale worker=2`

---

## 10. Docker 정리 (배포 수업 PDF)

### 10-1. 핵심

Docker는 프로그램과 그 프로그램을 실행하는 환경(OS, 파이썬 버전, 라이브러리)을 하나로 묶어서, 어느 컴퓨터에서든 똑같이 실행되게 해 주는 도구입니다.

판서: 내 컴퓨터(macOS, Python 3.14, FastAPI)에서 잘 되던 main.py를 공유했는데, 받은 사람은 Windows, Python 3.13이라 안 된다. → 코드만이 아니라 실행 환경까지 통째로 보내자. 판서의 고래 그림처럼 Docker가 컨테이너(5개 상자)를 싣고 다닌다.

### 10-2. 이미지와 컨테이너

![Docker 이미지 컨테이너 compose](images/13_docker.png)

| | Docker Image (이미지) | Docker Container (컨테이너) |
|---|---|---|
| 내용 | 소스 코드 + 운영체제 + 라이브러리 | 이미지를 실행한 것 |
| 상태 | 파일, 정적인 것 | 프로세스, 동적인 것 |
| 비유 (보충) | 설계도 / 붕어빵 틀 / 클래스 | 실제 건물 / 붕어빵 / 인스턴스 |

이미지 하나로 컨테이너를 여러 개 띄울 수 있습니다(워커 여러 개처럼).

### 10-3. Dockerfile: 이미지 만드는 레시피

```dockerfile
FROM python:3.13-slim          # 기반 이미지: 파이썬 3.13이 설치된 가벼운 리눅스
WORKDIR /app                   # 컨테이너 안 작업 폴더
COPY . .                       # 현재 폴더 파일들을 컨테이너의 /app으로 복사
RUN pip install -r requirements.txt   # 이미지를 만들 때 라이브러리 설치
CMD ["fastapi", "run", "--host", "0.0.0.0"]   # 컨테이너가 시작될 때 실행할 명령
```

- `RUN`은 이미지 만들 때(build) 한 번, `CMD`는 컨테이너 실행할 때마다.
- `--host 0.0.0.0`: 컨테이너 바깥(내 컴퓨터)에서 들어오는 요청도 받겠다는 뜻. 127.0.0.1이면 컨테이너 자기 자신만 접속 가능해서 밖에서 못 들어온다.
- `requirements.txt`: 필요한 라이브러리 목록 (예: `fastapi[standard]`, `sqlalchemy`, `pymysql`, `redis`).
- `.dockerignore`: 이미지에 넣지 않을 파일 목록. 예: `models/` (GB 단위 모델 파일은 이미지에 넣지 않고 볼륨으로 연결).

### 10-4. 자주 쓰는 명령어

```bash
docker build -t my-api .                    # 현재 폴더의 Dockerfile로 my-api라는 이미지 만들기
docker images                               # 이미지 목록
docker run -p 8000:8000 -d --rm my-api      # 컨테이너 실행
docker ps                                   # 실행 중인 컨테이너 목록
docker stop <컨테이너ID>                     # 중지
docker rm <컨테이너ID>                       # 삭제
```

`docker run` 옵션:
- `-p 8000:8000`: 포트 연결. "내 컴퓨터 8000번으로 온 요청을 컨테이너 8000번으로 보내라" (`내컴퓨터:컨테이너`)
- `-d`: 백그라운드 실행 (터미널을 막지 않음)
- `--rm`: 컨테이너가 멈추면 자동 삭제

### 10-5. docker compose: 여러 컨테이너를 한 번에

실제 서비스는 API 서버, DB, Redis, 워커 등 여러 컨테이너가 함께 돌아갑니다. `docker-compose.yml`에 모두 적어 두고 한 번에 실행합니다.

```yaml
services:
  api:                          # FastAPI 서버
    build: ./api                # ./api 폴더의 Dockerfile로 이미지 생성
    ports:
      - "8000:8000"
    depends_on: [db, redis]     # db, redis를 먼저 실행
    volumes:
      - ./api:/app              # 내 컴퓨터 폴더와 컨테이너 폴더 연결 (코드 수정이 바로 반영)

  worker:                       # LLM 추론 워커
    build: ./worker
    volumes:
      - ./worker/models:/inference/models   # 모델 파일은 이미지에 넣지 않고 연결만
    depends_on: [redis]

  db:
    image: mysql:8.4            # 이미 만들어진 공식 이미지 사용
    environment:
      MYSQL_ROOT_PASSWORD: password
      MYSQL_DATABASE: app_db
    volumes:
      - db_data:/var/lib/mysql  # 컨테이너가 지워져도 DB 데이터 유지

  redis:
    image: redis:8

volumes:
  db_data:
```

```bash
docker compose up -d                  # 전부 실행
docker compose up --scale worker=2    # 워커 2개로
docker compose down                   # 전부 종료
```

- 컨테이너끼리는 서비스 이름이 주소가 된다. 그래서 API 코드의 DB 주소가 `mysql+pymysql://root:password@db:3306/app_db`, Redis 주소가 `redis://redis:6379`. (`localhost`가 아님!)
- 볼륨(volume): 컨테이너는 지우면 안의 데이터도 사라지므로, 남겨야 할 데이터(DB 파일)나 큰 파일(모델)은 바깥 저장공간과 연결한다.

### 10-6. 가상환경 vs Docker (보충)

| | 가상환경(.venv) | Docker |
|---|---|---|
| 묶는 범위 | 파이썬 라이브러리만 | OS + 파이썬 + 라이브러리 + 코드 |
| 파이썬 버전 | 내 컴퓨터에 설치된 것 | 이미지에 정한 버전 |
| 용도 | 개발 중 프로젝트별 라이브러리 분리 | 어디서든 같은 환경으로 배포·실행 |

---

## 11. 다시 한 번: 요청 하나가 처리되는 전체 순서

8일 동안 배운 내용을 하나의 그림에 겹치면 이렇습니다.

```
브라우저(JS fetch)
   │  HTTP 요청: POST /posts  + JSON Body                ← 1장 HTTP
   ▼
[Docker 컨테이너: api]                                    ← 10장 Docker
   uvicorn (포트 8000)                                     ← 2장
     → FastAPI 라우팅: POST /posts → create_new_post_handler   ← 2장
     → 요청 데이터 검증: CreatePostRequest (Pydantic)       ← 3장
     → Depends(get_async_session): 세션 준비                ← 5장, 7장
     → async def 핸들러 실행 (이벤트 루프)                   ← 6장, 7장
         session.add → await session.commit()  ──SQL──▶ [DB 컨테이너]   ← 4장
         background_tasks.add_task(send_email)             ← 5장
     → response_model=PostResponse 로 정리, status 201      ← 3장
   ◀ HTTP 응답(JSON)
브라우저: 화면 갱신
   (응답 후) 백그라운드 작업 실행, 세션 닫힘
```

LLM 채팅이라면 DB 자리에 "Queue → Worker(LLM) → Pub/Sub"가 들어가고, 응답이 StreamingResponse로 조각조각 나갑니다(8~9장).

---

## 12. 자주 하는 실수 모음

| 증상 | 원인 | 해결 |
|---|---|---|
| `pip: command not found` | 가상환경을 안 켬 | `source .venv/bin/activate` |
| `Error loading ASGI app` | main.py에 `app`이 없거나 다른 폴더에서 실행 | 파일이 있는 폴더에서 `fastapi dev main.py` |
| 422 Unprocessable Entity | 요청 데이터가 선언한 타입·조건과 다름 | `/docs`에서 요청 형식 확인 |
| 저장했는데 DB에 없음 | `commit()` 누락 | `session.commit()` (비동기면 `await`) |
| `coroutine was never awaited` 경고 | 비동기 함수 호출에 `await` 누락 | `await session.execute(...)` |
| 비동기 세션에 `await` 붙였더니 오류 / 동기 세션인데 `await` | 세션 종류와 `await` 짝이 안 맞음 | `get_session` ↔ await 없음, `get_async_session` ↔ await |
| 서버 전체가 몇 초씩 멈춤 | `async def` 안에서 `time.sleep`이나 동기 라이브러리 사용 | `await asyncio.sleep` 또는 핸들러를 `def`로 |
| `lifespan() takes 0 positional arguments` | lifespan 함수에 `app` 매개변수 없음 | `async def lifespan(app):` |
| 스트리밍 응답이 비어 있음 | 같은 이름의 제너레이터 함수를 다시 정의해서 덮어씀 | 함수 이름 중복 제거 |
| `KeyError` / `AttributeError`로 설정값 못 읽음 | 변수 이름 오타 (`openai_api.key`) | `settings.openai_api_key` |
| 모델 파일을 못 찾음 | `model_path`가 실행 위치 기준 상대 경로 | 터미널 위치 확인 또는 절대 경로 |
| Docker 안 서버에 접속 안 됨 | `--host 0.0.0.0` 또는 `-p` 누락 | Dockerfile CMD와 run 옵션 확인 |
| Docker에서 DB 연결 안 됨 | 주소를 `localhost`로 씀 | compose 서비스 이름(`db`, `redis`) 사용 |

---

## 13. 용어 사전

| 용어 | 뜻 |
|---|---|
| API | 프로그램끼리 기능과 데이터를 주고받기 위해 정해 둔 규칙·접점 |
| REST API | 자원(URL)과 HTTP 메서드 중심으로 설계한 API |
| 엔드포인트 | API 하나의 주소+메서드. 예: `GET /posts` |
| 핸들러 | 엔드포인트에 요청이 왔을 때 실행되는 함수 |
| 라우팅 | 어떤 요청을 어떤 핸들러가 처리할지 정하는 것 |
| ASGI | 파이썬 비동기 웹 서버와 앱이 대화하는 규격 (uvicorn ↔ FastAPI) |
| 직렬화 | 파이썬 객체를 JSON 같은 전송용 형식으로 바꾸는 것 |
| 유효성 검증 | 데이터가 정해진 타입·조건에 맞는지 검사 (Pydantic) |
| ORM | 클래스·객체로 DB 테이블·행을 다루게 해 주는 기술 (SQLAlchemy) |
| 세션 | DB 작업 단위. 변경을 모아 commit으로 확정 |
| 마이그레이션 | DB 테이블 구조 변경을 적용하는 것 (Alembic) |
| 의존성 주입(DI) | 함수가 필요한 것을 직접 만들지 않고 밖에서 넣어 받는 것 (Depends) |
| 컨텍스트 매니저 | `with`로 시작·정리를 자동 처리하는 객체 |
| 제너레이터 | `yield`로 값을 하나씩 내주고 멈췄다 이어지는 함수 |
| 동기 / 비동기 | 순서대로 기다리며 실행 / 기다리는 동안 다른 일 실행 |
| 코루틴 | `async def`로 만든, 멈췄다 이어서 실행할 수 있는 협력하는 함수 |
| 이벤트 루프 | 코루틴들의 실행 순서를 관리하는 관리자 |
| await | 대기 + 실행권 반납 |
| I/O Bound / CPU Bound | 기다림이 병목 / 계산이 병목 |
| 스레드 풀 | 미리 만들어 둔 스레드 묶음. FastAPI의 `def` 핸들러가 여기서 실행 |
| lifespan | 서버 시작·종료 시 실행할 작업을 정하는 곳 |
| 토큰 | LLM이 글을 처리하는 최소 단위 (단어 조각) |
| 추론(inference) | 학습된 모델로 새 입력의 결과를 계산하는 것 |
| 양자화 | 모델 숫자의 정밀도를 낮춰 크기·메모리를 줄이는 것 (Q4) |
| 스트리밍 | 결과를 다 만들기 전에 생기는 대로 조금씩 보내는 것 |
| SSE | Server-Sent Events. 서버가 연결을 유지하며 이벤트를 계속 보내는 방식 (`text/event-stream`) |
| Queue / Worker | 작업 대기열 / 대기열에서 작업을 꺼내 처리하는 별도 프로세스 |
| Pub/Sub | 채널에 발행하면 구독자가 받는 메시지 전달 방식 |
| 이미지 / 컨테이너 | 실행 환경이 담긴 정적 파일 / 그것을 실행한 프로세스 |
| 볼륨 | 컨테이너 바깥의 저장공간과 연결해 데이터를 유지하는 것 |
