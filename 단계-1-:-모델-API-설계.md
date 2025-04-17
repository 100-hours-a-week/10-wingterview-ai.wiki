# 1. 면접 질문 생성

## 엔드포인트
| 기능                             | Method | Endpoint                               | 설명                                                 |
|----------------------------------|--------|----------------------------------------|------------------------------------------------------|
| 꼬리 질문 생성                    | POST   | `/interview/followup-questions`        | 메인 질문 + 키워드를 기반으로 꼬리 질문 4개 생성         |
| 꼬리 질문 새로고침                | POST   | `/interview/followup-questions/refresh`| 기존 입력 기반 꼬리 질문 새로 생성 (다양성 확보용)        |
| 최근 질문 기반 꼬리 질문 자동 생성 | POST   | `/interview/followup-questions/latest` | 가장 최근 received_question 기반으로 꼬리 질문 4개 생성 |

## 1. 꼬리 질문 조회 (최근 질문 기반)

### 요청 (Request)
- **Method**: `GET`
- **Content-Type**: 없음 (Query 방식)

### Query Parameters
| 필드명       | 타입   | 필수 여부 | 설명                     |
|--------------|--------|-----------|--------------------------|
| user_id      | String | ✅        | 면접관 고유 ID            |
| interview_id | String | ✅        | 인터뷰 세션 고유 ID       |

### 응답 (Response)
- ✅ 200 OK
```json
{
  "message": "followup_questions_generated",
  "data": [
    "정규화를 하면 성능이 떨어질 수 있는 이유는?",
    "정규화된 구조에서의 인덱스 활용 방식은?",
    "정규화와 반정규화는 언제 선택하나요?",
    "정규화가 과도할 때의 단점은?"
  ]
}
```

- ❌ 404 Not Found
```json
{
  "message": "invalid_request",
  "error": "No recent question found"
}
```

- ❌ 500 Internal Server Error
```json
{
  "message": "internal_server_error",
  "data": null
}
```

---

## 2. 꼬리 질문 생성 (입력 기반)

### 요청 (Request)
- **Method**: `POST`
- **Content-Type**: `application/json`

### Body 예시
```json
{
  "interview_id": "abc123",
  "user_id": 7,
  "main_questions": [
    "프로세스와 스레드의 차이는?",
    "멀티스레딩의 장점은?"
  ],
  "keywords": ["멀티스레딩", "프로세스"]
}
```

### Request Body Parameters
| 필드명         | 타입    | 필수 여부 | 설명                           |
|----------------|---------|-----------|--------------------------------|
| interview_id   | String  | ✅        | 인터뷰 세션 고유 ID           |
| user_id        | Integer | ✅        | 면접관 고유 ID                |
| main_questions | List    | ✅        | 메인 질문 리스트               |
| keywords       | List    | ✅        | 꼬리 질문 생성을 위한 키워드들 |

### 응답 (Response)
- ✅ 200 OK
```json
{
  "message": "followup_questions_generated",
  "data": [
    "멀티스레딩에서 race condition을 방지하는 방법은?",
    "스레드 간 자원 공유가 어떻게 이루어지나요?",
    "멀티스레딩이 적합하지 않은 상황은?",
    "프로세스 간 통신은 어떤 방식으로 이루어지나요?"
  ]
}
```

- ❌ 400 Bad Request
```json
{
  "message": "invalid_request",
  "error": "Missing required fields"
}
```

- ❌ 500 Internal Server Error
```json
{
  "message": "internal_server_error",
  "data": null
}
```

---

## 3. 꼬리 질문 새로고침

### 요청 (Request)
- **Method**: `POST`  
- **Content-Type**: `application/json`

### Body 예시
```json
{
  "interview_id": "abc123",
  "user_id": 7,
  "main_questions": [
    "프로세스와 스레드의 차이는?",
    "멀티스레딩의 장점은?"
  ],
  "keywords": ["멀티스레딩", "프로세스"],
  "refresh_time": "2025-04-17T15:00:00"
}
```

### Request Body Parameters
| 필드명         | 타입       | 필수 여부 | 설명                                      |
|----------------|------------|-----------|-------------------------------------------|
| interview_id   | String     | ✅        | 인터뷰 세션 고유 ID                      |
| user_id        | String     | ✅        | 면접관 고유 ID                           |
| main_questions | List       | ✅        | 메인 질문 리스트                          |
| keywords       | List       | ✅        | 꼬리 질문 생성을 위한 키워드              |
| refresh_time   | Datetime   | ❌        | 새로고침 기준 시간 (클라이언트 요청 시간 등) |

### 응답 (Response)
- ✅ 200 OK
```json
{
  "message": "followup_questions_refreshed",
  "data": [
    "스레드와 프로세스는 각각 어떤 자원을 사용하는가?",
    "멀티스레딩 환경에서 동기화는 어떻게 처리되는가?",
    "프로세스 간 통신 방식의 장단점은?",
    "멀티스레딩 구현 시 주의할 점은?"
  ]
}
```

- ❌ 400 Bad Request
```json
{
  "message": "invalid_request",
  "error": "Invalid input format"
}
```

- ❌ 500 Internal Server Error
```json
{
  "message": "internal_server_error",
  "data": null
}
```

---

# 🧩 시스템 내 역할 및 연동 구조

```plaintext
[사용자 입력 (메인 질문 + 키워드)]
        ↓
EmbeddingService
        ↓
VectorRetriever
        ↓
PromptBuilder
        ↓
LLMInferenceAPI
        ↓
FeedbackCollector
```

| 모듈 이름 (Class/Service) | 책임 (기능 범위)                            | 독립 이유 (설계상 분리 목적)                         |
|---------------------------|--------------------------------------------|------------------------------------------------------|
| EmbeddingService          | 질문을 벡터로 변환 (KULLM 등)               | 모델 교체 시 영향 최소화                             |
| VectorRetriever           | Chroma DB에서 유사 질문 검색               | DB/검색 기준 변경에도 파이프라인 영향 최소화         |
| PromptBuilder             | 입력 및 유사 질문을 조합하여 프롬프트 구성 | 다양한 템플릿 실험 및 A/B 테스트 가능                 |
| LLMInferenceAPI           | 꼬리 질문 생성 (LLM 호출)                  | LLM 종류 또는 서빙 방식 변경 시 모듈 재사용 가능      |
| FeedbackCollector         | 사용자 평가 수집 및 품질 개선 루프 구축    | 학습 루프를 분리하여 추론과 독립적으로 운용 가능     |
| ModelOrchestrator (선택)  | 모듈 간 제어 흐름, 에러 핸들링             | 통합 관리 및 에러 복구 전략 수립 용이                |
<br>
---
<br>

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

### Request Body Parameters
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
      ...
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

### Request Body Parameters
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
또한 사용자가 퀴즈를 제출하면 백엔드가 채점을 수행하고,  
정답/오답 피드백 및 점수를 계산하여 프론트엔드로 반환합니다.