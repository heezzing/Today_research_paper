# Today_research_paper

Hugging Face에 새로 올라온 AI 논문을 하루에 한 번 골라, GitHub Models로 쉬운 말 리뷰를 쓰고 받는 사람별로 메일을 보내는 자동화입니다. 2026년 6월 20일까지 돌았고, 지금은 멈춰 있습니다.

## 파이프라인

```
[Hugging Face 새 논문 고르기] → [Jina Reader로 초록 읽기] → [GitHub Models로 리뷰 쓰기] → [Gmail 발송]
```

- 실행 주기: 하루 한 번, GitHub Actions (한국 시간 낮 12시 전후)
- 논문 출처: Hugging Face Daily Papers에 새로 올라온 논문 (추천 수로 정렬하지 않음)
- 리뷰 모델: `gpt-4o-mini` (GitHub Models, GITHUB_TOKEN으로 무료 사용)

## 돌아간 기록

기록이 남아 있는 2026년 5월 1일부터 6월 20일까지 51번 실행해, **50번(98%)은 메일까지 보냈습니다.**

6월 17일 하루는 메일을 못 받았습니다.

- **왜 못 받았나**: 하루에 한 번만 실행하는데, 그날은 시작하고 2초 만에 오류가 났습니다. 다시 시도하게 짜지 않은 제 실수로 그날은 그대로 끝났습니다.
- **무슨 오류였나**: 오류 기록은 깃허브 보관 기간이 지나 볼 수 없었습니다. 논문 목록을 받거나 AI를 처음 부르는 때라, 바깥 서비스의 오류로 보입니다. 앞뒤 날과 코드가 같았고, 그날 설치된 라이브러리로 다시 돌려 봐도 문제가 없었습니다.
- **고칠 곳**: 오류가 나면 잠시 뒤 다시 시도하기

## 수신자 설정

| 수신자 | 논문 수 | 수집 방식 |
|---|---|---|
| 수신자 1 | 2편 | 새로 올라온 논문 2편 |
| 수신자 2 | 3편 | Physical AI / VLA 키워드로 고름 (없으면 새로 올라온 논문) |

> 수신자 이메일은 환경변수(`RECIPIENT_EMAIL`, `RECIPIENT_2_EMAIL`)로 관리

## 프로젝트 구조

```
mcp-servers/
├── daily_review.py             # 메인 스크립트 (수집 → 리뷰 → 발송)
├── requirements.txt            # openai, requests
├── .env                        # 수신자 이메일 등 환경변수 (git 제외)
├── .github/
│   └── workflows/
│       └── daily_review.yml   # GitHub Actions 스케줄 워크플로우
└── AI_research_paper/          # ScholarScope MCP 서버 (공개 도구)
    ├── src/
    │   ├── server.py
    │   ├── api_requests.py
    │   ├── schemas.py
    │   └── utils.py
    └── pyproject.toml
```

## GitHub Actions Secrets 설정

| Secret | 설명 |
|---|---|
| `GITHUB_TOKEN` | 자동 제공 — 별도 등록 불필요 |
| `GMAIL_USER` | 발신 Gmail 주소 |
| `GMAIL_APP_PASSWORD` | Gmail 앱 비밀번호 |
| `RECIPIENT_EMAIL` | 수신자 1 이메일 |
| `RECIPIENT_2_EMAIL` | 수신자 2 이메일 |

## 로컬 실행

```bash
# .env 파일에 환경변수 설정
cp .env.example .env  # 또는 직접 작성

export GITHUB_TOKEN=your_github_token
pip install -r requirements.txt
python daily_review.py
```

## MCP 서버 (로컬 개발)

Claude Code에서 논문 리뷰를 직접 요청할 때 쓰려고 연결한 공개 MCP 서버 6개입니다.

| MCP 서버 | 역할 |
|---|---|
| `arxiv` | arxiv 전용 검색 및 트렌드 분석 |
| `paper-search` | 여러 논문 저장소에서 검색하고 내려받기 |
| `scholarscope` | OpenAlex API로 논문 검색 및 전문 fetch |
| `firecrawl` | 다른 방법이 안 될 때 논문 페이지 읽기 |
| `filesystem` | 로컬 파일 접근 |
| `google-drive` | 결과물 저장/공유 |

ScholarScope MCP 실행:
```bash
cd AI_research_paper
uv run fastmcp run src/server.py
```
