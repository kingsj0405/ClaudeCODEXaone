# ClaudeCODEXaone (클코덱사원)

Claude Code에서 K-EXAONE 2.5에 질문하고, 같은 설계안을 Codex와 K-EXAONE이 어떻게 평가하는지 비교할 수 있습니다. 영어 초안을 한국어 보고서로 정리하는 스킬도 제공합니다.

| 하고 싶은 작업 | Claude Code에서 입력할 예시 | 필요한 플러그인 |
| --- | --- | --- |
| 한국어 표현을 검토하고 싶을 때 | `/k-exaone 결제 전에도 주문을 취소할 수 있는데, 버튼 이름으로 ‘환불 요청’이 적절할까?` | `exaone-api` |
| 여러 모델의 의견을 비교하고 싶을 때 | `/council 주문 취소와 환불을 별도 상태로 관리해야 할까?` | `workflow`와 참여 모델별 플러그인 |
| 영어 초안을 한국어 보고서로 바꾸고 싶을 때 | 이 영어 회의록을 한국어 보고서로 정리해 줘. | `workflow` |

`/council`을 실행하면 기본적으로 Codex와 K-EXAONE이 각자 답변하고 Claude가 두 의견을 종합합니다. Codex를 설치하지 않았다면 [참여 모델을 직접 지정](#참여-모델-선택)할 수 있습니다.

[설치](#설치) · [사용법](#사용법) · [문제 해결](#문제-해결) · [English summary](#english-summary)

## 설치

### 플러그인 설치

터미널에서 Claude Code에 마켓플레이스를 등록하고 필요한 플러그인을 설치하세요. 한국어 보고서만 작성한다면 아래 명령 중 첫 번째와 세 번째만 실행하면 됩니다. API 키를 발급받을 필요도 없습니다.

```bash
claude plugin marketplace add https://github.com/kingsj0405/ClaudeCODEXaone.git
claude plugin install exaone-api
claude plugin install workflow
```

> 이전 버전(`0.2.x`)의 `exaone-friendli` 플러그인을 사용 중이라면 아래 명령으로 교체하세요:
> `claude plugin uninstall exaone-friendli && claude plugin install exaone-api`

`claude plugin` 명령을 사용할 수 없다면 [수동 설치 방법](#수동-설치)을 참고하세요.

### K-EXAONE 연결

`/k-exaone`과 `/council`은 [opencode](https://opencode.ai) CLI를 통해 LG AI Research의 EXAONE API Platform에 요청을 보냅니다. 먼저 터미널에서 opencode를 설치하세요.

```bash
npm install -g opencode-ai
```

[EXAONE API Platform](https://docs.exaone.ai)에 로그인해 API 키를 발급받으세요. `~/.zshrc` 등 셸 설정 파일에 아래 줄을 추가하고 따옴표 안의 내용을 발급받은 키로 바꾸세요.

```bash
export EXAONE_API_KEY="발급받은 API 키"
```

다음으로 opencode의 전역 설정 파일인 `~/.config/opencode/opencode.json`에 모델을 등록하세요. 프로젝트에만 `opencode.jsonc`를 추가하면 플러그인이 모델을 찾지 못할 수 있습니다.

- **처음 설정한다면** 아래 JSON을 전역 설정 파일에 저장하세요. [설정 예시 파일](./opencode.json.template)에는 기본 모델과 도구별 실행 권한도 포함되어 있습니다.
- **기존 설정이 있다면** `provider` 안에 아래의 `exaone` 항목만 추가하세요. opencode가 환경 변수에서 키를 읽으므로 설정 파일에는 `{env:EXAONE_API_KEY}`를 그대로 두세요.

```json
{
  "provider": {
    "exaone": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "EXAONE API Platform",
      "options": {
        "baseURL": "https://api.exaone.ai/v1",
        "apiKey": "{env:EXAONE_API_KEY}"
      },
      "models": {
        "k-exaone_v2.5": {
          "name": "K-EXAONE 2.5",
          "tool_call": true,
          "reasoning": true,
          "options": {
            "reasoning_effort": "medium"
          },
          "limit": {
            "context": 524288,
            "output": 32768
          }
        }
      }
    }
  }
}
```

새 터미널에서 Claude Code를 다시 시작한 뒤 아래 명령을 입력하세요. K-EXAONE이 응답하면 연결이 완료된 것입니다.

```text
/k-exaone 자기소개를 두 문장으로 해 줘.
```

> [!NOTE]
> `v0.3.0`부터 플러그인 이름이 `exaone-api`로 변경되었습니다. 구 버전(`exaone-friendli`)과 이전 provider 설정이 남아 있다면 정리한 뒤 위 절차에 따라 `exaone` provider를 등록하세요.

### Codex 연결 (선택)

`/council`에 Codex를 참여시키려면 OpenAI의 [Codex 플러그인](https://github.com/openai/codex-plugin-cc)을 별도로 설치하고 [Codex CLI](https://github.com/openai/codex)에 로그인하세요.

```bash
claude plugin marketplace add openai/codex-plugin-cc
claude plugin install codex
```

`/council`은 이 플러그인이 제공하는 `codex:codex-rescue` 서브에이전트를 호출합니다. 플러그인이 없거나 로그인하지 않았다면 Claude가 한 번 안내한 뒤 나머지 모델로 진행합니다.

### 수동 설치

아래 스크립트는 에이전트, 명령어, 스크립트, 스킬을 `~/.claude/` 아래에 복사합니다. K-EXAONE을 사용하려면 [연결 설정](#k-exaone-연결)도 마쳐야 합니다.

```bash
git clone https://github.com/kingsj0405/ClaudeCODEXaone.git
cd ClaudeCODEXaone
bash install.sh
```

## 사용법

### K-EXAONE에 질문하기

한국어 용어를 선택하거나 설계 문서에서 놓친 예외를 찾을 때 `/k-exaone`으로 의견을 구할 수 있습니다. 파일을 함께 보내려면 `--file` 뒤에 경로를 지정하세요.

```text
/k-exaone 결제 전 주문과 결제 후 주문에 모두 쓸 수 있는 취소 버튼 문구를 제안해 줘.
/k-exaone --file docs/design.md 이 설계에서 주문 취소가 실패할 수 있는 상황을 찾아 줘.
```

Claude는 K-EXAONE의 답변을 그대로 전달합니다. 호출에 실패하면 Claude가 대신 답변하지 않고 오류 메시지를 표시합니다.

### 여러 모델의 의견 비교하기

`/council`을 실행하면 참여 모델들이 서로의 답변을 보지 않고 동시에 같은 주제를 검토합니다. Claude는 의견이 일치하는 부분과 엇갈리는 부분을 정리하고, 지금 반영할 제안과 추가 검토가 필요한 항목을 구분합니다.

| 목적 | 명령어 예시 |
| --- | --- |
| 대안 탐색 (기본 모드인 `discuss`) | `/council 이 캐시를 어떤 기준으로 분할하면 좋을까?` |
| 초안의 문제점과 수정안 검토 | `/council --mode critique docs/design/draft.md` |
| 구현 계획의 실현 가능성, 필요 자원, 위험 요소와 누락 사항 검토 | `/council --mode plan --rounds 2 docs/plans/migration.md` |

`critique`와 `plan` 모드에서는 검토할 파일의 경로가 필요합니다. 기본적으로 한 라운드가 끝나면 Claude가 계속할지 묻습니다. 이때 검토 방향을 바꾸거나 종료할 수 있습니다. 라운드 수는 `--rounds`로 지정하고, 중간 확인을 생략하려면 `--no-stop`을 추가하세요.

#### 참여 모델 선택

`--roster` 뒤에 참여할 모델을 쉼표로 구분해 지정하세요. 예를 들어 Codex 없이 K-EXAONE과 별도의 Claude에게 의견을 구하려면 다음과 같이 입력합니다.

```text
/council --roster kexaone,claude-self 주문 취소와 환불을 별도 상태로 관리해야 할까?
```

| 이름 | 역할 | 필요한 설정 |
| --- | --- | --- |
| `codex` | 논리와 기술적 정확성을 검토합니다. | [Codex 연결](#codex-연결-선택) |
| `kexaone` | 한국어 표현과 국내 실무 맥락을 검토합니다. | [K-EXAONE 연결](#k-exaone-연결) |
| `claude-self` | 현재 대화 내용을 모르는 Claude가 문서에서 생략한 전제를 찾습니다. | 추가 설정이 필요 없습니다. |

`claude-self`는 진행자와 같은 Claude 모델을 사용합니다. 따라서 이 항목만 선택하면 같은 모델이 새 대화에서 검토한 의견을 받게 됩니다.

#### 검토 이어가기

Claude는 `output/council-{YYMMDD-HHMM}-{slug}/`에 라운드별 답변과 종합 의견을 `round-N.md`로 저장합니다. 검토를 마치면 같은 폴더에 `final.md`를 작성합니다. 다음 대화에는 이 파일만 첨부하면 됩니다.

검토 도중에 `/clear`를 실행했다면 `/council`만 입력하세요. Claude가 `.claude/council-state.json`에서 진행 중인 검토를 찾아 이어갈지 묻습니다.

### 영어 초안을 한국어 보고서로 정리하기

영어 초안을 첨부하고 “이 영어 회의록을 한국어 보고서로 정리해 줘”라고 요청하면 Claude가 `korean-report` 스킬을 사용합니다.

이 스킬은 원문에서 주장과 근거, 한계, 아직 확인하지 못한 사항을 구분한 뒤 결론을 먼저 제시합니다. 수치에는 측정 조건을 명시하고, 약어는 처음 나올 때 풀어 씁니다. 분야에서 통용되는 영어 용어는 유지하고 인용문에는 한국어 번역을 덧붙입니다.

[영어 초안과 한국어 보고서 비교](./plugins/workflow/skills/korean-report/references/example-before-after.md)에서 문단 순서와 표현이 어떻게 달라지는지 확인할 수 있습니다.

#### HTML 보고서 공유하기

“HTML 파일로 만들어 줘”라고 덧붙이면 Claude가 [템플릿](./plugins/workflow/skills/korean-report/assets/report-template.html)에 본문을 채웁니다. 완성된 보고서는 외부 리소스를 불러오지 않으므로 HTML 파일 하나만 공유하면 됩니다. 밝은 모드와 어두운 모드를 모두 지원합니다.

[예시 보고서](./plugins/workflow/skills/korean-report/examples/example-report.html)를 브라우저에서 바로 보려면 [raw.githack.com](https://raw.githack.com/kingsj0405/ClaudeCODEXaone/main/plugins/workflow/skills/korean-report/examples/example-report.html)이나 [htmlpreview.github.io](https://htmlpreview.github.io/?https://github.com/kingsj0405/ClaudeCODEXaone/blob/main/plugins/workflow/skills/korean-report/examples/example-report.html)를 이용하세요. 두 서비스 모두 공개 저장소에서 파일을 가져옵니다. 서비스에 접속할 수 없거나 비공개 저장소를 사용한다면 파일을 내려받아 브라우저에서 여세요. macOS에서는 다음 명령으로 예시를 열 수 있습니다.

```bash
git clone https://github.com/kingsj0405/ClaudeCODEXaone.git
open ClaudeCODEXaone/plugins/workflow/skills/korean-report/examples/example-report.html
```

## K-EXAONE API 설정과 호출 한도

이 플러그인은 LG AI Research의 [K-EXAONE](https://github.com/LG-AI-EXAONE/K-EXAONE) 2.5를 OpenAI 호환 API로 호출합니다.

| 항목 | 값 |
| --- | --- |
| 모델 ID | `k-exaone_v2.5` |
| 요청 주소 | `https://api.exaone.ai/v1/chat/completions` |
| 컨텍스트 길이 | 524,288토큰 |
| 출력 한도 | 설정 예시에서는 32,768토큰입니다. `max_tokens`에는 추론 토큰도 포함됩니다. |
| 추론 강도 | `reasoning_effort`에 `low`, `medium`, `high`, `max` 중 하나를 지정합니다. 설정 예시에서는 `medium`을 사용합니다. |

기본적으로 모델은 추론 과정을 `reasoning_content`에, 답변을 `content`에 구분해 반환합니다. 2026년 11월 테스트에서는 `chat_template_kwargs.enable_thinking`을 `false`로 설정했을 때 영어 추론 과정이 답변에 섞여 나왔습니다. 추론을 줄이려면 `reasoning_effort`를 `low`로 설정하세요.

API 키를 설정한 뒤 아래 명령을 실행하면 플러그인을 설치하기 전에도 API 응답을 확인할 수 있습니다.

```bash
curl https://api.exaone.ai/v1/chat/completions \
  -H "Authorization: Bearer $EXAONE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "k-exaone_v2.5",
    "reasoning_effort": "low",
    "messages": [{"role": "user", "content": "자기소개를 두 문장으로 해줘."}]
  }'
```

### 일일 호출 한도 늘리기

EXAONE API Platform에서 **마이 프로필 > 동의 및 알림 관리**로 이동한 뒤 ‘(선택) 동의: AI 모델 학습 및 서비스 개선을 위한 이용 기록 분석’에 동의하면 일일 호출 한도가 늘어납니다. 동의하면 LG AI Research가 호출 기록을 모델 학습과 서비스 개선에 사용할 수 있습니다.

**동의하지 않아도 API를 사용할 수 있습니다.** 2026년 11월 기준으로 초당 1회, 분당 60회 한도는 동의 여부와 관계없이 동일합니다. 최신 한도는 [공식 문서](https://docs.exaone.ai/ko/docs/rate-limits)에서 확인하세요.

## 문제 해결

| 증상 | 확인할 사항 |
| --- | --- |
| `Unknown command` | `/k-exaone`에는 `exaone-api`가, `/council`에는 `workflow`가 필요합니다. [설치 명령](#플러그인-설치)을 확인하세요. |
| `opencode CLI not found` | 터미널에서 `npm install -g opencode-ai`를 실행하세요. |
| `Model not found` | 전역 설정 파일에 [모델을 등록](#k-exaone-연결)했는지 확인하세요. |
| `401 Unauthorized` | Claude Code를 시작한 셸에서 `test -n "$EXAONE_API_KEY" && echo OK`를 실행하세요. 아무것도 출력되지 않으면 키를 설정하고 Claude Code를 다시 시작하세요. 키가 만료됐다면 새로 발급받으세요. |
| `429`와 `x-second-rate-limit-remaining: 0` | 초당 호출 한도를 소진했습니다. 분당 한도도 확인한 뒤 잠시 기다렸다가 다시 시도하세요. |
| `429`와 `x-day-rate-limit-remaining: 0` | 일일 한도를 소진했습니다. 한도가 초기화될 때까지 기다리거나 [이용 기록 분석 동의 조건](#일일-호출-한도-늘리기)을 확인하세요. |
| `ProviderModelNotFoundError` | Claude Code의 환경 변수가 모델 설정을 덮어쓸 수 있습니다. 모델을 `--model`로 지정하는 플러그인 스크립트를 통해 다시 실행하세요. |
| 사내 프록시에서 TLS 오류 발생 | `NODE_EXTRA_CA_CERTS`에 사내 프록시의 루트 인증서 파일 경로를 지정하세요. `OPENCODE_INSECURE_TLS=1`은 인증서 검증을 해제하므로 권장하지 않습니다. |
| `/council`에서 Codex가 빠짐 | [Codex 플러그인 설치와 CLI 로그인](#codex-연결-선택)을 확인하거나 나머지 모델로 진행하세요. |

## 저장소 구조

```
ClaudeCODEXaone/
├── .claude-plugin/marketplace.json
├── opencode.json.template          # EXAONE API 설정 예시
├── install.sh                      # 수동 설치 스크립트
└── plugins/
    ├── exaone-api/                 # /k-exaone (EXAONE API Platform)
    │   ├── agents/k-exaone.md
    │   ├── commands/k-exaone.md
    │   └── scripts/opencode_run.sh
    └── workflow/
        ├── commands/council.md     # /council
        └── skills/korean-report/   # 스킬 지침, 예시, HTML 템플릿
```

## 라이선스

ClaudeCODEXaone은 [Apache License 2.0](./LICENSE)으로 배포하는 개인 프로젝트입니다. Anthropic, OpenAI, LG AI Research와 제휴 관계가 없으며 각 상표의 권리는 해당 소유자에게 있습니다.

[K-EXAONE](https://github.com/LG-AI-EXAONE/K-EXAONE), [EXAONE API Platform](https://docs.exaone.ai), [opencode](https://opencode.ai), [Codex 플러그인](https://github.com/openai/codex-plugin-cc)에는 각각 해당 라이선스와 이용 약관이 적용됩니다.

## English summary

ClaudeCODEXaone adds two plugins to Claude Code.

- **`exaone-api`** provides `/k-exaone`. It sends a prompt and an optional file to LG AI Research’s K-EXAONE 2.5 through the opencode CLI and returns the response or error unchanged.
- **`workflow`** provides `/council` and `korean-report`. By default, Codex and K-EXAONE review the same question independently. Claude summarizes their recommendations and disagreements, asks how to proceed, and saves the final synthesis in `final.md`. The report skill turns English drafts into Korean reports with the conclusion first and can produce a self-contained HTML file.

Follow the [installation instructions](#설치). For reports alone, install only `workflow`. To use K-EXAONE, install opencode, set `EXAONE_API_KEY` from the [EXAONE API Platform](https://docs.exaone.ai), and add the [provider configuration](#k-exaone-연결) to `~/.config/opencode/opencode.json`. Opting in to usage-log analysis for model training and service improvement raises only the daily request limit.

To include Codex, install [OpenAI’s plugin](https://github.com/openai/codex-plugin-cc) separately and sign in to the Codex CLI. If Codex is unavailable, `/council` continues with the remaining participants.

This is an unofficial project with no affiliation with Anthropic, OpenAI, or LG AI Research.
