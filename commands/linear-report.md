---
description: "Linear 팀 진행 상황 요약 리포트 생성, 티켓 드릴다운, Slack 스케줄 리포트"
argument-hint: "[--team <name>] [--project <name>] [--assignee <name>] [--period daily|weekly] [--schedule <cron>] [--slack <channel>] [--list-schedules] [--remove-schedule <id>]"
---

# Linear Report

Linear 이슈 데이터를 조회하여 PM 관점의 요약 리포트를 생성합니다.

## Arguments

사용자 입력: $ARGUMENTS

아래 규칙에 따라 인자를 파싱하세요:

| 플래그 | 기본값 | 설명 |
|--------|--------|------|
| `--team <name>` | (전체) | 특정 팀 필터 |
| `--project <name>` | (전체) | 특정 프로젝트 필터 |
| `--assignee <name>` | (전체) | 특정 담당자 필터 |
| `--period daily\|weekly` | `weekly` | daily=1일, weekly=7일 |
| `--date <YYYY-MM-DD>` | (오늘) | 특정 날짜 기준으로 리포트 생성 (해당 날짜의 주간/일간) |
| `--schedule <cron-description>` | (없음) | 스케줄 등록 모드 |
| `--slack <channel-or-user>` | (없음) | Slack 전송 대상 |
| `--list-schedules` | (없음) | 등록된 스케줄 목록 |
| `--remove-schedule <id>` | (없음) | 스케줄 삭제 |

플래그 없이 호출하면 기본값(전체 팀, weekly)으로 리포트를 생성합니다.

## Routing

파싱된 인자에 따라 아래 모드 중 하나를 실행하세요:

1. `--list-schedules` → **스케줄 목록 모드** (Section: Schedule Management)
2. `--remove-schedule <id>` → **스케줄 삭제 모드** (Section: Schedule Management)
3. `--schedule` → **스케줄 등록 모드** (Section: Schedule Registration)
4. 그 외 → **리포트 생성 모드** (Section: Report Generation)

## Prerequisites Check

리포트 생성 전 환경변수를 확인하세요:

### Linear API Key 확인

`LINEAR_API_KEY` 환경변수가 설정되어 있어야 합니다. 없으면:
```
LINEAR_API_KEY 환경변수가 설정되지 않았습니다.
Linear Settings > Account > Security & Access에서 API Key를 발급하고 ~/.zshrc에 추가해 주세요:
export LINEAR_API_KEY="lin_api_xxxxx..."
```

### Slack User Token 확인 (--slack 플래그 사용 시에만)

`--slack` 플래그가 있을 때만 확인합니다. `SLACK_USER_TOKEN`이 없으면:
```
SLACK_USER_TOKEN 환경변수가 없어 Slack 전송을 건너뜁니다.
터미널에만 리포트를 출력합니다.
```

## Report Generation

아래 순서로 리포트를 생성하세요.

### Step 1: 기간 계산

**주간 기준점: 매주 화요일 오전 10:00 (KST)**

- `weekly` (기본): 직전 화요일 10:00 ~ 이번 화요일 10:00
  - 현재 시각이 화요일 10:00 이후라면: 오늘 화 10:00 ~ 지난 화 10:00
  - 현재 시각이 화요일 10:00 이전이라면: 지난 화 10:00 ~ 그 전 주 화 10:00
  - **전주 대비**: 해당 기간의 이전 7일간(지난주 화 10:00 ~ 그 전 주 화 10:00)과 비교하여 `[+/-N]` 표시

- `daily`: 어제 오전 10:00 ~ 오늘 오전 10:00 (KST 기준 1일)
  - **전일 대비**: 그 전날(그저께 10:00 ~ 어제 10:00)과 비교하여 `[+/-N]` 표시
  - daily 모드에서는 "7일 이상 In Progress" 섹션도 동일하게 표시하되, 리포트 헤더를 "Daily 리포트"로 변경

