---
name: crosscheck
description: 질문/요청을 Gemini CLI, Codex CLI, Copilot CLI, Claude 4개 AI에 병렬 질의하고 종합 답변을 제공하는 교차 검증 스킬
user_invocable: true
arguments:
  - name: question
    description: 질문 또는 요청 내용
    required: true
---

# Crosscheck — 4-AI 교차 검증 답변 스킬

사용자의 질문을 Gemini, Codex(OpenAI), Copilot(GitHub), Claude 4개 AI에 동시에 보내고,
각 응답을 비교·종합하여 하나의 답변을 제공한다.

---

## 전제 조건

- **실행 환경**: Claude Code의 Bash 도구 (Git Bash/MSYS2)
- **외부 CLI**:
  - Gemini CLI: `gemini -o json` (stdin 파이프) — **모델 미지정 시 CLI 기본 최신 모델 사용**
  - Codex CLI: `codex exec --skip-git-repo-check -` (stdin 파이프)
  - Copilot CLI: `copilot -p "프롬프트"` — **비대화형 모드, 프롬프트는 셸 인자로 전달**
    - stdin 파이프 미지원 — `$(cat file)` 명령 치환으로 파일 내용을 인자에 주입
- **세션 디렉토리**: 현재 작업 디렉토리(CWD) 아래 `003_crosscheck/sessions/`
  - 스킬 호출 시 해당 폴더가 없으면 자동 생성 (`mkdir -p`)
  - 프로젝트마다 독립된 세션이 유지됨

---

## 세션 및 히스토리 관리

### 세션 디렉토리 결정

스킬 실행 시 가장 먼저 세션 경로를 확정한다:

```bash
SESSION_DIR="$(pwd)/003_crosscheck/sessions"
mkdir -p "$SESSION_DIR"
```

이후 모든 파일 경로는 이 `$SESSION_DIR` 기준:
- 히스토리: `$SESSION_DIR/active_session.md`
- 임시 프롬프트: `$SESSION_DIR/temp_prompt.txt`

### 세션 파일

- 경로: `$SESSION_DIR/active_session.md`
- 세션 시작 시 기존 파일이 없으면 새로 생성
- 사용자가 `/crosscheck` 를 처음 호출할 때 세션이 시작됨
- 세션은 명시적으로 리셋 요청이 있을 때까지 유지

### 히스토리 파일 형식

```markdown
# Crosscheck Session
Started: {YYYY-MM-DD HH:MM}

---

## [Context Summary]
(요약 영역 — 오래된 대화의 압축본이 여기에 위치)

---

## Q1
**Question**: {사용자 질문}

**Gemini** (`{모델명}`): {Gemini 응답 요약 — 핵심 포인트만}
**Codex** (`{모델명}`): {Codex 응답 요약 — 핵심 포인트만}
**Copilot** (`{모델명}`): {Copilot 응답 요약 — 핵심 포인트만}
**Claude** (`{모델명}`): {Claude 응답 요약 — 핵심 포인트만}
**Consensus**: {종합 결론 요약}

## Q2
...
```

### 슬라이딩 윈도우 + 요약 전략

히스토리가 커지면 Codex(~128K 토큰)에서 문제가 생긴다. 다음 규칙을 적용:

1. **최근 5턴**(`Q&A`)은 원문 유지
2. **그 이전 턴**은 Claude가 `[Context Summary]` 영역에 압축 요약으로 통합
3. **요약 트리거 조건**: 히스토리 파일이 **40KB**를 초과하면 자동으로 요약 수행
4. 요약 시 이전 `[Context Summary]`와 오래된 턴들을 합쳐 새로운 요약을 생성
5. 요약 후 오래된 턴의 원문은 삭제

### 프롬프트 구성

외부 CLI에 보내는 프롬프트는 다음 구조:

```
[이전 대화 맥락]
{Context Summary 내용}

{최근 N턴 원문}

[현재 질문]
{사용자의 새 질문}

위 대화 맥락을 참고하여 현재 질문에 답변하세요. 한국어로 답변하세요.
```

---

## 실행 절차

### STEP 0: 세션 디렉토리 확보

```bash
SESSION_DIR="$(pwd)/003_crosscheck/sessions"
mkdir -p "$SESSION_DIR"
```

### STEP 1: 세션 초기화

1. `$SESSION_DIR/active_session.md` 존재 여부 확인
2. 없으면 새 세션 파일 생성
3. 있으면 기존 히스토리 로드

### STEP 2: 히스토리 크기 점검

1. 히스토리 파일 크기 확인
2. 40KB 초과 시:
   - 최근 5턴을 제외한 이전 내용을 요약
   - `[Context Summary]` 갱신
   - 오래된 턴 원문 삭제
   - 갱신된 히스토리 파일 저장

