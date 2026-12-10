# AI 기반 Git 커밋 메시지 / PR 초안 자동 생성기 (`Codyssey_B3-2`)

로컬 Git 저장소의 변경 사항(`git status`, `git diff`)을 수집하여 AI API와 연동하고, 변경 내용에 맞는 **커밋 메시지**와 **Pull Request(PR) 제목·본문의 검토용 초안**을 터미널에 출력하는 Python CLI 도구입니다.

코디세이 B3-2 미션 — 내가 고친 코드 설명을 AI가 대신 써주는 도우미 만들기. Git–Python–REST API 연동, 생성 파라미터와 프롬프트 설계, 출력 검증 및 민감정보 보호를 실습합니다. 실제 커밋, push, PR 등록은 사용자가 검토한 후 직접 수행합니다.

---

## 주요 기능

- **Git 변경 사항 자동 수집** ([`ai_gitgen/git_collector.py`](ai_gitgen/git_collector.py))
  - 현재 브랜치, 변경 파일 목록, 미추적 파일 이름, 스테이징 전·후 diff를 수집합니다.
  - Python의 `subprocess.run()`에 Git 명령을 인수 목록으로 전달하고(셸 미사용), 종료 코드와 표준 출력·오류를 확인합니다. 변경이 없으면 API를 호출하지 않고 종료합니다.
- **Safe Mode 기본 활성화 (보안 및 전송량 제한)** ([`ai_gitgen/security.py`](ai_gitgen/security.py))
  - 위험한 파일 경로는 요청을 중단하고 이메일, 인증 토큰, 자격증명 할당값, 개인키 등 알려진 민감정보를 가립니다.
  - 전송할 Git 문맥은 최대 16,000자로 제한합니다. 한도 초과 시 잘라 보내지 않고 변경을 나누도록 안내합니다.
- **OpenAI 호환 REST API 직접 연동 (Python 표준 라이브러리 `urllib`)** ([`ai_gitgen/ai_client.py`](ai_gitgen/ai_client.py))
  - HTTPS POST, Bearer 인증, JSON 요청·응답을 사용합니다. 환경변수로 키를 관리하고 모델, temperature, max_tokens를 설정할 수 있습니다. 요청의 본문은 `model`과 `messages`(system: 작성 규칙, user: Git 문맥)로 구성하며, 응답 JSON의 `choices[0].message.content`에서 글을 추출합니다.
  - 인증, HTTP, 네트워크, 잘못된 응답을 구분해 오류 메시지를 출력합니다. 자동 재시도는 하지 않습니다.
- **프롬프트 설계 및 출력 형식 검증·후처리** ([`ai_gitgen/prompts.py`](ai_gitgen/prompts.py), [`ai_gitgen/validators.py`](ai_gitgen/validators.py))
  - Git 변경 문맥을 바탕으로 한국어 커밋 또는 PR 초안을 생성하도록 요청합니다.
  - 커밋 제목은 8~72자, PR 제목은 8~80자로 검증하며 PR의 Why / What / How to Test 섹션과 불릿을 검사합니다.
  - PR의 How to Test는 검증 후 실행 권장 명령으로 교체합니다. AI 응답이 형식에 맞지 않으면 오류를 알리고 종료합니다.

---

## 프로젝트 구조

```text
Codyssey_B3-2/
├── main.py                    # CLI 진입점, 옵션 파싱 및 전체 처리 흐름
├── ai_gitgen/
│   ├── __init__.py
│   ├── git_collector.py      # Git 명령 실행 및 변경 정보 수집
│   ├── security.py           # Git 문맥 구성, 마스킹·위험 경로·길이 검사
│   ├── ai_client.py          # HTTPS POST 및 JSON 요청·응답, 오류 처리
│   ├── prompts.py            # commit / pr 시스템 프롬프트
│   └── validators.py         # 생성 결과 검증 및 PR 후처리
├── tests/
│   ├── test_git_collector.py # Git 상태 및 스테이징 검증
│   ├── test_ai_client.py     # 모의 API 요청·응답 및 오류 검증
│   ├── test_drafts.py        # 형식 검사 및 안전 모드 검증
│   └── test_cli.py           # CLI 전체 흐름 통합 테스트
├── docs/
│   ├── peer-review.md        # 동료평가 안내서
│   └── learning/             # 단계별 학습자료
├── reports/                  # 요구사항 대조, QA, 개발 단계 기록
├── .gitignore                # 비밀 파일, 캐시 등 Git 추적 제외
└── README.md
```

### 프로그램 처리 흐름

```mermaid
flowchart TD
    A["사용자: main.py commit / pr"] --> B["Git 변경 정보 수집"]
    B --> C{"변경 사항 있음?"}
    C -- 아니오 --> D["안내 후 종료 · API 0회"]
    C -- 예 --> E["Git 문맥 구성 및 안전 검사"]
    E --> F["프롬프트 및 요청 JSON 구성"]
    F --> G["외부 AI API · HTTPS POST"]
    G --> H["응답 텍스트 추출"]
    H --> I["형식 검사 및 후처리"]
    I --> J["터미널 초안 출력 · 사람 검토"]
    E -- 차단 --> K["오류 안내 · 종료"]
    G -- 실패 --> K
    I -- 부적합 --> K
```

Git 명령은 Python이 내부에서 실행합니다. `python main.py commit`은 실제 `git commit` 명령과 다릅니다.

---

## 주요 설계 선택과 이유

아래 설명의 근거는 두 가지로 나눴습니다. 코드의 주석이나 독스트링에 의도가 적혀 있으면 **기록된 의도**라고 표시했습니다. 개발 당시 의도가 기록되지 않은 항목은 지금 구조에서 확인되는 **구조상 장점**으로만 설명하고, 당시에 그런 의도가 있었다고 단정하지 않습니다.

### 1. 관심사의 분리(Separation of Concerns): 파일마다 한 가지 일