**`--date` 플래그로 특정 날짜 기준 리포트:**
- `--date 2026-04-01` → 해당 날짜를 "오늘"로 간주하고 위 규칙대로 기간 계산
- weekly + `--date 2026-04-01`: 04/01이 화요일이므로 03/25 화 10:00 ~ 04/01 화 10:00
- daily + `--date 2026-04-05`: 04/04 10:00 ~ 04/05 10:00
- `--date` 없으면 실제 오늘 날짜 사용

날짜 형식: ISO 8601 (예: 2026-04-01T01:00:00Z, KST 10:00 = UTC 01:00)

### Step 2: Linear에서 이슈 조회

**데이터 소스: Linear GraphQL API (직접 호출)**

Linear MCP는 사용하지 않습니다. 환경변수 `LINEAR_API_KEY`를 사용하여 GraphQL API를 직접 호출하세요.
`LINEAR_API_KEY`가 없으면 에러를 출력하고 중단: `"LINEAR_API_KEY 환경변수가 설정되지 않았습니다. ~/.zshrc에 추가해 주세요."`

**GraphQL API로 이슈 조회하는 방법:**
```bash
source ~/.zshrc 2>/dev/null; curl -s -X POST https://api.linear.app/graphql \
  -H "Authorization: $LINEAR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "{ team(id: \"OpenGateway\") { issues(filter: { updatedAt: { gte: \"2026-04-03T01:00:00Z\" } }, first: 100) { nodes { id identifier title priority state { name } assignee { name } createdAt updatedAt completedAt startedAt description url } } } }"}' | python3 -m json.tool
```

1. **필터 적용**: `--team`, `--project`, `--assignee` 플래그에 해당하는 필터를 적용합니다.
   - `--team`: Linear의 team name으로 필터링 (GraphQL: `team(id: "팀이름")`)
   - `--project`: Linear의 project name으로 필터링
   - `--assignee`: Linear의 assignee display name으로 필터링
   - 필터가 없으면: 사용자가 접근 가능한 전체 이슈를 대상으로 합니다.

2. **조회할 이슈 범위**:
   - 해당 기간 내에 **상태가 변경된** 이슈 (updatedAt 기준)
   - 해당 기간 내에 **새로 생성된** 이슈 (createdAt 기준)
   - 현재 **In Progress** 또는 **QA** 상태인 모든 이슈 (장기 정체 감지용)

3. **팀/프로젝트를 찾을 수 없는 경우**:
   - 사용 가능한 팀/프로젝트 목록을 조회하세요 (GraphQL: `{ teams { nodes { name key } } }`)
   - 출력: `"[입력값] 팀을 찾을 수 없습니다. 사용 가능한 팀: Team A, Team B, ..."`
   - 리포트 생성을 중단하세요

**에러 처리 명확화:**
- `LINEAR_API_KEY` 없음 → 에러 출력하고 중단

4. **데이터가 없는 경우**:
   - 출력: `"해당 기간(MM/DD ~ MM/DD)에 활동이 없습니다."`
   - 리포트 생성을 중단하세요

### Step 3: 리포트 포맷팅

조회된 데이터를 아래 형식으로 출력하세요:

