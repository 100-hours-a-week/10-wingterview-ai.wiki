# 1. 면접 질문 생성

## 엔드포인트
| 기능                   | Method | Endpoint                        | 설명                                       |
|------------------------|--------|----------------------------------|--------------------------------------------|
|          | GET    | `` |      |
|               | POST   | ``                 |  |
|  | POST   | ``                   |              |

## 1. 

### 요청 (Request)
- **Method**: `GET`
- **Content-Type**: 없음 (Query 방식)

### Query Parameters
| 필드명   | 타입   | 필수 여부 | 설명             |
|----------|--------|-----------|------------------|
| user_id  | String | ✅        | 사용자 고유 식별자 |

### 응답 (Response)
- ✅ 200 OK
```json

```

- ❌ 404 Not Found
```json

```

- ❌ 500 Internal Server Error
```json

```

## 2. 

### 요청 (Request)
- **Method**: `POST`
- **Content-Type**: ``

### Body 예시
```json

```

### Query Parameters
| 필드명   | 타입   | 필수 여부 | 설명             |
|----------|--------|-----------|------------------|
| interview_id  | String | ✅        | 사용자 고유 식별자 |

### 응답 (Response)
- ✅ 200 OK
```json

```

- ❌ 400 Bad Request
```json

```

- ❌ 500 Internal Server Error
```json

```

## 3. 

### 요청 (Request)
- **Method**: `P`  
- **Content-Type**: ``

### Body 예시
```json

```

### Query Parameters
| 필드명       | 타입       | 필수 여부 | 설명                                                              |
|--------------|------------|-----------|-------------------------------------------------------------------|
| quiz_id      | String     | ✅        | 퀴즈 고유 ID                                                      |
| user_id      | String     | ✅        | 사용자 고유 ID                                                    |
| answers      | Dictionary | ✅        | 사용자의 응답 (예: `"1": "A", "2": "C"`)                          |
| questions    | List       | ✅        | 각 문항의 전체 정보 (문제, 보기, 정답, 해설 포함)                |
| submitted_at | Datetime   | ❌        | 제출 시각 (입력하지 않으면 서버에서 자동 생성됨)                 |

### 응답 (Response)
- ✅ 200 OK
```json

```

- ❌ 400 Bad Request
```json

```

- ❌ 500 Internal Server Error
```json

```

# 시스템 내 역할 및 연동 구조

이 API는 사용자의 면접 내용을 기반으로, AI 퀴즈 생성 모델과 백엔드 서버 간의 연동을 통해  
개인화된 복습 퀴즈를 자동으로 생성하고 제공하는 핵심 역할을 수행합니다.

- 사용자가 선택한 면접 내용은 먼저 프론트엔드를 통해 백엔드 서버로 전달됩니다.  
- 백엔드는 이 데이터를 AI 서버에 전달하여, 해당 내용 기반의 4지선다 객관식 퀴즈 목록(quiz_id, 문제, 보기 등)을 생성합니다.  
- 받은 퀴즈는 정답, 해설 등과 함께 필요한 구조로 가공되며,  
- 최종적으로 프론트엔드를 통해 사용자에게 제공됩니다.

이처럼 본 API는 AI 모델과 서비스 로직을 연결하는 중간 허브 역할을 하며,  
채점, 피드백, 로그 저장, 결과 분석 등 다양한 후속 기능의 진입점으로도 활용됩니다.

---
# 2. 면접 복습 퀴즈 서비스 API 명세서

## 엔드포인트

| 기능                   | Method | Endpoint                        | 설명                                       |
|------------------------|--------|----------------------------------|--------------------------------------------|
| 면접 내용 조회         | GET    | `/interview/history?user_id=123` | 특정 유저의 금일 면접 내용 리스트 조회     |
| 퀴즈 생성              | POST   | `/quiz/generate`                 | 해당 면접 내용을 기반으로 퀴즈 10문항 생성 |
| 퀴즈 정답 제출 및 확인 | POST   | `/quiz/submit`                   | 사용자 응답 채점 및 결과 반환              |

## 1. 면접 내용 조회

### 요청 (Request)
- **Method**: `GET`
- **Content-Type**: 없음 (Query 방식)

### Query Parameters
| 필드명   | 타입   | 필수 여부 | 설명             |
|----------|--------|-----------|------------------|
| user_id  | String | ✅        | 사용자 고유 식별자 |

### 응답 (Response)
- ✅ 200 OK
```json
{
  "message": "interview_history_fetched",
  "data": [
    {
      "interview_id": "iv001",
      "content": "자기소개 부탁드립니다."
    }
  ]
}
```

