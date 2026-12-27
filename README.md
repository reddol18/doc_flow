<h1><picture><source media="(prefers-color-scheme: dark)" srcset="graphics/header-dark.svg"><img src="graphics/header-light.svg" alt="docflow — 스캔 공문서 색인 플랫폼" width="830"></picture></h1>

소스 코드는 비공개입니다. 사람이 기여한 부분은 [아래](#사람이-기여한-부분)에 있습니다.

1990년대 공문서 스캔 묶음(철)을 올리면 **문서별로 나누고 → 색인 4칸(문서번호·시행일자·수신·제목)을 뽑고 →
자신 없는 칸만 사람에게 넘기고 → 검색**까지 하는 프로토타입입니다.
기록물 디지털화 현장에서 사람이 쪽마다 손으로 치던 색인 입력을 "검토 필요" 표시가 붙은 칸 확인으로 바꾸는 것이 목표입니다.

- OCR: **PaddleOCR**(한국어, CPU, 로컬) + 손글씨 칸만 **GPT 비전**으로 재판독
- 흐름: **LangGraph** — 문서별 병렬 하위 그래프, 칸 위치 재탐색 순환, `interrupt()`로 사람 검토 후 재개, Postgres 체크포인트
- 검색: **Qdrant**(벡터) + Postgres(낱말) → RRF로 합침, 근거 문서를 단 GPT 답변
- 실행: **Kubernetes**(k3s) 위 FastAPI 서비스, 대시보드는 **Next.js**

## 대표 기여

<p><a href="cards/07.md"><picture><source media="(prefers-color-scheme: dark)" srcset="graphics/highlight-1-dark.svg"><img src="graphics/highlight-1-light.svg" alt="배포 전 디스크 여유 확인을 의무로 정함. Claude의 실수로 디스크가 차 운영이 멈추자 배포 전 여유 확인을 의무로 정했다. 확인에 빈틈이 있어 한 번 더 내려갔고, 기준을 더한 뒤에는 배포를 실제로 막았다. (조건·원칙 제시 · 2026-11-07. 처음 꺼낸 쪽: 원인 보고는 Claude, 의무 규칙은 본인)" width="264"></picture></a>
<a href="cards/02.md"><picture><source media="(prefers-color-scheme: dark)" srcset="graphics/highlight-2-dark.svg"><img src="graphics/highlight-2-light.svg" alt="외부 모델 시험에 쓸 문서를 직접 만들기로 함. 외부 GPU 시험에 쓸 문서를 직접 만들자고 제안했다. 생성기는 Claude가 만들었고, 합성 점수는 모델 순위 비교에만 쓴다. (제안 · 2026-11-18. 처음 꺼낸 쪽: 반출 확인은 Claude, 데이터를 직접 만들자는 제안은 본인)" width="264"></picture></a>
<a href="cards/01.md"><picture><source media="(prefers-color-scheme: dark)" srcset="graphics/highlight-3-dark.svg"><img src="graphics/highlight-3-light.svg" alt="개발 과정도 평가하는 절차를 세움. 평가할 대상은 LLM 응답이 아니라 구현부터 배포까지의 개발 과정이라고 바로잡았다. 세부 절차는 Claude가 설계했고, 목표 대조 리뷰가 실제 PR에서 빠진 시험을 찾아냈다. (바로잡음 · 2026-11-03. 처음 꺼낸 쪽: 본인)" width="264"></picture></a></p>

사람의 제안과 판단 가운데 고른 것입니다. 구현은 대부분 Claude가 했습니다. [모든 카드 보기](#사람이-기여한-부분)

## 화면

<table>
<tr>
<td width="50%" valign="top"><a href="images/01-dashboard.png"><img src="images/01-dashboard.png" alt="docflow 대시보드: 철 수, 처리한 쪽, 문서, 검토 필요 문서, 비용과 철마다의 처리 상태"></a><br>대시보드. 검토 필요 83%는 확인할 칸이 하나라도 있는 문서의 비율이며, 칸의 비율이 아닙니다. 완료된 철의 수정값은 사람이 아니라 스크립트가 넣었습니다.</td>
<td width="50%" valign="top"><a href="images/02-search.png"><img src="images/02-search.png" alt="검색 화면: 도로점용허가 회신으로 찾은 문서 10건과 벡터·낱말 순위"></a><br>검색. 벡터 순위와 낱말 순위를 합친 결과입니다.</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="images/03-progress.png"><img src="images/03-progress.png" alt="LangGraph 진행 단계: OCR, 문서 나누기, 문서별 하위 그래프, 검토 표시를 지나 사람 검토에서 멈춘 상태"></a><br>진행 단계. 사람 검토에서 멈춰 입력을 기다립니다. 쪽당 11.7초는 이 화면을 찍은 PC의 값이고, 아래 시뮬레이션의 9초는 맥에서 잰 값입니다.</td>
<td width="50%" valign="top"><a href="images/04-review.png"><img src="images/04-review.png" alt="검토 화면: 원본 머리부 그림 아래에 문서번호와 시행일자 칸, 잘라낸 손글씨, 검토 표시"></a><br>결과 검토·수정. 본문 추출과 손글씨 판독이 시행일자를 다르게 읽어 '불일치' 표시가 붙었습니다.</td>
</tr>
</table>

네 화면은 모두 docflow의 합성 문서 생성기로 만든 지어낸 문서를 실제로 처리한 모습입니다. GPT라고 적힌 단계도 로컬 모델로 돌려서 비용이 0으로 나옵니다. 입력칸과 검색의 예시 글은 지어낸 값으로 바꿨습니다. 그림을 누르면 크게 열립니다.

## 기능

- **[색인 칸 스키마](docs/index-schema.md)** — 기관마다 다른 색인 칸과 추출 방식, 기계 검수 규칙을 코드가 아니라 YAML로 정합니다.
- **[검토 단계 설정](docs/review-steps.md)** — 검토 단계의 수와 역할, 전수·표본 검사, 반려 규칙을 설정으로 바꿉니다.
- **[검수 오류목록](docs/error-list.md)** — 고친 칸과 반려 기록에서 철 단위 오류목록 엑셀을 만듭니다.
- **[문건 종류별 목록](docs/document-kinds.md)** — 문서 종류를 제안하고 사람이 확정하면 종류별 목록을 엑셀로 냅니다.
- **[납품 형식 출력·일괄 삭제](docs/delivery.md)** — 빈칸과 형식을 검증한 뒤 납품 양식 엑셀로 내보내고, 내보낸 철을 한꺼번에 지웁니다.
- **[감사 로그·오류](docs/audit-log.md)** — 감사 로그는 누가 언제 무엇을 했는지를 원문 값 없이 남깁니다.
- **[LLM 입력 경계](docs/llm-input-boundary.md)** — 문서에 심어진 문장이 추출과 답변을 조종하지 못하게 입력을 나누고 근거를 확인합니다.

## 구조

```mermaid
%%{init: {"flowchart": {"rankSpacing": 30, "nodeSpacing": 30}}}%%
flowchart TB
  B["브라우저"] -->|https| W["web<br>Next.js"]
  W -->|/api| D["docflow<br>FastAPI<br>LangGraph<br>PaddleOCR"]
  D --> P[("Postgres<br>문서 색인<br>비용 장부<br>노드 이벤트<br>체크포인트")]
  D --> Q[("Qdrant<br>문서 벡터")]
  D --> O["OpenAI<br>4칸 추출<br>손글씨 판독<br>임베딩"]
```

k3s 위에서 돕니다. 네트워크는 기본 차단이고, web에서 docflow로, docflow에서 아래 세 곳으로 가는 길만 엽니다. 추출과 손글씨 판독은 `gpt-4.1-mini`, 임베딩은 `text-embedding-3-small`입니다.

### LangGraph 흐름

```mermaid
%%{init: {"flowchart": {"rankSpacing": 30, "nodeSpacing": 30}}}%%
flowchart TB
  ocr["ocr"] --> split["split<br>문서 나누기"]
  split -->|문서마다 Send, 병렬 4| doc
  subgraph doc["문서별 하위 그래프"]
    direction TB
    extract["extract<br>칸 추출"] --> locate["locate<br>칸 찾기"]
    locate -->|못 찾음| widen["widen<br>범위 넓힘"]
    widen --> locate
    locate --> read["read<br>손글씨 판독"] --> merge["merge"]
  end
  doc --> validate["validate<br>검토 표시"]
  validate -->|검토 필요| review["review<br>interrupt로 멈춤"]
  validate -->|없음 또는 auto| index["index<br>색인"]
  review --> index
```

**왜 LangGraph인가:** 사람 검토에서 몇 시간 멈췄다 이어 가야 하고(체크포인트), 문서마다 병렬로 돌리고(Send + reducer),
칸을 못 찾으면 다시 찾는 순환이 있고, 어떤 경로를 지났는지가 남아야 자동 처리율을 잴 수 있기 때문입니다.

<details>
<summary>노드마다 하는 일</summary>

| 노드 | 하는 일 |
|---|---|
| ocr | 쪽 이미지 → 단어 상자·줄 텍스트. 쪽마다 결과를 저장해 재실행 시 건너뜀 |
| split | 규칙으로 문서 시작 쪽 판별 (머리부 기관명·우편번호 + 문서번호/시행일자) |
| extract | 첫 쪽 텍스트 → GPT가 색인 칸(스키마의 `prompt` 칸) + 확신도. OCR 오독은 문맥으로 교정, 수신은 규칙 보정 |
| locate / widen | 인쇄된 '문서번호'·'시행일자' 옆 손글씨 칸 위치. 못 찾으면 머리부 범위 40→48→56% |
| read | 손글씨 칸 이미지를 GPT 비전으로 판독. 확신도 = 토큰 확률 기하평균(logprobs) |
| validate | 검토 필요 표시: 형식·범위·흐름(같은 철 앞뒤 문서와 비교)·확신도 |
| review | `interrupt()`로 멈춤 → 대시보드에서 고친 값이 `Command(resume=…)`로 들어오면 이어 감 |
| index | Postgres upsert + 임베딩 → Qdrant |

</details>

## 부하 시뮬레이션 (breakscale_wrap)

200쪽짜리 철이 한꺼번에 올라오면 어떻게 되는지를 직접 만든 시뮬레이터 [breakscale_wrap](https://github.com/reddol18/breakscale_wrap)으로 돌렸습니다.
트래픽은 두 구성이 같습니다: 평소 분당 3쪽, 120~220초에 약 200쪽 몰림 (seed 1에서 210쪽).

<table>
<tr>
<td width="50%" valign="top"><a href="images/05-load-a-mac.gif"><img src="images/05-load-a-mac.gif" alt="A 구성 부하 시뮬레이션: 쪽 업로드, 철 대기열, OCR Pod, GPT 순서로 대기 쪽 수가 늘었다 줄어드는 모습"></a><br>A. 맥 k3s 1노드, OCR Pod 1개. 화면 시각은 실제의 30분의 1입니다.</td>
<td width="50%" valign="top"><a href="images/06-load-b-cloud.gif"><img src="images/06-load-b-cloud.gif" alt="B 구성 부하 시뮬레이션: OCR 워커가 6개로 늘어 대기열이 빨리 비는 모습"></a><br>B. 클라우드: 공유 대기열과 OCR 워커 Pod 1~6개. 화면 시각은 실제의 30분의 1입니다.</td>
</tr>
</table>

| | A. 맥 1노드 | B. 클라우드 |
|---|---|---|
| OCR 처리 상한 | 분당 6.7쪽 (쪽당 9초 × 1개) | 분당 40쪽 (6개) |
| 대기열 최대 | 약 190쪽 | 약 190쪽 |
| 몰림 끝 → 마지막 쪽 OCR 끝 | **약 56분** | **약 6분** (증설 대기 110초 포함) |
| 실패 | 0 (대기열이 받아 둠) | 0 |
| 몰림 1번에 더 드는 비용 | 0 | 노드 5대 × 약 12.5분 ≈ **$0.20** [가정: c6i.xlarge 서울 온디맨드 약 $0.19/h] |

**병목은 OCR CPU 하나뿐입니다.** GPT 단계(쪽당 약 2.8초, 동시 4건)는 B에서도 가동률 50% 안팎이라 처리 상한이 분당 약 85쪽입니다. 워커를 12개 넘게 늘리면 그다음은 GPT 동시 호출 수와 계정 분당 한도가 막힙니다.

위 표는 측정값이 아니라 시뮬레이션 결과입니다. 클라우드 자동 증설은 설정만 있고 실제로 재지 않았습니다.

- **[시뮬레이션 해석과 넣은 값](docs/load-simulation.md)** — 실패가 없는 이유, 클라우드로 옮길 때 바뀌는 것, 넣은 값의 출처와 모델의 한계입니다.

## 사람이 기여한 부분

사람이 무엇을 제안하고 바로잡고 정했는지를 세션 기록을 근거로 보여 줍니다. Claude와 함께 쓴 커밋은 개수만으로 사람의 기여를 알 수 없어서 커밋 수는 싣지 않았습니다.

| 제목 | 구분 | 처음 꺼낸 쪽 |
|---|---|---|
| [개발 과정도 평가하는 절차를 세움](cards/01.md)<br><sub>개발 절차 · 2026-11-03 ~ 2026-11-04</sub> | 바로잡음 | 본인 |
| [외부 모델 시험에 쓸 문서를 직접 만들기로 함](cards/02.md)<br><sub>데이터 · 2026-11-18 ~ 2026-11-27</sub> | 제안 | 반출 확인은 Claude, 데이터를 직접 만들자는 제안은 본인 |
| [LLM 심판을 사람 채점으로 검증](cards/03.md)<br><sub>평가 · 2026-11-23 ~ 2026-12-03</sub> | 직접 한 작업 | Claude가 먼저 꺼냄 |
| [상용 심판을 무료 한도 안에서 시험](cards/04.md)<br><sub>평가 · 2026-12-24</sub> | 제안 | 비교 계획과 비용 계산은 Claude, Gemini 무료 한도 제안은 본인 |
| [손 입력과 비교해 효과를 직접 측정](cards/05.md)<br><sub>측정 · 2026-11-27</sub> | 직접 한 작업 | Claude가 먼저 꺼냄 |
| [검색은 먼저 재고 나서 고치기](cards/06.md)<br><sub>품질 · 2026-11-04 ~ 2026-11-26</sub> | 직접 한 작업 | 불분명 |
| [배포 전 디스크 여유 확인을 의무로 정함](cards/07.md)<br><sub>운영 · 2026-11-07</sub> | 조건·원칙 제시 | 원인 보고는 Claude, 의무 규칙은 본인 |
| [리뷰를 어디서 끊을지 규칙으로 정함](cards/08.md)<br><sub>개발 절차 · 2026-11-22 ~ 2026-11-27</sub> | 조건·원칙 제시 | 본인 |
| [써 보고 찾은 검토 화면의 빈틈](cards/09.md)<br><sub>사용성 · 2026-11-04 ~ 2026-11-10</sub> | 직접 한 작업 | 본인 |

## 한눈에 보기

<p><picture><source media="(prefers-color-scheme: dark)" srcset="graphics/fact-1-dark.svg"><img src="graphics/fact-1-light.svg" alt="기간: 2026-10-29 ~ 2026-12-28" width="156"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="graphics/fact-2-dark.svg"><img src="graphics/fact-2-light.svg" alt="이슈: 138" width="156"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="graphics/fact-3-dark.svg"><img src="graphics/fact-3-light.svg" alt="병합된 PR: 127" width="156"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="graphics/fact-4-dark.svg"><img src="graphics/fact-4-light.svg" alt="입력한 프롬프트: 743" width="156"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="graphics/fact-5-dark.svg"><img src="graphics/fact-5-light.svg" alt="선택 창 답변: 178" width="156"></picture></p>

<details>
<summary>숫자 자세히</summary>

| | |
|---|---|
| 기간 | 2026-10-29 ~ 2026-12-28 |
| 이슈 | 138 (닫힘 96) |
| 병합된 PR | 127 |
| 언어 | Python 83%, PowerShell 6%, TypeScript 5%, Shell 5%, JavaScript 1% |
| 분석한 기록 | Claude Code 세션 3개, 직접 입력한 프롬프트 743개, 선택 창 답변 178개 |

</details>

Claude의 제안을 승인하거나 선택지를 고른 일은 기여로 세지 않았습니다. 구현은 대부분 Claude가 했습니다.

## 카드를 어떻게 확인했나

- 세션 기록에서 사람이 직접 입력한 글과 선택 창 답변만 뽑았습니다. 다른 에이전트가 보낸 글, 자동으로 들어간 글, 명령 출력은 뺐습니다.
- 각 입력 바로 앞에 Claude가 한 말을 함께 읽고, 누가 먼저 꺼낸 생각인지 구분했습니다. 이 구분은 Claude가 했고, 공개할 내용은 소유자가 승인했습니다.
- 카드에는 제안, 바로잡음, 조건 제시, 직접 한 작업으로 구분된 기록이 하나 이상 있어야 합니다. 승인만 있는 일은 코드가 거부합니다.
- 카드에 나온 숫자와 날짜가 근거에 있는지 코드로 대조했습니다.
- 근거마다 지문(SHA-256)을 `manifest.json`에 적었습니다. 원본이 있으면 공개한 뒤 바뀌지 않았는지 확인할 수 있습니다.

원본 근거는 요청하시면 검토 후 제출할 수 있습니다.

### 이 확인이 증명하지 않는 것

- 소유자가 스스로 발행한 자료이며 제3자의 인증이 아닙니다.
- 지문은 공개한 뒤 원본이 바뀌지 않았다는 것만 보여 줍니다. 내용이 사실인지, 공개하기 전에 고치지 않았는지는 증명하지 않습니다.
- 숫자 대조는 같은 숫자가 근거에 있다는 뜻일 뿐, 문장의 해석까지 맞다는 뜻은 아닙니다.
- 세션 기록 밖에서 한 일(회의, 다른 도구, 지워진 기록)은 나타나지 않습니다.

## 이 페이지를 만든 도구

이 페이지는 MCP 서버 `moni-proof` 도구로 만들었습니다. 비공개 저장소와 소유자의 Claude Code 세션 기록으로 이런 공개 페이지를 만드는 도구입니다. MCP는 Claude 같은 AI 도구에 기능을 붙이는 공개 규격입니다.
서버는 기록 추출, 숫자 대조, 비밀값 검사, 발행을 정해진 코드로만 하고 AI를 부르지 않습니다. 기록을 읽고 구분하는 일은 연결된 Claude가 합니다. 소유자가 직접 승인한 내용만 발행합니다.

이 페이지의 제품 소개는 비공개 저장소의 README를 바탕으로 했고, 공개하지 않을 부분은 빼거나 줄였습니다.