```
## Linear [기간] 리포트 — [팀/프로젝트/담당자명] (MM/DD ~ MM/DD)

### 상태 흐름
- Done: N건 (이번 [기간] 완료)
- In Progress → Done: N건
- Backlog → In Progress: N건
- 새로 생성: N건

### PO 인사이트

완료된 주요 항목
- [ISSUE-ID]: [이슈 제목] (@담당자) — 생성 MM/DD → 완료 MM/DD
  [이슈 description이 있으면 1줄 요약]
- ...

7일 이상 현재 상태 정체
- [ISSUE-ID]: [이슈 제목] (@담당자) — [현재상태] N일째 (총 경과 N일, 생성 MM/DD)
  [이슈 description이 있으면 1줄 요약]
- ...
(주의: 반드시 get_issue로 개별 조회하여 updatedAt/attachments 기반 체류일 사용. startedAt만으로 계산하지 말 것)

블로커/높은 우선순위 미착수
- [ISSUE-ID]: [이슈 제목] (우선순위, 현재 상태) — 생성 MM/DD
  [이슈 description이 있으면 1줄 요약]
- ...

### 요약 수치

**상태별 요약:**
| 상태 | 건수 | [전기 대비 +/-N] |
|------|------|------------------|
| Done | N | [+/-N] |
| In Progress | N | [+/-N] |
| Todo/Backlog | N | [+/-N] |

**우선순위별 요약:**
| Priority | Done | 평균 리드타임 | IP/QA | 평균 체류일 | Todo/Backlog | 평균 대기일 |
|----------|------|-------------|-------|-----------|-------------|-----------|
| Urgent | N | N.N일 | N | N.N일 | N | N.N일 |
| High | N | N.N일 | N | N.N일 | N | N.N일 |
| Medium | N | N.N일 | N | N.N일 | N | N.N일 |
| Low | N | N.N일 | N | N.N일 | N | N.N일 |

### 우선순위 역전 경고

기간 내 Medium/Low가 완료되었는데 동일 기간에 Urgent/High이 미착수(Todo/Backlog)로 남아있는 경우 경고를 출력하세요:
```
⚠️ 우선순위 역전: OG-99(Medium) 완료 — OG-113(High) 미착수 상태
```
역전이 없으면 이 섹션을 생략합니다.
```

**PO 인사이트 기준:**
- **완료된 주요 항목**: 기간 내 Done 전환된 이슈. 우선순위 High 이상을 먼저 표시, 나머지는 그 아래.
- **장기 In Progress/QA**: 현재 In Progress 또는 QA 상태인 이슈 중, 현재 상태 체류일(아래 "리드타임/체류일 계산" 규칙으로 계산)이 7일 이상인 이슈. 반드시 `get_issue`로 개별 조회하여 `updatedAt`과 attachments(PR) 날짜를 교차 확인한 후 표시할 것. `startedAt`만으로 판별하지 말 것 — `startedAt`은 최초 In Progress 진입일이므로 상태가 변경된 후에도 갱신되지 않음.
- **블로커/미착수**: 우선순위 Urgent 또는 High이면서 현재 Backlog(또는 미시작 상태)인 이슈.

**날짜 및 체류일 표시 규칙:**
- 완료 항목: `생성 MM/DD → 완료 MM/DD (N일)` — 리드타임(createdAt~completedAt) 표시
- In Progress/QA 항목: `[이슈 제목] — [현재상태] N일째, [현재Priority] N일째 (생성 MM/DD)` — 상태 체류일 + 우선순위 유지일 표시
- Todo/Backlog 항목: `[이슈 제목] — Todo N일째, [현재Priority] N일째 (생성 MM/DD)` — 대기일 + 우선순위 유지일 표시

**우선순위 유지일 계산:**
- GraphQL 히스토리에서 `toPriority`가 현재 우선순위와 일치하는 가장 최근 항목의 `createdAt`이 현재 우선순위 설정일입니다.
- 우선순위 유지일 = 오늘 - 현재 우선순위 설정일
- Priority 값 매핑: 0=No priority, 1=Urgent, 2=High, 3=Medium, 4=Low
- 이슈 생성 이후 우선순위가 한 번도 변경되지 않았으면, 생성일부터 유지된 것으로 계산

**리드타임/체류일 계산 (Linear GraphQL API 사용):**
- 리드타임 = completedAt - createdAt (일 단위)
- **현재 상태 체류일**: Linear GraphQL API의 `issueHistory`를 사용하여 **정확한 상태 전환 날짜**를 조회합니다.
  - 환경변수 `LINEAR_API_KEY`가 설정되어 있어야 합니다.
  - 아래 curl 명령으로 이슈의 상태 변경 이력을 조회하세요:
  ```bash
  source ~/.zshrc 2>/dev/null; curl -s -X POST https://api.linear.app/graphql \
    -H "Authorization: $LINEAR_API_KEY" \
    -H "Content-Type: application/json" \
    -d '{"query": "{ issue(id: \"[ISSUE-ID]\") { history(first: 30) { nodes { createdAt fromState { name } toState { name } fromPriority toPriority } } } }"}' | python3 -m json.tool
  ```
  - 히스토리에서 `toState`가 현재 상태와 일치하는 가장 최근 항목의 `createdAt`이 현재 상태 진입일입니다.
  - 체류일 = 오늘 - 현재 상태 진입일
