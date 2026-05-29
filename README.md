# claude-commands

Claude Code 커스텀 슬래시 커맨드 모음.

## Commands

### `/linear-report`

Linear 이슈를 조회해 PM 관점의 요약 리포트를 생성합니다. 티켓 드릴다운과 Slack 정기 리포트(cron) 스케줄링을 지원합니다.

```
/linear-report [--team <name>] [--project <name>] [--assignee <name>]
               [--period daily|weekly] [--date <YYYY-MM-DD>]
               [--schedule <cron>] [--slack <channel>]
               [--list-schedules] [--remove-schedule <id>]
```

**필요 환경변수**

- `LINEAR_API_KEY` — Linear Settings > Account > Security & Access에서 발급
- `SLACK_USER_TOKEN` — `--slack` 사용 시에만 필요

## 설치

```bash
cp commands/linear-report.md ~/.claude/commands/
```

복사 후 Claude Code에서 `/linear-report`로 호출합니다.