### STEP 3: 프롬프트 준비

1. 히스토리에서 `[Context Summary]` + 최근 턴 추출
2. 현재 질문과 결합하여 프롬프트 텍스트 구성
3. `$SESSION_DIR/temp_prompt.txt`에 저장

### STEP 4: 4개 AI 병렬 질의

**중요: Gemini와 Codex는 파이프(stdin) 방식, Copilot은 `-p` 인자 방식으로 프롬프트를 전달한다.**

#### Gemini (Bash)
```bash
cat "$SESSION_DIR/temp_prompt.txt" | gemini -o json 2>&1
```
- **`-o json`으로 호출**하여 응답과 함께 사용된 모델명을 추출한다.
- JSON 출력의 `stats.models` 키에서 모델명 확인 (예: `"gemini-3-flash-preview"`)
- `response` 필드에서 실제 응답 텍스트 추출
- 모델은 지정하지 않음 → CLI 기본 설정의 최신 모델 사용
- 타임아웃: 180초

#### Codex (Bash)
```bash
cat "$SESSION_DIR/temp_prompt.txt" | codex exec --skip-git-repo-check - 2>&1
```
- 타임아웃: 180초
- **모델명 확인**: Codex는 응답에 모델명을 포함하지 않으므로, config에서 읽는다:
  ```bash
  grep '^model' ~/.codex/config.toml | head -1
  ```

#### Copilot (Bash)
```bash
copilot -p "$(cat "$SESSION_DIR/temp_prompt.txt")" 2>&1
```
- **stdin 파이프 미지원** — `$(cat file)` 명령 치환으로 프롬프트를 인자에 주입
- 프롬프트가 셸 인자 길이 제한(~20K자)을 초과할 경우 프롬프트를 요약하여 전달
- 타임아웃: 180초
- **모델명 확인**: 응답 하단의 `Breakdown by AI model:` 줄에서 모델명 추출 (예: `gpt-5.3-codex`)
- **응답 파싱**: 출력 하단의 통계 블록(`Total usage est:` ~ 끝)을 제거하고 본문만 추출

#### Claude
- Claude는 현재 대화의 주체이므로, 동일한 질문에 대해 자체적으로 답변을 생성
- 외부 호출 불필요
- **모델명**: 시스템이 제공하는 현재 모델명 사용 (예: `claude-opus-4-6`)

**Gemini, Codex, Copilot은 병렬로 동시 호출한다** (세 개의 Bash 호출을 한 메시지에서 실행).

### STEP 5: 응답 종합

Claude가 4개 응답을 분석하여 종합 답변 작성:

1. **사용 모델 리포트**: 각 AI가 사용한 모델명을 표 형태로 먼저 표시
   ```
   | AI | Model |
   |---|---|
   | Gemini | gemini-3-flash-preview |
   | Codex | gpt-5.4 |
   | Copilot | gpt-5.3-codex |
   | Claude | claude-opus-4-6 |
   ```
2. **합의점**: AI들이 공통으로 동의하는 내용
3. **차이점**: 의견이 갈리는 부분과 각 AI의 입장
4. **종합 결론**: Claude의 판단을 포함한 최종 답변

출력 형식은 자유롭게, 질문 성격에 맞춰 자연스럽게 답변.
단, AI의 의견이 크게 다른 부분은 반드시 명시.

### STEP 6: 히스토리 업데이트

1. 현재 Q&A를 히스토리 파일에 추가:
   - 사용자 질문
   - 각 AI 응답의 핵심 요약 (원문이 아닌 요약)
   - 종합 결론 요약
2. 갱신된 히스토리 파일 저장

---

## 오류 처리

### CLI 호출 실패 시

- **타임아웃(180초)**: 해당 AI를 "응답 없음"으로 표시, 나머지로 종합
- **빈 응답 / 에러**: 해당 AI를 "오류"로 표시, 나머지로 종합
- **2개 이상 실패**: 응답 가능한 AI의 답변만 제공 + 실패 사실 알림
- **전부 실패**: Claude 단독 답변 + 외부 CLI 상태 점검 권고

### Rate Limit

- Gemini/Codex/Copilot에서 rate limit 에러 발생 시, 해당 AI 건너뛰고 나머지로 진행
- 재시도하지 않음 (사용자 대기 시간 최소화)

---

## 세션 관리 명령

사용자가 다음 키워드를 질문에 포함하면 특수 동작:

- **"세션 리셋"** 또는 **"새 대화"**: `active_session.md` 삭제 후 새 세션 시작
- **"세션 보기"**: 현재 히스토리 요약 출력
