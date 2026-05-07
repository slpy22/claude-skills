# Claude Code 자체 범용 스킬

Claude Code에서 사용하는 커스텀 스킬 모음.

## 스킬 목록

### crosscheck
질문/요청을 Gemini CLI, Codex CLI, Copilot CLI, Claude 4개 AI에 병렬 질의하고 종합 답변을 제공하는 교차 검증 스킬.

### pipeline
AI 교차 검증 파이프라인 — 작업을 분할하고 다단계 검증/수정을 자동 반복.

## 설치

각 스킬 폴더를 ~/.claude/skills/ 에 복사:

```bash
cp -r crosscheck ~/.claude/skills/
cp -r pipeline ~/.claude/skills/
```
