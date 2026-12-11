# AI 기반 Git 커밋 메시지 / PR 초안 자동 생성기 (`Codyssey_B3-2`)

로컬 Git 저장소의 변경 사항(`git status`, `git diff`)을 읽어 외부 AI API에 보내고, **커밋 메시지**와 **Pull Request(PR) 제목·본문 초안**을 터미널에 출력하는 Python CLI 도구입니다.

- **미션**: 코디세이 B3-2 — 내가 고친 코드 설명을 AI가 대신 써주는 도우미 만들기
- **실습 주제**: Git–Python–REST API 연동, 생성 파라미터와 프롬프트 설계, 출력 검증과 민감정보 보호
- **역할의 경계**: 프로그램은 **검토용 초안만** 출력합니다. 실제 커밋·push·PR 등록은 사람이 검토한 뒤 직접 합니다.

---

## 주요 기능

- **Git 변경 수집** (`ai_gitgen/git_collector.py`)
  - 현재 브랜치, 변경 파일, 미추적 파일 이름, staged·unstaged diff를 수집합니다.
  - `subprocess.run()`으로 Git을 실행하며 셸을 거치지 않습니다.
  - 변경이 없으면 AI API를 부르지 않고 끝납니다.
- **Safe Mode 기본 활성화** (`ai_gitgen/security.py`)
  - 비밀 파일로 보이는 경로가 있으면 전송을 멈춥니다.
  - 이메일·토큰·자격증명 값·개인키를 **정규식**으로 가립니다.
  - 16,000자를 넘는 문맥은 보내지 않습니다.
- **REST API 직접 연동** (`ai_gitgen/ai_client.py`)
  - 표준 라이브러리 `urllib`로 HTTPS POST, Bearer 인증, JSON 요청·응답을 처리합니다.
  - 키 누락, HTTP 오류, 네트워크 실패를 구분해 알리며 자동 재시도는 하지 않습니다.
- **프롬프트와 출력 검증** (`ai_gitgen/prompts.py`, `ai_gitgen/validators.py`)
  - commit·pr 작성 규칙을 system 프롬프트로 보냅니다.
  - 받은 초안의 제목 길이, PR 섹션(Why·What·How to Test)과 불릿을 Python이 다시 검사합니다.
  - PR의 How to Test는 실행 권장 명령으로 바꿉니다.

---

## 프로젝트 구조

```text
Codyssey_B3-2/
├── main.py                 # CLI 진입점 (argparse, 실행 순서와 오류 처리)
├── ai_gitgen/
│   ├── git_collector.py    # git status / diff 수집 (subprocess)
│   ├── security.py         # Safe Mode: 위험 경로 차단, 정규식 마스킹, 길이 제한
│   ├── prompts.py          # commit / pr 시스템 프롬프트 상수
│   ├── ai_client.py        # urllib 기반 HTTPS POST와 오류 변환
│   └── validators.py       # 초안 형식 검증과 PR How to Test 교체
├── tests/                  # 모의 API 테스트 14개
├── docs/                   # 동료평가 안내서, 실습 상세 가이드, 학습 자료
└── reports/                # 요구사항 대조, QA, 개발 단계 기록
```

### 처리 흐름

```mermaid
flowchart TD
    A["사용자: main.py commit / pr"] --> B["Git 변경 정보 수집"]
    B --> C{"변경 사항 있음?"}
    C -- 아니오 --> D["안내 후 종료 · API 0회"]
    C -- 예 --> E["Git 문맥 구성 및 안전 검사"]
    E --> F["프롬프트 및 요청 JSON 구성"]
    F --> G["외부 AI API · HTTPS POST"]
    G --> H["응답 텍스트 추출 · choices[0].message.content"]
    H --> I["형식 검사 및 후처리"]
    I --> J["터미널 초안 출력 · 사람 검토"]
    E -- 차단 --> K["오류 안내 · 종료"]
    G -- 실패 --> K
    I -- 부적합 --> K
```

### 주요 설계 선택과 이유

아래 설명 중 코드 주석·독스트링에 적힌 내용은 원문을 함께 인용했습니다. 나머지는 현재 구조에서 확인되는 장점입니다.

#### 1. 관심사의 분리: 파일마다 한 가지 일

| 파일 | 입력 정보 | 주요 기능 및 활용 기술 | 처리 결과 및 전달 |
| --- | --- | --- | --- |
| `main.py` | 명령(`commit`·`pr`)과 옵션, 환경변수 `CODYSSEY_API_URL`·`CODYSSEY_MODEL`·`CODYSSEY_API_KEY` | **argparse**로 인수 해석, 모듈 호출 순서 결정, 네 가지 예외를 한 곳에서 처리 | 초안 → stdout<br>오류·`AI API 요청 횟수: N` → stderr<br>종료 코드 0·1 |
| `git_collector.py` | 저장소 경로(현재 폴더) | **subprocess**(셸 미사용)로 `git rev-parse`·`branch`·`status`·`diff`·`diff --cached` 실행 | `GitChanges` → `main.py`<br>실패 시 `GitError` |
| `security.py` | `GitChanges`, Safe Mode 여부 | 여섯 칸 문맥 조립, **re** 정규식으로 위험 경로 검사·민감값 마스킹, 16,000자 검사 | 전송할 user 메시지 → `main.py`<br>실패 시 `SecurityError` |
| `prompts.py` | 없음(상수만 정의) | commit·pr 작성 규칙 문자열 `COMMIT_SYSTEM`·`PR_SYSTEM` | system 메시지 → `main.py`가 골라 `ai_client.py`에 전달 |
| `ai_client.py` | system·user 메시지, URL·모델·키, 선택 파라미터 | 설정 검사, **json**으로 요청 본문 구성, **urllib**로 HTTPS POST(Bearer, timeout 30초), 전송 시도 집계 | AI 초안(`choices[0].message.content`) → `main.py`<br>실패 시 `APIError` |
| `validators.py` | AI 초안 문자열 | 문자열 처리와 **re**로 제목 길이·PR 섹션·불릿 검사, 테스트 수행 주장 거부, How to Test 교체 | 검증된 초안 → `main.py`가 출력<br>실패 시 `DraftError` |