| 파일 | 맡은 일 | 다루지 않는 것 | 검증하는 테스트 |
| --- | --- | --- | --- |
| `git_collector.py` | Git 명령을 실행하고 결과를 `GitChanges`(읽기 전용 데이터 묶음)로 반환 | AI, 프롬프트, 마스킹 | `test_git_collector` (실제 임시 저장소) |
| `security.py` | `GitChanges`를 문자열 문맥으로 만들고 위험 경로 차단, 마스킹, 길이 제한 적용 | Git 실행, 네트워크 | `test_drafts`의 안전 모드 테스트 |
| `prompts.py` | commit·pr용 작성 규칙(시스템 프롬프트) 정의 | 실행 로직 전체 | (상수만 정의) |
| `ai_client.py` | 문자열 두 개(system, user)를 HTTPS POST로 보내고 응답 텍스트 추출 | Git, 출력 형식 | `test_ai_client` (모의 `urlopen`) |
| `validators.py` | 받은 글의 길이·구조 검사, PR How to Test 교체 | 네트워크, Git | `test_drafts` |
| `main.py` | 옵션을 해석하고 위 단계를 순서대로 연결하며 출력과 종료 코드 결정 | 각 단계의 세부 규칙 | `test_cli` (모의 API 통합) |

### 2. Git 변경 수집과 AI API 통신의 분리

- **구조 (소스):** `collect_changes()`는 Git 결과를 `GitChanges`로 돌려줄 뿐 AI를 알지 못합니다. `AIClient.generate(system, user)`는 문자열만 받으므로 Git을 알지 못합니다. 둘 사이에는 `security.prepare_context()`가 있습니다.
- **구조상 장점:**
  - 변경 사항이 없으면 `AIClient`를 만들기도 전에 종료합니다(`main.py`). 그래서 요청 횟수가 0입니다.
  - 전송 전 검사를 둘 자리가 수집과 통신 사이 한 곳으로 정해집니다.
  - Git 수집은 실제 임시 저장소로, API 통신은 가짜 응답으로 따로 테스트합니다. 실제 키나 네트워크 없이도 14개 테스트를 실행할 수 있는 이유입니다.
  - AI 공급자의 요청 형식이 바뀌어도 `ai_client.py`만 고치면 됩니다.
- **기록된 의도:** `security.py`의 독스트링에 "외부 API로 보내기 전에 Git 문맥을 줄이고 검사한다(Minimize and screen Git context before sending it to an external API)"라고 적혀 있습니다.

### 3. 프롬프트 설계와 출력 검증의 분리

- **구조 (소스):** `prompts.py`는 AI에게 무엇을 요청할지를 담고, `validators.py`는 받은 결과가 규칙을 지켰는지 따로 검사합니다. 같은 규칙(커밋 제목 72자, PR 제목 80자, Why/What/How to Test 섹션과 불릿)이 양쪽에 있습니다.
- **구조상 장점:**
  - 프롬프트의 규칙은 AI에게 보내는 요청일 뿐 지켜진다는 보장이 없습니다. 그래서 Python 코드가 결과를 독립적으로 다시 검사합니다.
  - 프롬프트 문구를 다듬어도 검사 기준은 그대로 유지됩니다.
  - 검사 코드는 네트워크 없이 단위 테스트할 수 있습니다.
- **기록된 의도:** `validators.py`의 독스트링에 "형식이 잘못된 초안은 거부하고 테스트 안내를 정규화한다(Reject malformed drafts and normalize test instructions)"라고 적혀 있습니다.

### 4. API 파라미터를 CLI 옵션으로 제공하는 이유

