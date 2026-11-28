# IdeaLens · 사업 아이디어 검토 RAG

신제품·사업 아이디어를 검토할 때 **관련 특허, 시장 자료, 다음 검증 과제**를 한 보고서에서 확인하는 팀 프로젝트입니다. 사용자가 입력한 아이디어를 초안으로 구조화한 뒤, KIPRIS 특허와 뉴스·DART 공시에서 근거를 찾아 종합합니다. 근거가 부족한 판단은 보고서에서 보류합니다.

![실제 Streamlit에서 실행한 IdeaLens 홈 화면](docs/images/idealens-home.png)

*공개 코드로 실행한 연구 시작 화면입니다.*

## 기술 스택

| 영역 | 기술 | 역할 |
|---|---|---|
| 화면과 API | Streamlit, FastAPI, Pydantic | 아이디어 입력, 조사 진행, 보고서와 응답 계약 |
| 검색 | ChromaDB, OpenAI 임베딩, BM25 | 의미·키워드 검색과 후보 문헌 비교 |
| 데이터 | KIPRIS Plus, NAVER 뉴스, DART OpenAPI | 특허, 뉴스, 기업 공시의 수집·정제 |
| 결과 | OpenAI, ReportLab, Markdown | 인용 검증, 종합 보고서와 파일 내보내기 |
| 개발 | Python 3.12, Docker Compose, pytest | 로컬 실행과 자동 검증 |

## 아키텍처

```mermaid
flowchart LR
    UI["Streamlit · 아이디어 입력"] --> Brief["검토 범위 확정"]
    Brief --> Patent["특허 검색·청구항 비교"]
    Brief --> Market["뉴스·기업 공시 검토"]
    Patent --> Evidence["근거 ID 검증"]
    Market --> Evidence
    Evidence --> Report["종합 보고서 · 다음 검증 과제"]
    Report --> Export["PDF·Markdown 내보내기"]
```

보고서에서 특허와 시장 근거를 각각 확인할 수 있습니다. 근거의 연결이 확인된 판단을 요약하고, 비용 가설·SWOT·비즈니스 모델 항목은 추가 검토용으로 제공합니다. [상세 아키텍처](docs/architecture.md) · [통합 분석 계약](docs/api_contract.md)

## 실행 방법

Docker Desktop을 실행하고 저장소 루트에서 다음을 실행합니다.

```sh
python3 scripts/idealens.py setup
python3 scripts/idealens.py ui
```

브라우저에서 `http://127.0.0.1:8505`를 엽니다. 실제 분석에는 `OPENAI_API_KEY`, 조회할 자료에 따른 API 키, 사용할 색인이 필요합니다. 환경변수는 [`.env.example`](.env.example)을 기준으로 개인 `.env`에서 설정합니다. [화면과 실행 안내](docs/ui-guide.md) · [개발·운영 참고](docs/operator-reference.md)

```sh
python3 scripts/idealens.py doctor
make test
```

## 프로젝트 구성

| 경로 | 내용 |
|---|---|
| [`frontend/`](frontend/) | Streamlit 화면, 작업 상태, 기록과 내보내기 |
| [`src/`](src/) | API, 수집, 검색, 근거 검증과 보고서 생성 |
| [`configs/`](configs/) · [`prompts/`](prompts/) | 분야별 검색 설정과 생성 계약 |
| [`evaluation/`](evaluation/) · [`tests/`](tests/) | 검색·응답 평가와 회귀 테스트 |
| [`scripts/idealens.py`](scripts/idealens.py) · [`docs/`](docs/) | 실행 도구와 기술 문서 |

팀 개발 흐름은 [AGENTS.md](AGENTS.md)를 따릅니다. 프로젝트의 협업 이력은 [팀 원본 저장소](https://github.com/LG-CNS-RAG-Project1/LG-CNS-RAG-Project)에서 확인할 수 있습니다.