- **리포트에 표시되는 모든 미완료 이슈(In Progress, QA, Todo 등)에 대해 이 GraphQL 호출로 정확한 상태 체류일과 우선순위 유지일을 확인할 것**. MCP `get_issue`의 `startedAt`은 최초 In Progress 진입일이므로 부정확합니다.
  - 이슈가 많은 경우, GraphQL의 `issues` 쿼리에서 팀+상태 필터로 한 번에 이슈 ID 목록을 가져온 후, 각 이슈의 `history`를 개별 조회합니다.
  - 성능을 위해 GraphQL 호출은 병렬로 실행하세요 (여러 curl 호출을 동시에).
- `LINEAR_API_KEY`가 없으면 에러 출력하고 중단
- 대기일 = 오늘 - createdAt
- 우선순위별 평균: 해당 기간 내 각 우선순위의 이슈들의 평균값

**드릴다운에서 상태/우선순위 변경 이력 보기:**
이슈 드릴다운 시 (`"OG-59 상세히 보여줘"`) 위 GraphQL 쿼리로 전체 히스토리를 조회하고 타임라인 + 현재 상태/우선순위 유지일을 표시:
```
OG-59 타임라인:
03/10 생성 (Medium) → 03/24 Priority Medium→High → 03/27 Backlog→Todo → 03/30 Todo→In Progress + Priority High→Urgent → 04/03 In Progress→QA (현재)

현재 상태: QA (04/03~, 1일째)
현재 Priority: Urgent (03/30~, 5일째)
총 경과: 25일 (생성~현재)
```

**이슈 내용 요약 규칙:**
- 이슈의 description 필드가 비어있지 않으면, 해당 내용을 1줄(30자 이내)로 요약하여 이슈 항목 아래에 들여쓰기로 표시합니다.
- description이 비어있거나 null이면 요약 줄을 생략합니다.

**비교 기준:**
- `weekly`: 이번 주 vs 지난 주 — 상태별 요약 테이블에 `[전주 대비 +/-N]` 열 표시
- `daily`: 오늘 vs 어제 — 상태별 요약 테이블에 `[전일 대비 +/-N]` 열 표시
- 두 모드 모두 비교 열을 표시합니다.

### Step 4: 드릴다운 안내

리포트 출력 후 마지막에 아래 안내를 추가하세요:

```
---
특정 티켓의 상세 이력을 보려면 이슈 ID를 알려주세요. (예: "OG-125 상세히 보여줘")
특정 담당자의 활동을 보려면 이름을 알려주세요. (예: "김철수 이번 주 활동")
```

## Drill-down

리포트 출력 후 사용자가 후속 질문을 하면, 아래 패턴에 따라 Linear GraphQL API로 상세 데이터를 조회하세요.

### 이슈 ID로 드릴다운

사용자 입력 패턴: `"[ISSUE-ID] 상세히 보여줘"`, `"[ISSUE-ID] 히스토리"`, 또는 이슈 ID만 언급

Linear GraphQL API로 해당 이슈를 조회하고 아래 형식으로 출력하세요:

```
## [ISSUE-ID]: [이슈 제목]

**현재 상태**: [상태] | **담당자**: @[이름] | **우선순위**: [우선순위]
**생성일**: YYYY-MM-DD | **마지막 수정**: YYYY-MM-DD

### 상태 변경 타임라인
- YYYY-MM-DD HH:MM — [이전 상태] → [새 상태] (by @[변경자])
- ...

### 코멘트
- YYYY-MM-DD HH:MM @[작성자]: [코멘트 내용]
- ...

### 담당자 변경 이력
- YYYY-MM-DD — @[이전 담당자] → @[새 담당자]
- ...

### 라벨 변경 이력
- YYYY-MM-DD — 추가: [라벨명] / 제거: [라벨명]
- ...
```