- **구조 (소스):** `--model`과 `--api-url`은 환경변수 `CODYSSEY_MODEL`·`CODYSSEY_API_URL`을 기본값으로 씁니다. `--temperature`·`--max-tokens`는 지정하지 않으면 요청 JSON에서 아예 빠집니다(모의 `test_no_optional_parameters_by_default`). 허용 범위(0~2, 1~8192)는 요청을 보내기 전에 검사합니다. temperature 범위 거부는 재현 · 2026-12-03 D4(요청 0회)로 확인했고, max_tokens 범위 거부는 소스로 확인했습니다. API 키는 CLI 옵션으로 받지 않고 환경변수 `CODYSSEY_API_KEY`에서만 읽습니다.
- **기록된 의도:** 두 선택 옵션의 도움말에 "공급자와 모델이 지원할 때만 사용"이라고 적혀 있습니다(`main.py`).
- **구조상 장점:**
  - 코드를 고치지 않고 실행할 때마다 값을 바꿔 결과를 비교할 수 있습니다.
  - 공급자의 지원 여부를 확인하지 않은 값은 기본적으로 보내지 않습니다. 그래서 지원하지 않는 파라미터 때문에 요청이 실패할 위험이 줄어듭니다.
  - 키를 실행 명령의 인수로 넘기지 않으므로 `python3 main.py …` 명령 자체에는 키가 남지 않습니다. 다만 `export` 명령에 키를 직접 입력하면 셸 이력에 남을 수 있으므로 [환경변수 설정](#환경변수api-key-설정-방법)의 안내를 따르세요.

### 5. 단계별 예외 처리와 종료 코드의 활용

| 단계 | 예외 클래스 | 예외 메시지 예 (stderr에는 앞에 `오류: `가 붙음) | 요청 횟수 |
| --- | --- | --- | --- |
| Git 수집 | `GitError` | 저장소가 아닌 폴더에서 실행 시 Git의 오류 문구 | 0 |
| 전송 전 검사 | `SecurityError` | `비밀 파일로 보이는 경로가 변경 목록에 있어 전송을 중단했습니다.` | 0 |
| 설정·요청·응답 | `APIError` | `모델과 CODYSSEY_API_KEY가 필요합니다.`, `인증 또는 권한 오류 (HTTP 401).`, `AI API 네트워크 연결에 실패했습니다.` | 설정 오류는 0, 전송을 시도한 뒤의 오류는 1 |
| 결과 검사 | `DraftError` | `각 PR 섹션에는 불릿이 필요합니다.` | 1 |

- **구조 (소스):** 네 예외는 `main.py`의 한 곳에서 처리합니다. 오류는 stderr에 `오류: …`로 출력하고 종료 코드 1을 반환합니다. 성공했거나 변경이 없으면 0입니다. 인수 해석이 끝난 뒤에는 `finally` 블록이 성공, 변경 없음, 오류에 관계없이 `AI API 요청 횟수: N`을 stderr에 출력합니다. `--help`와 인수 형식 오류(예: 지원하지 않는 명령)는 그 전에 `argparse`가 처리하므로 요청 횟수 줄이 없습니다. 인수 형식 오류의 종료 코드는 2입니다(재현 · 2026-12-10).
- **구조상 장점:**
  - 오류 메시지가 실패한 단계를 알려 주므로 사용자가 고칠 곳(키, 네트워크, 변경 파일)을 바로 알 수 있습니다.
  - 오류 메시지와 요청 횟수는 stderr로 나오므로, 초안을 만든 경우 `> ../draft.txt`처럼 저장소 밖 경로로 stdout의 초안 구획만 저장할 수 있습니다. 변경 없음 안내도 stdout으로 나옵니다. 저장소 안으로 저장하면 셸이 프로그램 실행 전에 파일을 만들므로, 그 이름이 이번 실행의 Git 문맥에 미추적 파일로 들어갑니다.
  - 종료 코드만 보고도 스크립트가 성공 여부를 판단할 수 있습니다.
  - 요청 횟수가 출력되므로 외부 API로 전송을 시도했는지 알 수 있습니다. 이 수는 전송 시도 횟수이며 과금 기록이 아닙니다.

### 6. 자동 재생성 대신 형식 검증과 PR How to Test 후처리를 택한 이유

- **기록된 의도:**
  - `ai_client.py` 독스트링: "초안당 요청 1회(one request per draft)".
  - `validators.py` 주석: "테스트 수행 주장은 diff만으로 확인할 수 없으므로, AI가 쓴 테스트 문장을 모두 재현 가능한 행동 지시로 바꾸고 통과했다고 주장하지 않는다."
- **구조상 장점:**
  - 명령 1회에 요청이 최대 1회이므로 요청 수의 상한을 미리 알 수 있습니다. 실제 비용은 공급자 정책에 따릅니다.
  - 같은 프롬프트로 다시 요청해도 형식이 맞는다는 보장이 없습니다. 검증에 실패하면 실패를 숨기지 않고 알린 뒤 종료합니다.
  - Git 문맥만으로는 테스트를 실제로 실행했는지 알 수 없습니다. 그래서 How to Test는 AI 문장을 버리고 `실행 권장: python -m unittest discover -s tests`로 바꿉니다.
- **감수한 점:**
  - 검증에 실패하면 사용자가 직접 다시 실행해야 하며, 그만큼 요청이 추가됩니다.
  - How to Test는 변경 내용과 관계없이 같은 문장이 됩니다.
  - Why·What의 의미가 정확한지는 검사하지 않습니다.

### 7. 사람이 최종 결과를 검토하는 설계

- **구조 (소스):** 프로그램은 초안을 출력할 뿐 `git commit`, `git push`, PR 등록을 실행하지 않습니다. 출력의 끝에는 `=== 끝: 내용을 확인한 뒤 사용하세요 ===`가 표시됩니다.
- **이유:** 자동 검증은 길이와 구조만 확인합니다. AI에 보내는 Git 문맥 여섯 항목에는 변경 목적을 적는 칸이 없으므로, PR의 Why는 AI가 그 문맥에서 추론한 문장입니다. 2026-11-25 PR 초안의 Why([실행 예시](#2-pr-제목본문-생성-python3-mainpy-pr))도 실제 목적과 맞는지 작성자가 확인해야 합니다. 당시의 원본 요청은 기록되지 않았습니다. 의도가 맞는지, 테스트를 실제로 했는지, 민감정보가 남지 않았는지는 사람이 판단해야 합니다.

---

## 사전 요구사항 및 설치 방법

- **Python**: 3.10 이상 권장. 실제 실행 확인 환경은 Windows 3.14.6, 교육장 macOS 3.9.6입니다.
- **Git**: Git CLI 설치 및 Git 저장소 필요.
- **의존성**: Python 표준 라이브러리만 사용하므로 pip 또는 uv로 외부 패키지를 설치할 필요가 없습니다.

### 시작하기

```bash
git clone https://github.com/hyun02063185-AX-beginner/Codyssey_B3-2.git
cd Codyssey_B3-2
git --version
python3 --version
python3 main.py --help
```

Windows PowerShell에서는 `python3` 대신 `python`을 사용합니다.

---

## 환경변수(API Key) 설정 방법

API Key는 코드에 하드코딩하지 않고 환경변수로 관리합니다. 다음 URL 및 모델은 2026-10-20 Windows와 2026-11-25 Mac 실습에서 실제로 성공한 설정이며, 공급자의 현재 지원 여부는 이용 전에 확인하세요.

### 방법 1: macOS / Linux 터미널

```bash
export CODYSSEY_API_KEY='발급받은 키'
export CODYSSEY_API_URL='https://copa.codyssey.kr/v1/chat/completions'
export CODYSSEY_MODEL='gpt-5-mini'
```

### 방법 2: Windows PowerShell

```powershell
$env:CODYSSEY_API_KEY = "발급받은 키"
$env:CODYSSEY_API_URL = "https://copa.codyssey.kr/v1/chat/completions"
$env:CODYSSEY_MODEL = "gpt-5-mini"
```

키를 CLI 인수, 소스, 캡처 이미지, Git 커밋에 넣지 않습니다. 위의 키 문자열은 자리표시자입니다. 셸 명령 이력이 남는 환경에서는 승인된 비밀 입력 방법을 사용하세요. 본 프로그램은 `.env` 자동 로딩을 구현하지 않았으므로 환경변수에 직접 설정합니다.

---

## 사용 방법 및 CLI 옵션

Git 저장소 루트에서 실행하는 것을 권장합니다. 명령을 실행할 때 변경 사항이 있어야 실제 초안이 생성됩니다.

### 기본 명령어

```bash
# 변경 상태 확인
git status --short
git diff
git diff --cached

# 커밋 메시지 초안 생성
python3 main.py commit

# PR 제목 / 본문 초안 생성
python3 main.py pr

# 도움말
python3 main.py --help

# API 키 없이 실행할 수 있는 자동 테스트
python3 -m unittest discover -s tests -v
```

Windows에서는 `python3` 대신 `python`을 사용합니다. 처음 사용한다면 연습용 복제본에서 민감정보가 없는 파일 한 줄을 변경해 실행하세요. 이 프로그램은 현재 작업 트리의 staged/unstaged 변경을 함께 읽습니다.

### 전체 옵션 표

| 옵션 | 적용 명령 | 기본값 | 설명 |
| :--- | :---: | :---: | :--- |
| `--api-url` | 공통 | `CODYSSEY_API_URL` | Chat Completions 전체 HTTPS URL |
| `--model` | 공통 | `CODYSSEY_MODEL` | 공급자가 지원하는 모델 ID |
| `--temperature` | 공통 | 미지정(요청에서 생략) | 생성 후보 선택 경향 조절. 프로그램 허용 범위 0~2 |
| `--max-tokens` | 공통 | 미지정(요청에서 생략) | 최대 출력 토큰 수 관련 설정. 프로그램 허용 범위 1~8192 |
| `--unsafe` | 공통 | OFF (안전 모드 ON) | 민감정보 필터와 위험 경로 검사 해제. 16,000자 제한은 유지 |
| `-h`, `--help` | 공통 | — | 사용법과 옵션 표시 |

`commit` 또는 `pr`은 필수 위치 인수입니다. HTTP timeout은 코드에서 30초로 지정되어 있으며 CLI 변경 옵션은 없습니다. 모델·URL은 환경변수 또는 CLI 인수로 지정해야 합니다.

### 옵션 조합 예시

```bash
# 실제 실습에서 성공한 모델/URL을 직접 지정
python3 main.py commit --model gpt-5-mini --api-url https://copa.codyssey.kr/v1/chat/completions

# 모델이 두 선택 파라미터를 지원하는 것이 확인된 경우에만 실행
python3 main.py pr --temperature 0.2 --max-tokens 600
```

두 선택 파라미터의 요청 JSON 반영은 모의 테스트로 확인했습니다. 실제 코디세이 `gpt-5-mini`의 지원 여부는 미확인입니다. 실제 실습에서는 선택 파라미터를 생략했습니다.

---

## 실행 및 출력 예시

다음은 **실제 · 2026-11-25 교육장 Mac 실습** 결과입니다. 연습용 저장소의 `README.md` 끝에 빈 줄과 아래 한 문장을 추가한 상태에서 실행했습니다.

```diff
+실습 메모: AI가 작성한 초안은 사람이 검토한다.
```

### 1. 커밋 메시지 생성 (`python3 main.py commit`)

```text
$ python3 main.py commit
=== 검토용 초안: COMMIT ===
README에 실습 메모 문장 추가

README.md 마지막에 "실습 메모: AI가 작성한 초안은 사람이 검토한다." 문장을 새 줄로 추가함.
=== 끝: 내용을 확인한 뒤 사용하세요 ===
AI API 요청 횟수: 1
```

### 2. PR 제목/본문 생성 (`python3 main.py pr`)

```text
$ python3 main.py pr
=== 검토용 초안: PR ===
Title: README에 'AI 초안은 사람이 검토' 실습 메모 추가

## Why
- AI가 작성한 초안에 대해 사용자에게 명시적으로 사람이 검토한다는 점을 알리기 위해 변경했습니다.

## What
- README.md 파일 끝에 빈 줄 한 줄과 "실습 메모: AI가 작성한 초안은 사람이 검토한다." 문구를 추가했습니다.

## How to Test
- 실행 권장: python -m unittest discover -s tests
=== 끝: 내용을 확인한 뒤 사용하세요 ===
AI API 요청 횟수: 1
```

초안은 표준 출력(stdout), 요청 횟수와 오류는 표준 오류(stderr)로 출력됩니다. How to Test는 AI 응답을 프로그램에서 후처리한 결과이며 테스트 실행 완료를 의미하지 않습니다. [실제 실습 원문][ev1]과 [QA 보고서](reports/QA.md)를 참고하세요.

### 3. 예외 상황 출력 예시

```text
# 변경 없음 (실제 및 재현)
변경 사항이 없습니다.
AI API 요청 횟수: 0

# 변경이 있고 모델·URL은 설정했지만 키가 없는 경우 (재현)
오류: 모델과 CODYSSEY_API_KEY가 필요합니다.
AI API 요청 횟수: 0

# 위험 파일 경로 감지 (재현)
오류: 비밀 파일로 보이는 경로가 변경 목록에 있어 전송을 중단했습니다.
AI API 요청 횟수: 0

# HTTP 오류 (실제 · 2026-11-25)
오류: AI API 응답 오류 (HTTP 400).
AI API 요청 횟수: 1

# 인증 오류 (모의)
오류: 인증 또는 권한 오류 (HTTP 401).

# 네트워크 연결 실패 (모의)
오류: AI API 네트워크 연결에 실패했습니다.
```

정상 및 변경 없음은 종료 코드 0, 프로그램이 처리한 오류는 종료 코드 1입니다. HTTP 400은 실제로 관찰했지만 원인은 확정되지 않았습니다. 401 및 네트워크 실패는 모의 검증이며 실제 장애를 발생시키지 않았습니다. 자세한 결과는 [동료평가 안내서](docs/peer-review.md#6-오류-처리-및-보안-검증)에 있습니다.

---

## 보안 및 운영 주의사항

### 1. 민감정보 포함 가능성과 Safe Mode 대응

`git diff`에는 API 키나 토큰, 개인정보가 들어갈 수 있습니다. 기본 안전 모드는 다음 순서로 전송할 데이터를 검사합니다.

1. **위험 파일 경로 차단**: `.env`, `.env.*`, `id_rsa`, `id_ed25519`, `*.pem`, `*.key`, `*.p12`, `*.pfx` 등 위험 경로가 변경 목록에 있으면 전송 자체를 중단합니다.
2. **Git 문맥 구성**: Branch, Status, Changed files, Untracked files (names only), Staged diff, Unstaged diff의 여섯 항목을 문자열로 만듭니다. 미추적 파일은 이름만 수집합니다.
3. **민감정보 검사 및 마스킹**:
   - 완전한 개인키 블록 → `[REDACTED PRIVATE KEY]` (시작 표지가 있는데 완전한 블록이 하나도 없으면 전송 중단)
   - 이메일 주소 → `[REDACTED EMAIL]`
   - Bearer 토큰 → `Bearer [REDACTED]`
   - api_key, access_token, secret, password 등 일부 자격증명 할당값 → `[REDACTED]`
   - 알려진 토큰 형태(sk-, ghp_, github_pat_, AKIA 등) → `[REDACTED TOKEN]`
4. **전송량 제한**: 가림 이후의 Git 문맥이 16,000자를 넘으면 요청을 중단합니다. 이는 프로그램 자체의 문자 수 제한이며 공급자 토큰 한도와 다릅니다. 필터 해제 시에도 적용됩니다.

#### Python `re` 정규식으로 구현한 검사 (`security.py`)

경로 차단과 마스킹은 모두 Python 표준 라이브러리 `re`로 구현했습니다. 검사 순서는 다음과 같습니다.

1. 위험 경로를 `search()`로 찾으면 중단합니다.
2. 여섯 항목으로 문맥을 조립합니다.
3. 개인키 시작 표지가 있는데 완전한 블록이 하나도 없으면 중단합니다.
4. 다섯 가지 패턴을 `sub()`로 차례로 치환합니다.
5. 길이를 검사합니다.

| 정규식 상수 | 사용 방식 | 잡는 형태 | 정규식 구조상 놓치는 예 |
| --- | --- | --- | --- |
| `RISKY_PATH` | `search()` → 중단 | `.env`, `.env.*`, `id_rsa`·`id_ed25519`로 시작하는 이름, `*.pem`·`*.key`·`*.p12`·`*.pfx`. 대소문자 무시, Windows `\`는 `/`로 바꿔 검사 | `.envrc`, `secrets.json`, `credentials.json` |
| `PRIVATE_KEY_MARKER` / `PRIVATE_KEY` | 시작 표지를 `search()`로 찾고, 있으면 완전한 블록을 `search()`로 찾아 없으면 중단. 이어서 `PRIVATE_KEY`에 일치한 구간을 `sub()`로 가림 | `-----BEGIN … PRIVATE KEY-----`부터 `END` 표지까지(`re.S`로 줄바꿈 포함) | 표지가 없는 키 원문. 완전한 블록이 하나라도 있으면 중단 조건이 적용되지 않으며, 가림은 정규식에 일치한 구간에만 적용됨 |
| `EMAIL` | `sub()` → `[REDACTED EMAIL]` | 일반적인 이메일 주소 형식 | — |
| `BEARER` | `sub()` → `Bearer [REDACTED]` | `Bearer` 다음 공백 뒤의 값 | `Bearer` 없이 쓴 토큰 |
| `ASSIGNMENT` | `sub()`로 값만 `[REDACTED]` | `api_key`·`apikey`·`api-key`, `access_token`, `secret`, `password` 뒤 `=` 또는 `:`와 8자 이상의 값 | `client_secret=…`, `DB_PASSWORD=…`처럼 키 이름 앞에 다른 글자가 붙은 경우, `token=…`, 7자 이하의 값 |
| `KNOWN_TOKEN` | `sub()` → `[REDACTED TOKEN]` | `sk-`·`ghp_`·`github_pat_` 뒤 16자 이상, `AKIA` 뒤 대문자·숫자 16자 | 다른 서비스의 토큰 형식 |

"놓치는 예" 열은 자동 테스트 결과가 아닙니다. 대부분은 2026-12-10 문서 작성자가 위 정규식 상수만 Python에서 직접 실행해 가짜 값으로 확인한 결과이고(별도 로그 파일 없음, API 0회), 개인키 행은 소스를 읽어 판단했습니다. 이처럼 정규식은 알려진 형식만 잡으므로 사람의 diff 검토를 대신할 수 없습니다.

> 자동 마스킹은 모든 비밀의 탐지를 보장하지 않습니다. Git에 비밀 파일을 추적하지 말고, 전송 전에 staged/unstaged diff를 직접 검토하세요. `--unsafe`는 안전 필터를 해제하므로 실제 민감정보가 전혀 없다고 확인한 경우 외에는 사용하지 않습니다.

### 2. 비용·요청 횟수 제한 및 권장 사용법

- **실제 사용 모델**: `gpt-5-mini`로 Windows와 Mac에서 정상 생성 결과를 확인했습니다. 프로그램에 하드코딩된 기본 모델은 없습니다.
- **요청 횟수**: 명령 1회에 최대 1회 요청합니다. 변경 없음, 키 누락, 전송 전 안전 검사 실패 시에는 0회입니다. 응답 오류나 형식 검증 오류에도 재요청하지 않습니다.
- **비용**: 공급자 요금·크레딧 정책에 따라 실제 호출 비용이 발생할 수 있으며, 프로그램이 비용을 산출하지는 않습니다.
- **권장 사용법**: 변경 범위를 작게 유지하고 diff를 확인한 뒤 실행합니다. 생성된 초안은 내용과 테스트 사실을 사람이 검토하여 Git 작업에 반영합니다.

### 3. API 파라미터(`max_tokens`, `temperature`)의 출력 품질 영향 및 절단 주의

#### max_tokens와 temperature의 의미

| 파라미터 | 의미 | 설정 시 유의사항 |
| --- | --- | --- |
| `model` | 문장을 생성할 AI 모델 ID | 공급자와 모델의 지원 여부 확인 |
| `temperature` | 생성 후보의 선택 경향을 조절하는 설정 | 낮으면 상대적으로 일관된 결과를 기대할 수 있으나 사실·출력 형식을 보장하지 않음 |
| `max_tokens` | 모델이 출력에 사용할 수 있는 토큰 수의 상한 관련 설정 | 너무 작으면 응답이 잘리거나 필요한 PR 섹션이 부족할 수 있음. 토큰 수와 글자 수는 다름 |

#### 값 선택 기준 (권장 방향이며 실측 결과가 아님)

실제 API로 값을 바꿔 가며 출력을 비교한 적은 없습니다. 아래 기준은 커밋·PR 초안의 용도와 이 프로그램의 검증 방식에서 이끌어 낸 것입니다.

- **temperature**
  - 커밋·PR 초안에서는 다양한 표현보다 변경 사실과 형식을 지키는 것이 중요합니다. 지정한다면 낮은 값(예: 0~0.3)부터 시도하는 것을 권장합니다.
  - 프로그램이 허용하는 0~2는 입력 오류를 막기 위한 범위일 뿐 권장값이 아닙니다.
  - 일반적으로 값을 높이면 표현이 다양해지지만, 이 프로그램의 형식 검증에 실패할 가능성도 커질 수 있습니다. 이 프로그램에서 직접 측정한 결과는 아닙니다.
- **max_tokens**
  - PR은 제목과 세 섹션이 모두 있어야 하므로 커밋보다 넉넉하게 잡아야 합니다.
  - 값이 너무 작으면 응답이 잘립니다. 잘린 PR에 섹션이나 불릿이 빠지면 검증에서 거부되어 종료 코드 1로 끝납니다. 재생성하지 않으므로 요청 1회만 소비됩니다.
  - 교육용 [max_tokens 시뮬레이션 기록][mt]이 이 동작을 보여 줍니다. 이 기록은 모의 응답을 사용했고, 공백으로 나눈 글 조각을 토큰 대신 세었으므로 실제 토큰 수가 아닙니다.
- **주의할 점 (소스 확인)**
  - PR 응답이 How to Test 섹션 안에서 잘린 경우를 생각해 보겠습니다. 제목·Why·What이 검사를 통과하고 How to Test에 `-` 뒤 공백과 내용이 있는 줄이 하나라도 남아 있으면, 프로그램이 그 섹션을 교체하므로 검증을 통과합니다.
  - 커밋 응답은 제목만 조건에 맞으면 본문이 잘려도 통과합니다.
  - 이 프로그램은 응답의 `finish_reason`을 읽지 않으므로 절단을 따로 알려 주지 않습니다.
- **현재 설정과 출발점**
  - 실제로 성공한 실습(2026-10-20, 2026-11-25)에서는 두 값을 모두 생략했습니다.
  - 지정이 필요하면 위 [옵션 조합 예시](#옵션-조합-예시)의 `--temperature 0.2 --max-tokens 600`을 출발점으로 삼고, 결과와 검증 통과 여부를 보며 조정하세요. 이 값으로 실제 실행한 기록은 없습니다.
  - 공급자나 모델이 특정 값을 지원하지 않으면 HTTP 오류로 끝날 수 있으며, 이 경우에도 요청 1회로 집계됩니다.

#### 컨텍스트 유지 방안 및 출력 검증

- 변경 파일이 많으면 논리적 작업 단위로 나눕니다. 우리 프로그램은 16,000자 초과 시 중단하므로 일부 입력을 묵시적으로 잘라 보내지 않습니다.
- 옵션을 지정하면 요청 JSON에 해당 키가 들어가고, 지정하지 않으면 생략됩니다. 현재 구현은 `finish_reason`을 별도로 검사하거나 출력 절단을 자동 복구하지 않습니다.
- 프롬프트에서 요구한 72자/80자와 마크다운 섹션 형식은 AI가 반드시 준수한다는 보장이 없습니다. Python에서 응답 문자열의 길이 및 구조를 검사합니다.
- `commit`은 제목 50자를 권장하되 8~72자를 검증하고, 본문은 선택입니다. `pr`은 제목 8~80자, Why / What / How to Test의 순서·불릿을 검사합니다. 본문 세부 규격 및 의미 정확성은 사람이 추가 확인합니다.
- 모델별 파라미터 지원이나 품질 변화에 대한 실제 비교 실험은 미실시입니다. 요청 구조의 자동 테스트와 [미션 스토리][story]의 개념 시뮬레이션은 별도로 구분합니다.

---

## 보너스 과제 증빙

### 안전 모드(Safe Mode) 고도화 정책 및 ON/OFF 비교

#### 적용 정책 (숫자 기준 포함)

| 항목 | 기본값 / 정책 | 조정 방법 |
| --- | --- | --- |
| 안전 모드 | ON | CLI `--unsafe`로 필터 해제 |
| 최대 Git 문맥 길이 | 16,000자 | CLI 변경 없음 |
| 위험 파일 | 비밀 파일로 보이는 경로 감지 시 차단 | 기본 안전 모드 |
| 마스킹 | 개인키·이메일·Bearer·자격증명 할당값·알려진 토큰 | 기본 안전 모드 |
| 미추적 파일 | 파일 이름만 수집 | 고정 정책 |

#### 테스트 1: 민감정보 샘플 문맥 ON/OFF 비교 (모의 단위 테스트)

[`test_safe_context`](tests/test_drafts.py)는 가짜 이메일, API 키 할당값, Bearer 토큰이 포함된 동일한 GitChanges를 `prepare_context()`에 전달합니다.

| 비교 항목 | Safe Mode OFF (`safe=False`) | Safe Mode ON (`safe=True`) |
| --- | --- | --- |
| 이메일 | 원문 유지 확인 | 원문이 제거됨 |
| 테스트 API 키 할당값 | 필터 미적용 | 원문이 제거됨 |
| 테스트 Bearer 토큰 | 필터 미적용 | 원문이 제거됨 |
| 외부 AI API 호출 | 0회 | 0회 |

예시(실제 비밀이 아닌 테스트 데이터의 처리 형태):

```diff
+email: test@example.com
+api_key=FAKE_EXAMPLE_VALUE
+Authorization: Bearer FAKE_EXAMPLE_TOKEN
```

안전 모드 적용 후:

```diff
+email: [REDACTED EMAIL]
+api_key=[REDACTED]
+Authorization: Bearer [REDACTED]
```

추가로 위험 경로 차단, 끝이 없는 개인키 블록 차단, 알려진 토큰 제거가 기존 테스트에서 확인됐습니다. 위 예시는 코드의 변환 방식을 보여 준 것이며 실제 서버에 전송한 로그가 아닙니다.

#### 테스트 2: CLI에서 위험 파일 차단 (재현 · 2026-12-03)

임시 연습 사본에 가짜 값을 사용하여 `.env` 변경을 스테이징했을 때 기본 안전 모드가 요청을 차단했습니다.

```text
오류: 비밀 파일로 보이는 경로가 변경 목록에 있어 전송을 중단했습니다.
AI API 요청 횟수: 0
```

CLI에서 `--unsafe`를 켠 실제 비교 호출은 수행하지 않았습니다. ON/OFF 비교는 위 함수 단위 시험으로 확인했으며, 추가 유료 API 호출 없이 안전 정책을 검증했습니다.

---

### 커밋/PR 템플릿 커스터마이징 (작성 규칙 및 적용 결과)

#### 정의한 프롬프트 규칙

팀별 YAML 설정 파일을 읽는 기능은 구현하지 않았습니다. 대신 [`prompts.py`](ai_gitgen/prompts.py)의 두 시스템 프롬프트에서 생성 규칙을 분리합니다.

| 비교 항목 | `commit` | `pr` |
| --- | --- | --- |
| 시스템 프롬프트 | `COMMIT_SYSTEM` | `PR_SYSTEM` |
| 입력 문맥 | Git 변경 정보 | 같은 Git 변경 정보 |
| 제목 | 한 줄, 최대 72자(50자 권장) | `Title:` 접두어, 최대 80자 |
| 본문 | 선택 | Why / What / How to Test, 각 불릿 필수 |
| 공통 규칙 | 한국어, 실제 변경만 설명 | 한국어, 실제 변경만 설명 |
| 테스트 관련 | 수행 사실을 지어내지 않도록 요청 | 수행 주장 검사 및 How to Test를 권장 명령으로 교체 |

같은 README 변경에서 두 명령을 실행한 결과는 위 [실행 및 출력 예시](#실행-및-출력-예시)에 있습니다. 서로 다른 프롬프트가 같은 입력을 서로 다른 용도의 초안으로 만든 실제 사례입니다.

#### 템플릿 적용 전/후 및 검증 범위

PR의 How to Test 후처리에서는 모의 응답의 `All tests passed`를 삭제하고 실행 권장 테스트 명령으로 바꿉니다. 이를 [`test_pr_validation_and_testing_claim_replacement`](tests/test_drafts.py)로 검증했습니다. 실제 API 응답 원문을 저장하지 않았으므로 실제 프롬프트 변경 전/후 품질 비교나 저장소별 컨벤션 적용 결과를 증빙하지는 않습니다.

---

### 실제 리포지토리에 적용하여 PR 1건 완성하기

#### 적용 대상 및 PR 링크

- **실습 저장소**: [Codyssey_B3-2](https://github.com/hyun02063185-AX-beginner/Codyssey_B3-2) 연습용 복제본
- **실습일**: 2026-11-25 (교육장 Mac)
- **관찰한 변경**: README.md 마지막에 학습 메모 한 문장 추가
- **AI 초안 적용 PR**: 아직 증빙 없음. 실제 AI 초안을 생성한 것까지 확인했으며, 그 초안을 사용하여 커밋·PR 등록·병합했다는 기록은 없습니다.

#### 실제 변경 내용 및 도구 실행 결과

```diff
+실습 메모: AI가 작성한 초안은 사람이 검토한다.
```

- 커밋 초안: `README에 실습 메모 문장 추가`
- PR 초안: `README에 'AI 초안은 사람이 검토' 실습 메모 추가`
- 양쪽 모두 실제 API 호출 1회로 생성되었습니다. 전문은 [실행 및 출력 예시](#실행-및-출력-예시) 및 [실습 원문][ev1] 참고.

#### 최종 적용 결과 및 "AI 초안 → 최종 PR" 검토

1. 제목과 본문이 변경 내용에 맞는지 확인했습니다.
2. PR의 Why와 What이 변경 목적과 변경 내용을 설명하는지 확인했습니다.
3. How to Test는 실행 권장 명령이며, 실제로 수행한 테스트는 사용자가 별도 기록해야 합니다.
4. 이번 실습은 초안 생성까지 진행했고, 실제 커밋·PR 적용 보너스 증빙은 미완료입니다.

---

## 향후 개선 방향 (현재 미구현)

> 이 절의 기능은 **현재 프로그램에 없습니다.** 실제 팀 프로젝트에 적용할 때 우선 고려할 개선안이며, 순서는 우선순위입니다.

1. **외부 AI 전송 전 마스킹된 문맥 미리보기와 사용자 확인**
   - 현재: 안전 모드로 가린 문맥이 사용자에게 보이지 않은 채 바로 전송됩니다.
   - 개선안: 가린 문맥을 먼저 보여 주고, 사용자가 승인했을 때만 요청합니다.
   - 기대 효과: 정규식이 놓친 비밀을 전송 전에 사람이 발견할 수 있습니다. 승인하지 않으면 요청은 0회입니다.
2. **커밋과 PR의 Git 변경 수집 범위 구분**
   - 현재: `commit`과 `pr` 모두 같은 범위를 읽습니다. 그 범위는 작업 트리의 staged·unstaged diff와 미추적 파일 이름입니다.
   - 문제 1: 커밋 초안에 실제로 커밋되지 않을 unstaged 변경까지 들어갈 수 있습니다.
   - 문제 2: 이미 커밋한 변경은 `pr` 초안에 들어가지 않습니다. 작업 트리가 깨끗하면 `변경 사항이 없습니다.`로 끝납니다.
   - 개선안: `commit`은 staged 변경만, `pr`은 기준 브랜치와 비교한 커밋 범위를 읽습니다.
3. **사용자에게 변경 목적(Why)을 입력받는 기능**
   - 현재: 목적을 입력받는 칸이 없어 AI가 Git 문맥에서 목적을 추론합니다.
   - 개선안: 실행할 때 목적을 한 줄 입력받아 프롬프트에 넣습니다. 그러면 PR의 Why가 추측이 아니라 작성자의 설명에 근거하게 됩니다.
4. **프로젝트별 커밋·PR 템플릿 설정**
   - 현재: 규칙이 `prompts.py`와 `validators.py`에 고정돼 있습니다.
   - 개선안: 저장소마다 설정 파일로 커밋 규칙(예: 접두어, 본문 형식)과 PR 섹션을 정하고, 프롬프트와 검증이 같은 설정을 읽게 합니다.

---

## 개발·학습·검증

### 자동 테스트

```bash
python3 -m unittest discover -s tests -v
python3 -m compileall -q main.py ai_gitgen tests
```

Windows는 `python`을 사용합니다. 2026-10-20 Windows 및 2026-12-03 macOS(Python 3.9.6) 재검증 기록에서 **14개 테스트 통과, 실패 0개** 및 컴파일 검사가 확인되었습니다. 2026-12-10 문서 보강 중에도 macOS Python 3.12.13에서 같은 14개 테스트가 통과했습니다(작성자 실행, 별도 로그 파일 없음). 모두 모의 API로 실행하여 실제 AI API를 호출하지 않았습니다.

### 공식 평가문항 대응

2026-12-10 B3-2 공식 평가문항을 확보했습니다. 구성은 다음과 같습니다.

- 항목 1 실행 및 기능 검증: 7개
- 항목 2 코드 구조와 설계 이유: 4개
- 항목 3 AI 파라미터 및 프롬프트: 4개
- 항목 4 검토, 보안 및 실무 활용: 3개
- 항목 5 보너스

문항별 시연 방법과 근거는 [동료평가 안내서 §0](docs/peer-review.md#0-공식-평가문항별-확인-안내)에 정리했습니다. 이 저장소의 문서는 근거를 제시할 뿐이며, 평가 통과나 보너스 획득 여부를 판정하지 않습니다.

### 현재 구현의 한계 (미충족·부분)

| 항목 | 상태 | 내용 |
| --- | --- | --- |
| 커밋 본문 형식 | **미충족** | 요구된 본문 형식(파일 1~3개 또는 핵심 변경 1~2개를 불릿으로)을 프롬프트에서 요청하지 않고 검증하지도 않습니다. |
| 커밋 제목 50자 권장 | 부분 | 프롬프트에서 권장만 합니다. 검증은 8~72자만 확인합니다. |
| 프로젝트 루트 실행 | 부분 | Git 저장소 안인지만 확인합니다. 하위 폴더에서도 실행됩니다. |
| 검증 실패 시 재생성·후처리 | 부분 | 재생성하지 않습니다. 후처리는 PR How to Test 교체뿐입니다. |
| temperature·max_tokens 출력 비교 | **미실시** | 요청 JSON에 값이 들어가는 것만 모의 테스트로 확인했습니다. 실제 API로 출력 차이를 비교하지 않았습니다. |
| 공급자의 선택 파라미터 지원 | 미확인 | 코디세이 `gpt-5-mini`가 temperature·max_tokens를 지원하는지 확인하지 않았습니다. |
| 출력 절단 감지 | 미구현 | `finish_reason`을 읽지 않습니다. |
| AI 초안을 실제 커밋·PR에 적용 | 기록 없음 | 초안 생성까지만 실제로 확인했습니다. |

### 미션 학습 목표와 구현 대응

다음은 기존 학습 및 요구사항 정리 문서에 따른 학습 목표 묶음입니다. 공식 평가문항과의 대응은 위 [공식 평가문항 대응](#공식-평가문항-대응)을 참고하세요.

| 학습 목표 | 구현·실습 근거 |
| --- | --- |
| REST API 호출 및 응답·오류 처리 | HTTPS POST, JSON, Bearer 인증, 실제 정상 생성 및 HTTP 400 관찰 |
| AI 모델 및 생성 파라미터 이해 | 실제 모델 사용, 옵션 반영 모의 검증, temperature/max_tokens 실측 비교 미확인 |
| Git–Python 연동 자동화 | subprocess로 status/diff 수집, 변경 없음 시 API 0회, 실제 add 전후 관찰 |
| 변경 맥락에 따른 프롬프트 설계 | Git 문맥과 commit/pr 시스템 프롬프트 결합 |
| 출력 검증 및 후처리 | 제목·섹션·불릿 검사, 테스트 수행 주장 방지, 사람이 최종 판단 |

### 동료평가·학습 자료

- [동료평가 안내서](docs/peer-review.md): 실습 시연, 요구사항별 구현 근거, 예외 및 제한사항
- [QA 보고서](reports/QA.md): 실제 API 실행과 모의 검증을 구분한 기록
- [요구사항 대조](reports/requirements.md): 구현 범위와 미검증 사항
- [단계별 학습 목차](docs/learning/INDEX.md)
- [미션 스토리][story] · [개념지도][concepts]
- [교육장 Mac 실습 기록 1][ev1] · [실습 기록 2][ev2]

README의 목차 및 설명 구성은 동료의 [wasw2123/cds-b3-2](https://github.com/wasw2123/cds-b3-2) README를 작성자 허락 아래 참고했습니다. 프로그램 구현과 실습 결과는 본 저장소 자료에 근거하여 독립적으로 정리했습니다.

[story]: https://hyun02063185-ax-beginner.github.io/codyssey-mission-tech-glossary/#/missions/main-M06/story
[concepts]: https://hyun02063185-ax-beginner.github.io/codyssey-mission-tech-glossary/#/missions/main-M06/story/concepts
[ev1]: https://github.com/hyun02063185-AX-beginner/codyssey-mission-tech-glossary/blob/9620db0417f175d78ea6523942c077ac3aeb525d/content/mission-stories/main-m06/assets/evidence/lab-v0.3-owner-2026-11-25.txt
[ev2]: https://github.com/hyun02063185-AX-beginner/codyssey-mission-tech-glossary/blob/9620db0417f175d78ea6523942c077ac3aeb525d/content/mission-stories/main-m06/assets/evidence/lab-v0.3-r1-owner-2026-11-25.txt
[mt]: https://github.com/hyun02063185-AX-beginner/codyssey-mission-tech-glossary/blob/9620db0417f175d78ea6523942c077ac3aeb525d/content/mission-stories/main-m06/assets/evidence/max-tokens-v0.5-claude-2026-11-28.json
