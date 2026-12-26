# AI Path

직무와 숙련도를 선택하면 학습 로드맵을 마인드맵으로 만들어 주는 웹 앱입니다.

## 기간

- 2026.03

## 주요 기능

- 학습 로드맵
  - 선택한 직무와 숙련도에 맞춰 LLM이 학습 항목 구성
  - 마인드맵과 목록 화면 제공
- 학습 상세
  - 항목별 핵심 개념과 학습 미션
  - 관련 서적, 강의, 공식 문서 추천
- AI 튜터
  - 선택한 항목에 대해 대화로 질문
- 퀴즈
  - 항목별 퀴즈 생성
  - 만점이면 학습 완료 표시 제안
- 진행률 저장
  - 브라우저에 저장해 다음 방문 때 이어서 학습

## 사용 기술

- 화면
  - React
  - Vite
  - Tailwind CSS
- 서버
  - FastAPI
- LLM
  - Ollama
  - Upstage Solar
- 실행 환경
  - Docker Compose

## 실행

`.env.example`을 `.env`로 복사하고 사용할 LLM을 설정합니다.

```
docker compose --profile dev up --build
```

- 화면
  - http://localhost:5173
- API
  - http://localhost:8000
