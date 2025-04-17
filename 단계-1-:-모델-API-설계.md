# 2. 면접 복습 퀴즈 서비스 API 명세서

이 문서는 면접 내용을 기반으로 퀴즈를 생성하고 결과를 제공하는 **AI 기반 복습 서비스 API**에 대한 명세서입니다.  
각 API는 **프론트엔드 - 백엔드 - AI 모델 서버** 간의 연동을 중심으로 작동하며, 사용자 맞춤형 피드백을 제공합니다.

---

## 엔드포인트

| 기능                   | Method | Endpoint                        | 설명                                       |
|------------------------|--------|----------------------------------|--------------------------------------------|
| 면접 내용 조회         | GET    | `/interview/history?user_id=123` | 특정 유저의 금일 면접 내용 리스트 조회     |
| 퀴즈 생성              | POST   | `/quiz/generate`                 | 해당 면접 내용을 기반으로 퀴즈 10문항 생성 |
| 퀴즈 정답 제출 및 확인 | POST   | `/quiz/submit`                   | 사용자 응답 채점 및 결과 반환              |

---

## 요청 (Request)

### 1. 면접 내용 조회

- **Method**: `GET`
- **Endpoint**: `/interview/history?user_id=123`
- **Query Parameters**:
  - `user_id` (String)

---

### 2. 퀴즈 생성

- **Method**: `POST`
- **Endpoint**: `/quiz/generate`
- **Body 예시**:
```json
{
  "interview_id": "iv001"
}


### 3. 퀴즈 채점 및 정답 보기

- **Method**: `POST`  
- **Endpoint**: `/quiz/submit`  
- **Content-Type**: `application/json`
- **Body 예시**:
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
      "options": ["빠른 속도", "자동 문서화", "Django 기반", "비동기 지원"],
      "answer": "C",
      "explanation": "FastAPI는 Django 기반이 아닌 Starlette 기반입니다."
    }
  ]
}