### 담당자별 활동 조회

사용자 입력 패턴: `"[이름] 이번 주 활동"`, `"[이름]이 뭐 했어?"`

해당 담당자에게 할당된 이슈 중 기간 내 변경된 이슈를 조회하고, 리포트와 동일한 형식으로 출력하세요. `--assignee [이름] --period weekly`와 동일한 결과입니다.

## Schedule Registration

`--schedule` 플래그가 있으면 리포트를 즉시 생성하지 않고, 반복 스케줄을 등록합니다.

### cron 표현식 변환

사용자가 자연어로 입력한 스케줄을 cron 5-field 표현식으로 변환하세요:

| 사용자 입력 | cron 표현식 | 설명 |
|------------|-------------|------|
| `weekdays 9am` | `3 9 * * 1-5` | 평일 오전 9:03 |
| `monday 10am` | `7 10 * * 1` | 월요일 오전 10:07 |
| `friday 5pm` | `53 16 * * 5` | 금요일 오후 4:53 |
| `daily 8am` | `11 8 * * *` | 매일 오전 8:11 |

:00과 :30 정각은 피하세요 (서버 부하 분산).

### CronCreate 호출

아래와 같이 CronCreate 도구를 호출하세요:

- `cron`: 변환된 cron 표현식
- `recurring`: true
- `durable`: true (세션 종료 후에도 유지)
- `prompt`: 아래 형식으로 구성

prompt 값:
```
/linear-report [원래 필터 플래그] --slack [slack 대상]
```

예시: 사용자가 `/linear-report --schedule "weekdays 9am" --team Backend --slack #backend-updates` 를 실행한 경우:

```
CronCreate(
  cron: "3 9 * * 1-5",
  recurring: true,
  durable: true,
  prompt: "/linear-report --team Backend --slack #backend-updates"
)
```

등록 완료 후 출력:

```
스케줄이 등록되었습니다.
- ID: [job-id]
- 스케줄: 평일 오전 9시 (3 9 * * 1-5)
- 필터: --team Backend
- Slack 전송: #backend-updates
- 자동 만료: 7일 후 (YYYY-MM-DD)

참고: 스케줄은 Claude Code 세션이 활성화된 동안에만 동작합니다.
durable 모드로 설정되어 재시작 후에도 유지됩니다.
```

### --slack 없이 --schedule만 사용한 경우

Slack 대상 없이 스케줄만 등록하면, cron 실행 시 터미널에 리포트를 출력합니다. 사용자에게 안내:

```
스케줄이 등록되었습니다. (Slack 전송 없음 — 터미널에 출력)
Slack 전송을 원하시면 --slack 플래그를 추가해 주세요.
```

## Schedule Management

### --list-schedules

CronList 도구를 호출하여 등록된 모든 스케줄을 조회하고, 아래 형식으로 출력하세요:

```
## 등록된 Linear Report 스케줄

| ID | 스케줄 | 필터 | Slack 대상 | 다음 실행 |
|----|--------|------|-----------|-----------|
| [id] | 평일 09:03 | --team Backend | #backend-updates | YYYY-MM-DD HH:MM |
| [id] | 월요일 10:07 | --project "Open Gateway" | @suwon | YYYY-MM-DD HH:MM |

스케줄 삭제: `/linear-report --remove-schedule <id>`
```

등록된 스케줄이 없으면:
```
등록된 스케줄이 없습니다.
새 스케줄 등록: /linear-report --schedule "weekdays 9am" --team Backend --slack #backend-updates
```

### --remove-schedule <id>

CronDelete 도구를 호출하여 해당 ID의 스케줄을 삭제하세요.

성공 시:
```
스케줄 [id]가 삭제되었습니다.
```

ID를 찾을 수 없는 경우:
```
스케줄 [id]를 찾을 수 없습니다.
등록된 스케줄 확인: /linear-report --list-schedules
```

## Slack Delivery

`--slack` 플래그가 있으면 (스케줄 모드가 아닌 경우) 리포트를 터미널에 출력한 뒤 Slack에도 전송합니다.