- 모듈끼리는 서로를 호출하지 않습니다. `main.py`가 실행 순서와 중단 여부를 정하고, 앞 모듈의 결과를 다음 모듈에 넘깁니다.
- `security.py`는 `GitChanges` 형식만 가져올 뿐 Git을 실행하지 않습니다.
- AI에 보내는 Git 문맥은 `Branch` · `Status` · `Changed files` · `Untracked files (names only)` · `Staged diff` · `Unstaged diff` 여섯 칸입니다.

#### 2. Git 변경 수집과 AI API 통신의 분리

수집(`git_collector.py`)과 통신(`ai_client.py`)은 서로를 모르고, `main.py`가 `security.prepare_context()`를 거쳐 둘을 잇습니다. `security.py` 독스트링도 이 단계를 "Minimize and screen Git context before sending it to an external API"로 설명합니다.

- 변경이 없으면 `AIClient`를 만들기 전에 끝나므로 요청이 0회입니다.
- 전송 전 검사를 둘 자리가 한 곳으로 정해집니다.
- 두 부분을 따로 테스트할 수 있어 키와 네트워크 없이 14개 테스트를 실행합니다.
- 공급자의 요청 형식이 바뀌면 `ai_client.py`만 고치면 됩니다.

#### 3. 프롬프트 설계와 출력 검증의 분리

같은 규칙(커밋 제목 72자, PR 제목 80자, Why·What·How to Test 섹션과 불릿)이 `prompts.py`에는 **요청**으로, `validators.py`에는 **검사**로 들어 있습니다. `validators.py` 독스트링은 "Reject malformed drafts and normalize test instructions"입니다.

- 프롬프트의 규칙은 요청일 뿐 지켜진다는 보장이 없으므로 Python이 독립적으로 다시 검사합니다.
- 프롬프트 문구를 다듬어도 검사 기준은 그대로 유지됩니다.
- 검사 코드는 네트워크 없이 테스트할 수 있습니다.

#### 4. API 파라미터를 CLI 옵션으로 제공하는 이유

- `--model`·`--api-url`은 환경변수를 기본값으로 씁니다.
- `--temperature`·`--max-tokens`는 지정하지 않으면 요청 JSON에서 빠집니다(모의 `test_no_optional_parameters_by_default`).
- 허용 범위(0~2, 1~8192)는 보내기 전에 검사합니다. temperature 범위 거부는 요청 0회로 재현했고, max_tokens 범위 거부는 소스로 확인했습니다.
- 두 선택 옵션의 도움말에는 "공급자와 모델이 지원할 때만 사용"이라고 적혀 있습니다(`main.py`).

이렇게 하면 코드를 고치지 않고 값을 바꿔 비교할 수 있고, 지원을 확인하지 않은 값은 기본적으로 보내지 않아 요청 실패 위험이 줄어듭니다. 키는 실행 인수로 받지 않으므로 `python3 main.py …` 명령에 키가 남지 않습니다.

#### 5. 단계별 예외 처리와 종료 코드의 활용

| 단계 | 예외 클래스 | 예 | 요청 횟수 |
| --- | --- | --- | --- |
| Git 수집 | `GitError` | 저장소가 아닌 폴더 | 0 |
| 전송 전 검사 | `SecurityError` | 위험 파일 경로 | 0 |
| 설정·요청·응답 | `APIError` | 키 누락, HTTP 401 | 설정 오류 0, 전송 시도 뒤 1 |
| 결과 검사 | `DraftError` | PR 섹션에 불릿 없음 | 1 |

- 네 예외는 stderr에 `오류: …`를 쓰고 종료 코드 1로 끝납니다.
- 인수 해석 뒤에는 `finally`가 결과와 관계없이 `AI API 요청 횟수: N`을 stderr에 씁니다. `--help`와 인수 형식 오류는 그 전에 `argparse`가 처리하므로 이 줄이 없습니다.

이렇게 하면 다음과 같은 장점이 있습니다.

- 메시지가 실패한 단계를 알려 주므로 고칠 곳(키, 네트워크, 변경 파일)이 바로 보입니다.
- 스크립트는 종료 코드만으로 성공을 판단합니다.
- 요청 횟수로 전송 시도 여부를 압니다. 이 수는 전송 시도 횟수이며 과금 기록이 아닙니다.