- ❌ 404 Not Found
```json
{
  "message": "not_found",
  "data": null
}
```

- ❌ 500 Internal Server Error
```json
{
  "message": "internal_server_error",
  "data": null
}
```

## 2. 퀴즈 생성

### 요청 (Request)
- **Method**: `POST`
- **Content-Type**: `application/json`

### Body 예시
```json
{
  "interview_id": "iv001"
}
```

### Query Parameters
| 필드명   | 타입   | 필수 여부 | 설명             |
|----------|--------|-----------|------------------|
| interview_id  | String | ✅        | 사용자 고유 식별자 |

### 응답 (Response)
- ✅ 200 OK
```json
{
  "message": "quiz_generated",
  "data": {
    "quiz_id": "quiz001",
    "questions": [
      {
        "question": "FastAPI의 주요 특징은 무엇인가요?",
        "options": [
          "느린 속도",
          "자동 문서화",
          "복잡한 구조",
          "낮은 성능"
        ]
      },
      {
        "question": "비동기 처리를 지원하는 Python 프레임워크는?",
        "options": [
          "Django",
          "FastAPI",
          "Flask",
          "Pyramid"
        ]
      }
    ]
  }
}
```

- ❌ 400 Bad Request
```json
{
  "message": "invalid_interview_id",
  "data": null
}
```

- ❌ 500 Internal Server Error
```json
{
  "message": "generation_failed",
  "data": null
}
```

## 3. 퀴즈 정답 제출 및 확인

### 요청 (Request)
- **Method**: `POST`  
- **Content-Type**: `application/json`

### Body 예시
```json
{
  "quiz_id": "abc123",
  "user_id": "user001",
  "answers": {
    "1": "A",
    "2": "C",
    "3": "B"
  },
  "questions": [
    {
      "question": "다음 중 FastAPI의 특징이 아닌 것은?",
      "options": [
        "빠른 속도",
        "자동 문서화",
        "Django 기반",
        "비동기 지원"
      ],
      "answer": "C",
      "explanation": "FastAPI는 Django 기반이 아닌 Starlette 기반입니다."
    }
  ]
}
```

### Query Parameters
| 필드명       | 타입       | 필수 여부 | 설명                                                              |
|--------------|------------|-----------|-------------------------------------------------------------------|
| quiz_id      | String     | ✅        | 퀴즈 고유 ID                                                      |
| user_id      | String     | ✅        | 사용자 고유 ID                                                    |
| answers      | Dictionary | ✅        | 사용자의 응답 (예: `"1": "A", "2": "C"`)                          |
| questions    | List       | ✅        | 각 문항의 전체 정보 (문제, 보기, 정답, 해설 포함)                |
| submitted_at | Datetime   | ❌        | 제출 시각 (입력하지 않으면 서버에서 자동 생성됨)                 |

### 응답 (Response)
- ✅ 200 OK
```json
{
  "message": "quiz_result",
  "data": {
    "score": 7,
    "total": 10,
    "feedback": [
      {
        "question": "다음 중 FastAPI의 특징이 아닌 것은?",
        "your_answer": "B",
        "correct_answer": "C",
        "explanation": "FastAPI는 Django 기반이 아닌 Starlette 기반입니다."
      },
      {
        "question": "...",
        "your_answer": "A",
        "correct_answer": "A",
        "explanation": "..."
      }
    ]
  }
}
```

- ❌ 400 Bad Request
```json
{
  "message": "invalid_format",
  "data": null
}
```

- ❌ 500 Internal Server Error
```json
{
  "message": "scoring_failed",
  "data": null
}
```

# 시스템 내 역할 및 연동 구조

이 API는 사용자의 면접 내용을 기반으로, AI 퀴즈 생성 모델과 백엔드 서버 간의 연동을 통해  
개인화된 복습 퀴즈를 자동으로 생성하고 제공하는 핵심 역할을 수행합니다.

- 사용자가 선택한 면접 내용은 먼저 프론트엔드를 통해 백엔드 서버로 전달됩니다.  
- 백엔드는 이 데이터를 AI 서버에 전달하여, 해당 내용 기반의 4지선다 객관식 퀴즈 목록(quiz_id, 문제, 보기 등)을 생성합니다.  
- 받은 퀴즈는 정답, 해설 등과 함께 필요한 구조로 가공되며,  
- 최종적으로 프론트엔드를 통해 사용자에게 제공됩니다.

이처럼 본 API는 AI 모델과 서비스 로직을 연결하는 중간 허브 역할을 하며,  
채점, 피드백, 로그 저장, 결과 분석 등 다양한 후속 기능의 진입점으로도 활용됩니다.