### Slack 포맷 변환

터미널 출력 내용을 Slack mrkdwn 포맷으로 변환하세요. **가시성을 최우선으로** 합니다:

**구조 구분 규칙:**
1. **섹션 제목**: `*볼드*` + 이모지 프리픽스로 시각적 구분
   - 리포트 헤더: `:bar_chart: *Linear Weekly 리포트 — OpenGateway (03/25 화 ~ 03/31 화)*`
   - 상태 흐름: `:chart_with_upwards_trend: *상태 흐름*`
   - 완료 Urgent: `:white_check_mark: *완료 — Urgent (6건)*`
   - 완료 High: `:large_blue_circle: *완료 — High (3건)*`
   - 장기 정체: `:warning: *7일+ In Progress*`
   - 미착수: `:red_circle: *미착수 Urgent/High (8건)*`
   - 핵심 관찰: `:bulb: *핵심 관찰*`
2. **섹션 사이에 구분선 `———————————————` 추가** — Slack은 연속 빈 줄을 축소하므로, 섹션 구분에 유니코드 em dash 구분선(———)을 사용. 구분선 위아래로 빈 줄 1개씩 추가. 이슈 항목 사이에도 빈 줄 1개 추가
3. **담당자별 테이블**: 코드 블록(```)으로 감싸서 정렬 유지
4. **이슈 항목**: 이슈 ID를 Linear 링크로 변환하고, 요약은 들여쓰기 없이 `>` 인용으로 표시
   - `<https://linear.app/team/issue/OG-142|OG-142>: 제목 (@담당자) — 03/19→03/26`
   - `> 프로바이더별 reasoning 파라미터 변환 규칙 구현`
   - Linear workspace slug는 GraphQL API `{ organization { urlKey } }` 로 조회하여 확인하세요
5. **핵심 관찰**: 각 항목 앞에 번호 대신 `•` 사용하고, 강조할 수치는 `*볼드*` 처리
6. **길이 제한**: Slack 메시지는 3000자를 초과하지 않도록 하세요
   - 초과 시: PO 인사이트의 각 섹션에서 상위 5건만 표시
   - 마지막에 추가: `"전체 리포트는 Claude Code에서 /linear-report로 확인하세요"`

**Slack 포맷 예시:**
```
:bar_chart: *Linear Weekly 리포트 — OpenGateway (03/25 화 ~ 03/31 화)*

———————————————

:chart_with_upwards_trend: *상태 흐름*
Done: *15건* | 새로 생성: *16건* | IP/QA: *7건*

```담당자    | Done | IP/QA
최병현    |    8 |     4
조하담    |    7 |     2```

———————————————

:white_check_mark: *완료 — Urgent (6건)*

• <https://linear.app/.../OG-79|OG-79>: 파라미터 변환 규칙 openrouter P1~P2 (@최병현) — 03/19→03/26
> 프로바이더별 reasoning 파라미터 변환 규칙 구현

• <https://linear.app/.../OG-81|OG-81>: call record 발행 책임 단일화 (@최병현) — 03/23→03/26
> call record 이중 발행 문제 근본 해결

———————————————

:warning: *7일+ 현재 상태 정체*

• <https://linear.app/.../OG-59|OG-59>: 모델 yaml modality 추가 phase 3 (@조하담) — QA *1일째* (총 25일, 생성 03/10) Urgent
> 모델 리스트에 vision/thinking 지원 구분 추가

———————————————

:red_circle: *미착수 Urgent/High (8건)*

• OG-115: vllm openai spec 지원 *Urgent* — 03/31

• OG-113: 스마트 라우팅 레이어 설계 *High* — 03/31
> 모델 해석·가용성·비용 기반 최적 경로 결정

———————————————

:bulb: *핵심 관찰*

• 2인 체제 *15건 완료* — 03/26 배치 완료 8건
• OG-59 QA *1일째* (총 25일) Urgent — 상태 전환 확인
• 16 생성 vs 15 완료 — 백로그 안정
```

### Slack 전송 (API 직접 호출)

**데이터 소스: Slack API (직접 호출)**

Slack MCP는 사용하지 않습니다. 환경변수 `SLACK_USER_TOKEN`을 사용하여 Slack API를 직접 호출하세요.
`SLACK_USER_TOKEN`이 없으면 Slack 전송을 건너뛰고 터미널에만 출력: `"SLACK_USER_TOKEN 환경변수가 없어 Slack 전송을 건너뜁니다."`

```bash
# 사용자 이름으로 user_id 조회 (@username 인 경우)
source ~/.zshrc 2>/dev/null; curl -s 'https://slack.com/api/users.list?limit=200' \
  -H "Authorization: Bearer $SLACK_USER_TOKEN" | python3 -c "
import json, sys
data = json.load(sys.stdin)
for u in data.get('members', []):
    if u.get('real_name','').find('검색이름') >= 0 or u.get('name','').find('검색이름') >= 0:
        print(u['id'], u.get('real_name',''))
"

# 메시지 전송 (DM: channel=user_id, 채널: channel=channel_id)
source ~/.zshrc 2>/dev/null; curl -s -X POST 'https://slack.com/api/chat.postMessage' \
  -H "Authorization: Bearer $SLACK_USER_TOKEN" \
  -H 'Content-Type: application/json; charset=utf-8' \
  -d '{"channel": "[USER_ID_OR_CHANNEL_ID]", "text": "[리포트 내용]"}'
```

**채널 이름으로 channel_id 조회 (#channel-name 인 경우):**
```bash
source ~/.zshrc 2>/dev/null; curl -s 'https://slack.com/api/conversations.list?types=public_channel,private_channel&limit=200' \
  -H "Authorization: Bearer $SLACK_USER_TOKEN" | python3 -c "
import json, sys
data = json.load(sys.stdin)
for c in data.get('channels', []):
    if c.get('name','') == '채널이름':
        print(c['id'], c.get('name',''))
"
```

**주의: Slack 메시지 길이 제한은 4000자.** 초과 시 여러 메시지로 분할 전송하세요.

- `--slack #channel-name` → 해당 채널에 전송
- `--slack @username` → 해당 사용자에게 DM 전송

전송 성공 시 터미널에 표시:
```
Slack 전송 완료: [대상] (API fallback 사용)
```

전송 실패 시:
```
Slack 전송 실패: [에러 메시지]
리포트는 위에 터미널에 출력되었습니다.
```

`SLACK_USER_TOKEN`도 없으면 Slack 전송을 건너뛰고 터미널에만 출력하세요.

## Error Handling

모든 모드에서 아래 에러 상황을 처리하세요:

| 상황 | 동작 |
|------|------|
| LINEAR_API_KEY 미설정 | Prerequisites Check 섹션의 안내를 출력하고 중단 |
| Slack MCP 미동작 (--slack 사용 시) | `SLACK_USER_TOKEN`으로 API fallback → 둘 다 실패 시 터미널에만 출력 |
| 팀/프로젝트를 찾을 수 없음 | `"[입력값]을 찾을 수 없습니다. 사용 가능한 목록: ..."` 출력 |
| 해당 기간 데이터 없음 | `"해당 기간(MM/DD ~ MM/DD)에 활동이 없습니다."` 출력 |
| --schedule 인자 파싱 실패 | `"스케줄 형식을 인식할 수 없습니다. 예시: weekdays 9am, monday 10am"` 출력 |
| CronDelete ID 없음 | `"스케줄 [id]를 찾을 수 없습니다."` + --list-schedules 안내 |
| Slack 전송 실패 | `"Slack 전송 실패: [에러]"` + 터미널 리포트는 정상 출력 |
| Linear API 호출 실패 | `"Linear 데이터 조회 중 오류가 발생했습니다: [에러]. LINEAR_API_KEY를 확인해 주세요."` |

**에러 우선순위**: 인증 에러 > 필터 에러 > 데이터 에러 > 전송 에러
인증 에러 시 다른 처리 없이 즉시 중단합니다.