메시지 원문은 [예외 상황 출력 예시](#3-예외-상황-출력-예시)에 있습니다.

#### 6. 자동 재생성 대신 형식 검증과 PR How to Test 후처리를 택한 이유

코드에는 이렇게 적혀 있습니다.

- `ai_client.py` 독스트링: "one request per draft"
- `validators.py` 주석: "테스트 수행 주장은 diff만으로 확인할 수 없으므로, AI가 쓴 테스트 문장을 모두 재현 가능한 행동 지시로 바꾸고 통과했다고 주장하지 않는다."

- 명령 1회에 전송 시도가 최대 1회이므로 요청 수의 상한을 미리 알 수 있습니다.
- 다시 요청해도 형식이 맞는다는 보장이 없으므로 실패를 숨기지 않고 알립니다.
- Git 문맥만으로는 테스트 실행 여부를 알 수 없어 How to Test를 `실행 권장: python -m unittest discover -s tests`로 바꿉니다.

**감수한 점**

- 검증에 실패하면 사용자가 다시 실행해야 하고, 그만큼 요청이 늘어납니다.
- How to Test는 변경과 관계없이 같은 문장이 됩니다.
- Why·What의 의미가 정확한지는 검사하지 않습니다.

#### 7. 사람이 최종 결과를 검토하는 설계

프로그램은 초안만 출력하고(커밋·push·PR 등록 없음) 끝에 `=== 끝: 내용을 확인한 뒤 사용하세요 ===`를 표시합니다.

- 자동 검증은 길이·구조와 PR의 대표적인 테스트 수행·통과 주장만 봅니다.
- Git 문맥 여섯 칸에는 변경 목적을 적는 칸이 없으므로 PR의 Why는 AI가 추론한 문장입니다([PR 초안 검토](#2-pr-제목본문-생성) 표 참고).
- 의도, 테스트 실행 여부, 민감정보 잔존은 사람이 판단합니다.

---

## 사전 요구사항 및 설치 방법

- **Python**: 3.10 이상 권장. 실제 실행은 Windows 3.14.6과 교육장 macOS 3.9.6에서 확인했습니다.
- **Git**: `git` CLI가 필요합니다.
- **패키지**: 외부 패키지를 쓰지 않으므로 pip·uv 설치가 필요 없습니다.

```bash
git clone https://github.com/hyun02063185-AX-beginner/Codyssey_B3-2.git
cd Codyssey_B3-2
python3 main.py --help        # 사용법과 옵션 (API 키 불필요, 요청 0회)
```

macOS·Linux는 `python3`, Windows PowerShell은 `python`을 씁니다. 실습·평가용 **새 연습 폴더**를 만드는 bash·PowerShell 명령은 [실습 상세 가이드 1단계](docs/practice-lab.md#1단계-새-연습-폴더-만들기)에 있습니다.

---

## 환경변수(API Key) 설정 방법

API 키는 코드·CLI 인수·문서·캡처·커밋에 넣지 않고 **현재 터미널의 환경변수**로만 둡니다. 아래 방법은 키를 화면과 셸 기록에 남기지 않습니다.

macOS·Linux (bash·zsh):

```bash
printf 'API 키: '; IFS= read -rs CODYSSEY_API_KEY; echo; export CODYSSEY_API_KEY
export CODYSSEY_API_URL='https://copa.codyssey.kr/v1/chat/completions'
export CODYSSEY_MODEL='gpt-5-mini'
echo "키 길이: ${#CODYSSEY_API_KEY}"        # 값은 출력하지 않고 입력 여부만 확인
```

Windows PowerShell (5.1·7):

```powershell
$k = Read-Host "API 키" -AsSecureString
$env:CODYSSEY_API_KEY = [Net.NetworkCredential]::new('', $k).Password; Remove-Variable k
$env:CODYSSEY_API_URL = "https://copa.codyssey.kr/v1/chat/completions"
$env:CODYSSEY_MODEL = "gpt-5-mini"
"키 길이: " + $env:CODYSSEY_API_KEY.Length
```

- URL·모델은 Windows(2026-10-20)와 Mac(2026-11-25) 실습에서 실제로 성공한 값입니다. 공급자의 현재 안내를 확인하세요.
- `export CODYSSEY_API_KEY='키'`처럼 키를 명령줄에 직접 쓰면 셸 기록에 남을 수 있습니다.
- `.env` 자동 로딩은 구현하지 않았습니다.

---

## 사용 방법 및 CLI 옵션

### 기본 명령어

```bash
python3 main.py commit      # 커밋 메시지 초안
python3 main.py pr          # PR 제목·본문 초안
python3 main.py --help      # 도움말 (-h)
```

- 도움말의 `{commit,pr}`은 만들 **초안의 종류**입니다. `python3 main.py commit`은 `git commit`을 실행하지 않습니다.
- 두 명령 모두 작업 트리의 staged·unstaged 변경과 미추적 파일 이름을 함께 읽습니다.
- Git 저장소 루트에서 실행을 권장합니다.

### 전체 옵션 표

| 옵션 | 기본값 | 설명 |
| :--- | :---: | :--- |
| `--api-url` | `CODYSSEY_API_URL` | Chat Completions 전체 HTTPS URL |
| `--model` | `CODYSSEY_MODEL` | 공급자가 지원하는 모델 ID |
| `--temperature` | 미지정(요청에서 생략) | 생성 후보 선택 경향. 허용 범위 0~2 |
| `--max-tokens` | 미지정(요청에서 생략) | 출력 토큰 수 상한 관련 설정. 허용 범위 1~8192 |
| `--unsafe` | OFF (Safe Mode ON) | 민감정보 필터와 위험 경로 검사 해제. 16,000자 제한은 유지 |

HTTP timeout은 30초로 고정입니다. 키는 옵션이 아니라 환경변수로만 받습니다.

### 옵션 조합 예시

```bash
python3 main.py commit --model gpt-5-mini --api-url https://copa.codyssey.kr/v1/chat/completions
python3 main.py pr --temperature 0.2 --max-tokens 600   # 모델의 지원이 확인된 경우에만
```

선택 파라미터가 요청에 반영되는지는 모의 테스트로만 확인했습니다. 코디세이 `gpt-5-mini`의 지원 여부는 확인하지 않았고, 실제 실습에서는 두 값을 생략했습니다.

### 실습: README 한 줄 변경

메모 한 줄을 추가해 **Git 변경 → 커밋 초안 → PR 초안**까지 따라가는 대표 실습입니다. 운영체제별 명령, 안전 확인 스크립트, Python 실험 코드는 [실습 상세 가이드](docs/practice-lab.md)에 있습니다.

> **안전 수칙**
> - **연습용 복제본**(새 연습 폴더에 받은 저장소)에서만 합니다.
> - 커밋·push·PR 등록은 하지 않습니다.
> - 실제 API는 4단계 `commit`과 5단계 `pr`에서 한 번씩, **모두 2회**만 씁니다. 사용량과 비용이 생길 수 있고, 실패한 요청도 1회로 셉니다.

**1. 연습용 Git 저장소 준비**

새 연습 폴더에 저장소를 받은 뒤, API 설정을 지운 채 변경 없는 상태를 확인합니다.

```bash
unset CODYSSEY_API_KEY CODYSSEY_API_URL CODYSSEY_MODEL
python3 main.py commit; echo "exit=$?"
```

`변경 사항이 없습니다.`, `AI API 요청 횟수: 0`, `exit=0`이 나옵니다. 변경이 없으면 키를 확인하기 전에 끝납니다.

**2. README 한 줄 변경**

편집기로 `README.md` 맨 끝에 아래 한 줄을 추가하고 저장합니다. 자동으로 추가하는 스크립트는 [실습 상세 가이드 3단계](docs/practice-lab.md#3단계-메모-추가와-두-가지-diff-자동-확인-스크립트)에 있습니다.

```text
실습 메모: AI가 작성한 초안은 사람이 검토한다.
```

**3. Git 변경사항 확인**

`git add` 전후의 diff를 비교합니다.

```bash
git status --short; git diff; git diff --cached     # add 전
git add README.md
git status --short; git diff; git diff --cached     # add 후
git restore --staged README.md                      # 스테이징만 풀고 수정은 남김
```

| | add 전 | add 후 |
| --- | --- | --- |
| `git status --short` | ` M README.md` | `M  README.md` |
| `git diff` (스테이징 ↔ 작업 폴더) | 메모 줄 | 출력 없음 |
| `git diff --cached` (마지막 커밋 ↔ 스테이징) | 출력 없음 | 메모 줄 |

변경이 어느 쪽에 있을지 모르므로 프로그램은 두 diff를 모두 읽습니다.

Python이 Git 결과를 받는 방식(`subprocess`)과, 실제로 보낼 Git 문맥·요청 JSON을 **보내지 않고** 출력하는 실험은 [실습 상세 가이드 4~6단계](docs/practice-lab.md#4단계-python이-git-결과를-받는-방법-subprocess-실험)에 있습니다(요청 0회).

**4. 커밋 메시지 초안 생성 (요청 1회)**

[환경변수](#환경변수api-key-설정-방법)를 설정한 같은 터미널에서 실행합니다. URL은 공급자가 안내한 최종 HTTPS 주소를 그대로 씁니다.

```bash
python3 main.py commit
```

실제 출력은 [커밋 메시지 생성 예시](#1-커밋-메시지-생성)에 있습니다.

**5. PR 초안 생성 및 검토 (요청 1회)**

4단계와 같은 변경 상태에서 실행합니다(사이에 파일 변경·`git add` 없음).

```bash
python3 main.py pr
```

AI 결과는 실행마다 다를 수 있으니 3단계의 diff와 비교해 검토합니다. 실제 출력과 비교 표는 [PR 초안 생성 예시](#2-pr-제목본문-생성)에 있습니다.

**실습 정리 (요청 0회)**

API 설정을 먼저 지워 요청이 나갈 수 없게 하고, 메모를 되돌립니다.

```bash
unset CODYSSEY_API_KEY CODYSSEY_API_URL CODYSSEY_MODEL
git restore README.md         # 연습용 복제본에서만: 메모 되돌리기
git status --short            # 출력 없음 = 깨끗함
```

끝나면 터미널을 닫고, 보관할 파일이 없으면 연습 폴더를 지웁니다. stdout·stderr를 파일로 나눠 확인하는 명령은 [실습 상세 가이드 9단계](docs/practice-lab.md#9단계-출력-통로와-종료-코드-확인-실습-정리)에 있습니다.

---

## 실행 및 출력 예시

아래 1·2는 2026-11-25 교육장 Mac의 연습용 복제본에서 [실습](#실습-readme-한-줄-변경)을 실제 API로 실행한 결과입니다([실습 원문][ev1]).

### 1. 커밋 메시지 생성

`python3 main.py commit`

```text
=== 검토용 초안: COMMIT ===
README에 실습 메모 문장 추가

README.md 마지막에 "실습 메모: AI가 작성한 초안은 사람이 검토한다." 문장을 새 줄로 추가함.
=== 끝: 내용을 확인한 뒤 사용하세요 ===
AI API 요청 횟수: 1
```

### 2. PR 제목·본문 생성

`python3 main.py pr`

```text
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

변경 상태가 같으면 두 명령은 같은 Git 문맥(`user`)에 다른 작성 규칙(`system`)을 담습니다. 이는 구현상 예상이며, 실제 요청 본문은 저장하지 않았습니다.

**초안 검토: 실제 diff와 비교**

| 초안 내용 | diff와 비교 | 판단 |
| --- | --- | --- |
| 파일 `README.md` 끝에 “빈 줄 한 줄과 … 문구” | `+`(빈 줄)과 `+실습 메모…`, 뒤에 줄 없음 | 사실 |
| Why | diff에는 변경 이유가 없음 | AI의 추측. 사람이 확인·수정 |
| How to Test | 프로그램이 넣은 권장 명령 | 실행하기 전까지 테스트 기록 아님 |

### 3. 예외 상황 출력 예시

```text
# 저장소가 아닌 폴더
오류: fatal: not a git repository (or any of the parent directories): .git
AI API 요청 횟수: 0

# 주소·모델이 없는 경우
오류: 확인된 API 주소와 모델이 필요합니다. --api-url, --model 또는 환경변수를 설정하세요.
AI API 요청 횟수: 0

# 주소·모델은 있지만 키가 없는 경우
오류: 모델과 CODYSSEY_API_KEY가 필요합니다.
AI API 요청 횟수: 0

# 위험 파일 경로 감지
오류: 비밀 파일로 보이는 경로가 변경 목록에 있어 전송을 중단했습니다.
AI API 요청 횟수: 0

# HTTP 오류 (실제 실습에서 관찰, 원인 미확정)
오류: AI API 응답 오류 (HTTP 400).
AI API 요청 횟수: 1

# 초안 검증 실패 (소스 기준, 요청 1회 뒤)
오류: 각 PR 섹션에는 불릿이 필요합니다.
```

- **요청 횟수**: 프로그램이 전송을 **시도한** 횟수입니다.
  - `0`: 보내기 전에 멈췄습니다(주소·모델·키 누락, 위험 파일).
  - `1`: 전송을 시도한 뒤 실패했습니다. 서버 거절·네트워크 실패·응답 형식 오류·초안 검증 실패는 오류 문구로 구분합니다.
  - 같은 오류로 반복 요청하지 않습니다.
- **종료 코드**: 정상과 변경 없음은 0, 프로그램이 처리한 오류는 1, 인수 형식 오류는 2(`argparse`)입니다.
- **출력 통로**: 초안과 `변경 사항이 없습니다.`는 stdout, 요청 횟수와 오류는 stderr로 나갑니다.

요청 0회인 위 오류는 키 없이 재현한 출력입니다. 401·네트워크 실패는 모의 테스트로 검증했고, HTTP 400 뒤 키를 다시 입력해 성공한 것의 인과관계는 확인하지 못했습니다. 403·JSON 형식 오류 등을 포함한 전체 오류 목록과 근거는 [동료평가 안내서 §6](docs/peer-review.md#6-오류-처리-및-보안-검증)과 [QA 보고서](reports/QA.md)에 있습니다.

### 4. 자동 테스트

```bash
python3 -m unittest discover -s tests -v
python3 -m compileall -q main.py ai_gitgen tests
```

- 모의 API 테스트 14개와 컴파일 검사이며, 실제 API 호출은 0회입니다.
- Windows와 macOS(Python 3.9.6·3.12.13)에서 **14개 통과, 실패 0개**를 확인했습니다.
- 실행 환경별 기록과 파일별 테스트는 [실습 상세 가이드](docs/practice-lab.md#자동-테스트-실행-기록과-파일별-테스트)에 있습니다.

---

## 보안 및 운영 주의사항

### 1. 민감정보 포함 가능성과 Safe Mode 대응

`git diff`에는 API 키·토큰·개인정보가 들어갈 수 있습니다. **Safe Mode는 기본 ON**이며, Python 표준 라이브러리 `re` 정규식으로 보내기 전에 아래 세 가지를 확인합니다.

**① 위험 파일 탐지 및 전송 차단**

- `.env`, 개인키·인증서 파일처럼 비밀 파일로 보이는 경로가 변경 목록에 있으면 **전송을 중단**합니다.
- 개인키 시작 표지가 있는데 완전한 키 블록이 하나도 없으면 역시 중단합니다.
- 두 경우 모두 요청은 0회입니다.

**② 민감정보 탐지 및 마스킹**

- 개인키 블록, 이메일, `Bearer` 토큰, 자격증명 할당값, 알려진 토큰 형식을 차례로 `[REDACTED …]`로 바꿉니다.
- 미추적 파일은 내용 없이 이름만 수집합니다.

**③ 전송량 제한**

- 마스킹한 뒤 문맥이 **16,000자**를 넘으면 몰래 잘라 보내지 않고 중단합니다.
- 프로그램 자체의 글자 수 제한이며 공급자의 토큰 한도와 다릅니다. `--unsafe`에서도 적용됩니다.

검사 순서는 위험 경로 확인 → 여섯 칸 문맥 조립 → 불완전한 개인키 블록 확인 → 다섯 가지 패턴 마스킹 → 16,000자 확인입니다.

#### Python `re` 정규식으로 구현한 검사 (`security.py`)

| 정규식 상수 | 동작 | 잡는 형태 | 놓치는 예 |
| --- | --- | --- | --- |
| `RISKY_PATH` | `search()` → 중단 | `.env`, `.env.*`, `id_rsa`·`id_ed25519`로 시작하는 이름, `*.pem`·`*.key`·`*.p12`·`*.pfx` | `.envrc`, `secrets.json`, `credentials.json` |
| `PRIVATE_KEY_MARKER` / `PRIVATE_KEY` | 완전한 블록이 없으면 중단, 있으면 `sub()` → `[REDACTED PRIVATE KEY]` | `-----BEGIN … PRIVATE KEY-----`부터 `END` 표지까지(`re.S`) | 표지가 없는 키 원문 |
| `EMAIL` | `sub()` → `[REDACTED EMAIL]` | 일반적인 이메일 주소 형식 | — |
| `BEARER` | `sub()` → `Bearer [REDACTED]` | `Bearer` 다음 공백 뒤의 값 | `Bearer` 없이 쓴 토큰 |
| `ASSIGNMENT` | `sub()`로 값만 `[REDACTED]` | `api_key`·`apikey`·`api-key`·`access_token`·`secret`·`password` 뒤 `=`/`:`와 8자 이상의 값 | `client_secret=…`·`DB_PASSWORD=…`(이름 앞에 글자가 붙은 경우), `token=…`, 7자 이하의 값 |
| `KNOWN_TOKEN` | `sub()` → `[REDACTED TOKEN]` | `sk-`·`ghp_`·`github_pat_` 뒤 16자 이상, `AKIA` 뒤 대문자·숫자 16자 | 다른 서비스의 토큰 형식 |

- `RISKY_PATH`는 대소문자를 무시하고, Windows 경로의 `\`를 `/`로 바꿔 검사합니다.
- 완전한 개인키 블록이 하나라도 있으면 중단 조건이 적용되지 않고, 가림은 정규식과 일치한 구간에만 적용됩니다.
- "놓치는 예"는 자동 테스트 결과가 아닙니다. 정규식 상수에 가짜 값을 넣어 직접 확인했고(별도 로그 없음, API 0회), 개인키 행은 소스를 읽어 판단했습니다. 근거는 [동료평가 안내서 항목 4](docs/peer-review.md#항목-4--검토-보안-및-실무-활용)에 있습니다.

> 자동 마스킹은 모든 비밀의 탐지를 보장하지 않습니다. Git에 비밀 파일을 추적하지 말고, 전송 전에 staged/unstaged diff를 직접 검토하세요. `--unsafe`는 실제 민감정보가 없다고 확인한 경우에만 씁니다.

### 2. 비용·요청 횟수 제한 및 권장 사용법

- **모델**: `gpt-5-mini`로 Windows와 Mac에서 정상 생성을 확인했습니다. 하드코딩된 기본 모델은 없습니다.
- **요청 횟수**: 명령 1회에 전송 시도는 최대 1회입니다.
  - 변경 없음, 설정·키 누락, 전송 전 검사 실패는 0회입니다.
  - 응답 오류나 형식 오류에도 재요청하지 않습니다.
  - `urllib`가 따라가는 HTTP 리다이렉트는 세지 않으므로 공급자가 안내한 최종 주소를 씁니다.
- **비용**: 공급자 요금·크레딧 정책에 따라 발생할 수 있으며 프로그램이 산출하지 않습니다. 변경 범위를 작게 유지하고 diff를 확인한 뒤 실행합니다.

### 3. API 파라미터(`max_tokens`, `temperature`)의 출력 품질 영향 및 절단 주의

- `model`: 생성할 AI 모델 ID
- `temperature`: 생성 후보의 선택 경향
- `max_tokens`: 출력 토큰 수의 상한 관련 설정

지원 여부는 공급자와 모델마다 다릅니다.

#### 값 선택 기준 (권장 방향이며 실측 결과가 아님)

실제 API로 값을 바꿔 출력을 비교한 적은 없습니다. 아래 기준은 초안의 용도와 이 프로그램의 검증 방식에서 이끌어 낸 것입니다.

- **temperature**
  - 초안에서는 다양한 표현보다 변경 사실과 형식이 중요하므로, 지정한다면 낮은 값(예: 0~0.3)부터 시도합니다.
  - 낮을수록 상대적으로 일관된 결과를 기대할 수 있지만 사실·형식을 보장하지는 않습니다.
  - 허용 범위 0~2는 입력 오류를 막는 범위일 뿐 권장값이 아닙니다.
  - 값을 높이면 형식 검증 실패 가능성이 커질 수 있습니다(직접 측정 아님).
- **max_tokens**
  - PR은 제목과 세 섹션이 모두 있어야 하므로 커밋보다 넉넉하게 잡습니다(토큰 수 ≠ 글자 수).
  - 잘린 PR에 섹션이나 불릿이 빠지면 검증에서 거부되어 종료 코드 1로 끝납니다. 재생성하지 않으므로 전송 시도는 1회입니다.
  - 교육용 [max_tokens 시뮬레이션 기록][mt]은 모의 응답과 공백 단위 조각을 썼으므로 실제 토큰 수가 아닙니다.
- **출발점**
  - 성공한 실습(2026-10-20, 2026-11-25)은 두 값을 생략했습니다.
  - 지정한다면 [옵션 조합 예시](#옵션-조합-예시)의 값에서 시작해 검증 통과 여부를 보며 조정합니다. 이 값으로 실행한 기록은 없습니다.
  - 지원하지 않는 값은 HTTP 오류로 끝나며 요청 1회로 집계됩니다.

#### 절단 시 주의할 점 (소스 확인)

- How to Test 섹션 안에서 잘린 PR은 `-` 뒤 내용이 있는 줄이 하나라도 남아 있으면 섹션 교체로 검증을 통과합니다.
- 커밋은 제목만 맞으면 본문이 잘려도 통과합니다.
- 응답의 `finish_reason`을 읽지 않으므로 절단을 따로 알리지 않습니다.

#### 컨텍스트 유지 방안 및 출력 검증

- 변경 파일이 많으면 논리적 작업 단위로 나눕니다. 16,000자를 넘으면 중단하므로 입력을 몰래 잘라 보내지 않습니다.
- 프롬프트의 형식 규칙은 지켜진다는 보장이 없어 Python이 길이와 구조를 다시 검사합니다([설계 3](#3-프롬프트-설계와-출력-검증의-분리)). 의미의 정확성은 사람이 확인합니다.
- 모델별 파라미터 지원이나 품질 변화의 실제 비교는 하지 않았습니다. 요청 구조의 자동 테스트와 [미션 스토리][story]의 개념 시뮬레이션은 구분합니다.

---

## 보너스 과제 증빙

| 과제 | 증빙 | 현재 상태 |
| --- | --- | --- |
| Safe Mode 고도화 및 ON/OFF 비교 | 모의 단위 테스트, CLI 차단 재현 | 일부 증빙 (`--unsafe` 실제 호출 비교 없음) |
| 커밋/PR 템플릿 커스터마이징 | 소스 `prompts.py`, 모의 테스트 | 일부 증빙 (설정 파일 기반 템플릿 미구현) |
| 실제 리포지토리에 PR 1건 완성 | 실제 API로 초안 생성 | **미완료** (커밋·PR 등록 기록 없음) |

이 표는 증빙 범위를 정리한 것이며, 보너스 획득 여부를 판정하지 않습니다.

### 안전 모드(Safe Mode) 고도화 정책 및 ON/OFF 비교

**정책**: 기본 ON이며 `--unsafe`로 위험 경로 차단과 마스킹을 끕니다. 검사 순서와 정규식은 [보안 1](#1-민감정보-포함-가능성과-safe-mode-대응)에 있습니다.

**테스트 1 — ON/OFF 비교 (모의 단위 테스트)**

[`test_safe_context`](tests/test_drafts.py)는 가짜 이메일·API 키 할당값·Bearer 토큰이 든 같은 `GitChanges`를 `prepare_context()`에 넣습니다.

- `safe=False`: 이메일 원문이 남고 필터가 적용되지 않습니다.
- `safe=True`: 세 원문이 모두 제거됩니다.
- 두 경우 모두 외부 호출은 0회입니다.

```diff
+email: test@example.com                  →  +email: [REDACTED EMAIL]
+api_key=FAKE_EXAMPLE_VALUE               →  +api_key=[REDACTED]
+Authorization: Bearer FAKE_EXAMPLE_TOKEN →  +Authorization: Bearer [REDACTED]
```

위험 경로 차단, 끝이 없는 개인키 블록 차단, 알려진 토큰 제거도 기존 테스트로 확인했습니다. 위 예시는 변환 방식을 보인 것이며 서버에 전송한 로그가 아닙니다.

**테스트 2 — CLI에서 위험 파일 차단 (재현 · 2026-12-03)**

임시 연습 사본에서 가짜 값의 `.env` 변경을 스테이징하자 다음과 같이 차단됐습니다.

```text
오류: 비밀 파일로 보이는 경로가 변경 목록에 있어 전송을 중단했습니다.
AI API 요청 횟수: 0
```

`--unsafe`를 켠 실제 호출 비교는 하지 않았습니다.

### 커밋/PR 템플릿 커스터마이징 (작성 규칙 및 적용 결과)

팀별 YAML 설정 파일은 구현하지 않았고, [`prompts.py`](ai_gitgen/prompts.py)의 두 시스템 프롬프트로 규칙을 분리합니다.

| 비교 항목 | `commit` | `pr` |
| --- | --- | --- |
| 시스템 프롬프트 | `COMMIT_SYSTEM` | `PR_SYSTEM` |
| 제목 | 한 줄, 8~72자(50자 권장) | `Title:` 접두어, 8~80자 |
| 본문 | 선택 | Why / What / How to Test, 각 불릿 필수 |
| 공통 규칙 | 같은 Git 문맥 입력, 한국어, 실제 변경만 설명 | 〃 |
| 테스트 관련 | 수행 사실을 지어내지 않도록 요청만 함(검사 없음) | 테스트 수행·통과 주장을 거부, How to Test는 권장 명령으로 교체 |

- 두 명령의 실제 결과는 [실행 및 출력 예시](#실행-및-출력-예시)에 있습니다.
- How to Test 후처리가 모의 응답의 `All tests passed`를 권장 명령으로 바꾸는 것은 [`test_pr_validation_and_testing_claim_replacement`](tests/test_drafts.py)로 검증했습니다.
- PR의 테스트 주장 거부는 Title·Why·What에 쓰인 대표적인 표현을 대상으로 합니다.
- 실제 응답 원문을 저장하지 않아 프롬프트 변경 전후의 품질 비교나 저장소별 컨벤션 적용은 증빙하지 않습니다.

### 실제 리포지토리에 적용하여 PR 1건 완성하기

- **실습·결과**: 2026-11-25 교육장 Mac의 연습용 복제본에서 [실습](#실습-readme-한-줄-변경)과 같은 README 한 줄 변경으로 커밋·PR 초안을 각각 실제 API 1회로 생성했습니다([실습 원문][ev1]).
- **검토**: 제목·본문이 변경과 맞는지, Why·What이 목적과 내용을 설명하는지 확인했습니다. How to Test는 권장 명령이며, 실제 테스트 기록은 따로 남겨야 합니다.
- **미완료**: 그 초안으로 커밋·PR 등록·병합한 기록은 없습니다. 실제 PR 적용 보너스 증빙은 미완료입니다.

---

## 개선 방향 및 관련 자료

### 현재 구현의 한계 (미충족·부분)

| 항목 | 상태 | 내용 |
| --- | --- | --- |
| 커밋 본문 형식 | **미충족** | 요구된 본문 형식(파일 1~3개 또는 핵심 변경 1~2개를 불릿으로)을 요청하지도 검증하지도 않습니다. |
| 커밋 제목 50자 권장 | 부분 | 프롬프트에서 권장만 하고 검증은 8~72자입니다. |
| 프로젝트 루트 실행 | 부분 | Git 저장소 안인지만 확인합니다. 하위 폴더에서도 실행됩니다. |
| 검증 실패 시 재생성·후처리 | 부분 | 재생성하지 않습니다. 후처리는 PR How to Test 교체뿐입니다. |
| temperature·max_tokens 출력 비교 | **미실시** | 요청 JSON 반영만 모의 테스트로 확인했습니다. |
| 공급자의 선택 파라미터 지원 | 미확인 | 코디세이 `gpt-5-mini`의 지원 여부를 확인하지 않았습니다. |
| 출력 절단 감지 | 미구현 | `finish_reason`을 읽지 않습니다. |
| AI 초안을 실제 커밋·PR에 적용 | 기록 없음 | 초안 생성까지만 실제로 확인했습니다. |

### 향후 개선 방향 (현재 미구현)

> 이 절의 기능은 **현재 프로그램에 없습니다.** 팀 프로젝트에 적용할 때 우선 고려할 개선안이며, 순서는 우선순위입니다.

1. **전송 전 마스킹된 문맥 미리보기와 사용자 확인**
   - 현재: 가린 문맥을 보여 주지 않고 바로 전송합니다.
   - 개선: 승인했을 때만 요청하면 정규식이 놓친 비밀을 사람이 발견할 수 있고, 승인하지 않으면 요청은 0회입니다.
2. **커밋과 PR의 수집 범위 구분**
   - 현재: 두 명령이 같은 범위(staged·unstaged diff와 미추적 파일 이름)를 읽습니다. 그래서 커밋 초안에 커밋되지 않을 unstaged 변경이 들어가고, 이미 커밋한 변경은 PR 초안에서 빠집니다(작업 트리가 깨끗하면 `변경 사항이 없습니다.`).
   - 개선: `commit`은 staged 변경만, `pr`은 기준 브랜치와 비교한 커밋 범위를 읽게 합니다.
3. **변경 목적(Why) 입력**
   - 개선: 실행할 때 목적을 한 줄 입력받아 프롬프트에 넣으면 PR의 Why가 추측이 아니라 작성자의 설명에 근거합니다.
4. **프로젝트별 커밋·PR 템플릿 설정**
   - 현재: 규칙이 `prompts.py`와 `validators.py`에 고정돼 있습니다.
   - 개선: 저장소마다 설정 파일로 정하고, 프롬프트와 검증이 같은 설정을 읽게 합니다.

### 동료평가 및 관련 자료

**공식 평가문항 대응**

2026-12-10에 확보한 공식 평가문항의 문항별 시연 방법과 근거는 [동료평가 안내서 §0](docs/peer-review.md#0-공식-평가문항별-확인-안내)에 있습니다.

- 항목 1 실행 및 기능 검증 (7개)
- 항목 2 코드 구조와 설계 이유 (4개)
- 항목 3 AI 파라미터 및 프롬프트 (4개)
- 항목 4 검토·보안·실무 활용 (3개)
- 항목 5 보너스

이 저장소의 문서는 근거를 제시할 뿐 평가 통과나 보너스 획득을 판정하지 않습니다.

**미션 학습 목표와 구현 대응** (기존 학습·요구사항 정리 문서 기준)

| 학습 목표 | 구현·실습 근거 |
| --- | --- |
| REST API 호출 및 응답·오류 처리 | HTTPS POST·JSON·Bearer, 실제 정상 생성과 HTTP 400 (실습 4·5단계) |
| AI 모델 및 생성 파라미터 이해 | 실제 모델 사용, 옵션 반영은 모의 검증, 출력 비교 미실시 |
| Git–Python 연동 자동화 | subprocess로 status/diff 수집, 변경 없으면 API 0회 (실습 1·3단계) |
| 변경 맥락에 따른 프롬프트 설계 | Git 문맥과 commit/pr 시스템 프롬프트 결합 (실습 4·5단계, 상세 가이드 5·6단계) |
| 출력 검증 및 후처리 | 제목·PR 섹션·불릿 검사, PR 테스트 수행·통과 주장 거부와 How to Test 교체, 사람의 판단 (PR 초안 검토 표) |

**자료**

- [동료평가 안내서](docs/peer-review.md): 문항별 시연, 요구사항별 근거, 예외와 제한사항
- [실습 상세 가이드](docs/practice-lab.md): 실습의 운영체제별 명령, 확인 스크립트, Python 실험 코드, 테스트 실행 기록
- [QA 보고서](reports/QA.md) · [요구사항 대조](reports/requirements.md) · [단계별 학습 목차](docs/learning/INDEX.md)
- [미션 스토리][story] · [개념지도][concepts] · [교육장 Mac 실습 기록 1][ev1] · [실습 기록 2][ev2]

README의 목차 및 설명 구성은 동료의 [wasw2123/cds-b3-2](https://github.com/wasw2123/cds-b3-2) README를 작성자 허락 아래 참고했습니다. 프로그램 구현과 실습 결과는 본 저장소 자료에 근거하여 독립적으로 정리했습니다.

[story]: https://hyun02063185-ax-beginner.github.io/codyssey-mission-tech-glossary/#/missions/main-M06/story
[concepts]: https://hyun02063185-ax-beginner.github.io/codyssey-mission-tech-glossary/#/missions/main-M06/story/concepts
[ev1]: https://github.com/hyun02063185-AX-beginner/codyssey-mission-tech-glossary/blob/9620db0417f175d78ea6523942c077ac3aeb525d/content/mission-stories/main-m06/assets/evidence/lab-v0.3-owner-2026-11-25.txt
[ev2]: https://github.com/hyun02063185-AX-beginner/codyssey-mission-tech-glossary/blob/9620db0417f175d78ea6523942c077ac3aeb525d/content/mission-stories/main-m06/assets/evidence/lab-v0.3-r1-owner-2026-11-25.txt
[mt]: https://github.com/hyun02063185-AX-beginner/codyssey-mission-tech-glossary/blob/9620db0417f175d78ea6523942c077ac3aeb525d/content/mission-stories/main-m06/assets/evidence/max-tokens-v0.5-claude-2026-11-28.json
