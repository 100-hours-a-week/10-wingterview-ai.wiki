# WingTerView AI - Quiz 기능 위키

## 기능 개요

- **모의 면접 질문 기반의 4지선다형 퀴즈 자동 생성 기능**
- 입력된 질문 리스트를 바탕으로 난이도(하/중/상)별 객관식 문제, 선지, 정답, 해설을 한 번에 생성
- 결과는 JSON 형식으로 제공하며, 서비스 API 및 평가 자동화에 활용

---

## 데이터/입출력 구조

<details>
<summary><strong>입력 예시 (JSON)</strong></summary>

```json
{
  "user_id": "user001",
  "question_list": [
    "REST API란 무엇인가요?",
    "머신러닝과 딥러닝의 차이점은 무엇인가요?",
    "Transformer는 언제 사용하나요?"
  ]
}
</details>``` 
<details> 
<summary><strong>출력 예시 (JSON)</strong></summary>
```json
{
  "message": "quiz_generated",
  "data": {
    "user_id": "user001",
    "questions": [
      {
        "difficulty": "하",
        "question": "REST API의 주요 특징은 무엇인가요?",
        "options": [
          "상태를 유지하지 않는다",
          "HTTP만 지원한다",
          "SOAP 기반이다",
          "FTP 프로토콜을 사용한다"
        ],
        "answer_index": 0,
        "explanation": "REST API는 stateless(무상태) 통신을 지원한다."
      }
    ]
  }
}
</details>```

##주요 코드 구조 및 흐름
모델: Qwen3-8B (QLoRA + SFT 파인튜닝)

주요 파일:

inference.py : 모델 로딩 및 퀴즈 일괄 생성 함수
api.py : FastAPI 기반 퀴즈 생성 API
test_api.py : pytest를 이용한 API 테스트
quiz_finetune.jsonl : 파인튜닝용 데이터셋 (문제/선지/정답/해설/난이도)

##파인튜닝 데이터 구조 (jsonl 샘플)
{"input": "다음 중 웹 브라우저에서 데이터를 저장하는 기술이 아닌 것은?", "output": {"difficulty": "하", "question": "다음 중 웹 브라우저에서 데이터를 저장하는 기술이 아닌 것은?", "options": ["쿠키(Cookies)", "세션 스토리지(Session Storage)", "로컬 스토리지(Local Storage)", "서버 스토리지(Server Storage)"], "answer_index": 4, "explanation": "쿠키, 세션 스토리지, 로컬 스토리지는 모두 클라이언트(웹 브라우저) 측에서 데이터를 저장하는 기술입니다. 서버 스토리지는 서버 측의 데이터베이스나 파일 시스템을 의미합니다."}}

##퀴즈 생성 및 평가 파이프라인
- 질문 리스트 입력
- 전처리 및 중복 제거
- 모델을 통한 4지선다형 문제 생성 (하/중/상 4:3:3)
- 정답 및 해설 자동 추출
- API로 반환 (JSON 구조)
- pytest 기반 자동화 테스트

##실험/성능 결과
실험명 | 설명 | 주요 Metric | 결과 요약
-- | -- | -- | --
QLoRA + SFT | 하/중/상 난이도별 자동화 퀴즈 | Loss, 정답률 | val_acc: 0.86 (1300 step), 생성 속도 평균 5s

##트러블 슈팅


##참고/확장 아이디어