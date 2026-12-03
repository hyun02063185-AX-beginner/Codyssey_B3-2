# B3-2 동료평가 안내서

> 작성 2026-12-03 · 기준 소스 `be21c49`(main) · 이 문서는 프로그램을 바꾸지 않고, 이미 있는 구현과 실행 기록을 평가자가 빠르게 확인하도록 모은 것입니다.

## 읽는 법: 근거 표시

이 문서의 모든 결과에는 출처를 붙였습니다. **실제 API 결과와 모의 테스트를 섞지 않습니다.**

| 표시 | 뜻 | AI API 호출 |
| --- | --- | --- |
| **실제 · 2026-10-20 사용자** | Windows PowerShell에서 사용자가 코디세이 API로 실행한 결과(요약만 제공됨) | 2회 |
| **실제 · 2026-11-25 Owner** | macOS 교육장 공용 PC(Python 3.9.6)에서 Owner가 실행한 결과. 원문: [lab-v0.3-owner][ev1], [lab-v0.3-r1-owner][ev2] | 기록된 성공 3회 + HTTP 400 오류 |
| **재현 · 2026-12-03** | 이 문서를 쓰며 임시 복사본에서 다시 실행한 결과. API 주소는 `https://127.0.0.1:9/`(로컬, 아무것도 받지 않음)로 두어 유료 API에 닿지 않게 함 | **0회** |
| **모의** | `unittest`가 `urlopen`을 가짜 응답으로 바꿔 검증한 결과. 네트워크 없음 | **0회** |
| **소스** | `be21c49` 코드를 읽어 확인한 동작 | 해당 없음 |
| **미확인** | 근거가 없음. 추정으로 채우지 않음 | — |

## 1. 미션 목적

현재 Git 저장소의 변경을 읽어 **커밋 메시지**와 **Pull Request(PR) 제목·본문**의 **검토용 초안**을 외부 AI API로 만드는 Python CLI입니다.

- 공식 학습 목표(5개, 원문은 아래 §5 출처 참고)
  1. REST API 요청을 구성하고, 응답에서 결과를 꺼내며, 네트워크·인증·응답 오류에 대응한다.
  2. `model`·`temperature`·`max_tokens` 같은 파라미터가 요청과 결과 품질에 주는 영향을 설명한다.
  3. Git 명령의 실행 결과가 Python 프로그램의 입력이 되는 자동화 흐름을 만든다.
  4. 커밋·PR 양식과 변경 맥락을 반영해 프롬프트를 구성한다.
  5. 결과 글의 길이·양식·표현을 프로그램이 검증하고, 마지막 판단은 사람이 한다.
- 프로그램은 **초안만 출력**합니다. 커밋·push·PR 등록을 자동 실행하지 않습니다(**소스**: `main.py`).

학습자료: [미션 스토리][story] · [개념지도][concepts] · 저장소 안 [학습 목차](learning/INDEX.md)

## 2. 프로그램 실행 방법

필요: Python과 Git. 외부 패키지 설치는 없습니다. README는 Python 3.10 이상을 안내하지만, macOS의 **Python 3.9.6**에서도 실행됐습니다(**실제 · 2026-11-25 Owner**, **재현 · 2026-12-03** 테스트 14개 통과). 3.10 자체에서의 실행 기록은 없습니다.

키 없이 할 수 있는 것(API 0회):

```sh
cd Codyssey_B3-2
python3 main.py --help
python3 -m unittest discover -s tests -v     # Windows: python
```

실제 초안 생성(명령 1번에 API 1회, 재시도 없음):

```sh
export CODYSSEY_API_KEY='발급받은 키'        # 현재 터미널에만. 기록·커밋 금지
export CODYSSEY_API_URL='https://copa.codyssey.kr/v1/chat/completions'
export CODYSSEY_MODEL='gpt-5-mini'
python3 main.py commit
python3 main.py pr
```

Windows PowerShell은 `$env:CODYSSEY_API_KEY = "..."` 형식입니다([README](../README.md#시작하기)). URL·모델은 2026-10-20과 2026-11-25에 실제로 성공한 값이며, 이후 바뀔 수 있습니다. 키를 명령 인수로 넘기지 마세요(터미널 기록에 남습니다).

## 3. commit 및 pr 생성 시연

### 3.1 실제 생성 결과 (실제 · 2026-11-25 Owner)

연습 저장소의 `README.md` 끝에 빈 줄과 `실습 메모: AI가 작성한 초안은 사람이 검토한다.`를 추가한 상태(커밋·push 없음)에서 실행했습니다. 출력은 [원문 기록][ev1]을 그대로 옮겼습니다.

```text
$ python3 main.py commit
=== 검토용 초안: COMMIT ===
README에 실습 메모 문장 추가

README.md 마지막에 "실습 메모: AI가 작성한 초안은 사람이 검토한다." 문장을 새 줄로 추가함.
=== 끝: 내용을 확인한 뒤 사용하세요 ===
AI API 요청 횟수: 1
```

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

볼 점:

- 초안은 `=== 검토용 초안 ===` / `=== 끝 ===` 사이에만 나오고, 요청 횟수는 별도 통로(stderr)로 나옵니다. Owner는 `> stdout 2> stderr`로 두 통로가 실제로 나뉘는 것을 따로 확인했습니다(별도 1회 호출).
- PR의 How to Test는 모델이 쓴 문장이 아니라 프로그램이 **실행 권장 명령으로 바꾼 것**입니다(**소스**: `validators.validate_pr`). 테스트를 했다는 주장을 지어내지 못하게 하려는 장치입니다.
- 두 호출의 원본 API 응답 JSON은 기록되지 않았습니다. 생성된 초안으로 실제 커밋을 만든 기록도 없습니다.

2026-10-20에도 Windows에서 `commit`·`pr`이 각 1회 성공했습니다(**실제 · 2026-10-20 사용자**, 제목만 제공: `학습 문서에 실습 메모 추가: AI 생성 커밋 메시지 검토 필요`, `docs(learning): AI 생성 커밋 메시지 검토 안내 추가`). 자세한 내용은 [QA 보고서](../reports/QA.md)에 있습니다.

### 3.2 평가자가 직접 해 보기

- **키가 없을 때:** 아래 §6의 표처럼 키 없이도 변경 없음·키 없음·위험 파일 차단 등을 확인할 수 있습니다(API 0회). 전체 흐름의 형식은 `python3 -m unittest discover -s tests -v`의 `test_cli`가 모의 응답으로 확인합니다.
- **키가 있을 때:** 연습용 복사본에서 파일 한 줄을 고친 뒤 `commit`과 `pr`을 각각 한 번 실행합니다(API 2회, 비용이 생길 수 있음). 자기 제출 저장소나 비밀 파일이 있는 폴더에서는 하지 마세요.

## 4. Git·Python·AI API 연동 구조

```text
사용자: python3 main.py commit|pr
  │
  ├─ ① Git 수집 (ai_gitgen/git_collector.py)
  │     subprocess.run(["git", ...], shell 없음, capture_output=True)
  │     rev-parse → branch --show-current → status --short → status --porcelain=v1 -z
  │     → diff → diff --cached          (미추적 파일은 이름만, 내용은 읽지 않음)
  │     변경 없음 → "변경 사항이 없습니다." 종료 코드 0, API 0회
  │
  ├─ ② 전송 전 정리 (ai_gitgen/security.py)
  │     위험 경로(.env, *.pem, id_rsa …) 차단 → 여섯 칸 문맥 조립
  │     → 개인키·이메일·Bearer·자격증명 할당값·알려진 토큰 가림 → 16,000자 초과 차단
  │
  ├─ ③ AI API 요청 (ai_gitgen/ai_client.py, 표준 라이브러리 urllib)
  │     HTTPS POST, Authorization: Bearer <환경변수 키>, JSON {model, messages[system,user]}
  │     temperature·max_tokens는 지정할 때만 포함 / timeout 30초 / 재시도 없음
  │     응답 choices[0].message.content 추출
  │
  ├─ ④ 결과 검증 (ai_gitgen/validators.py)
  │     commit: 제목 8~72자, 무의미한 제목·코드 블록 거부
  │     pr: Title + ## Why/What/How to Test, 제목 8~80자, 섹션마다 불릿, 테스트 수행 주장 거부
  │
  └─ ⑤ 출력 (main.py)
        stdout: 검토용 초안 구획 / stderr: 오류와 "AI API 요청 횟수: N"
        종료 코드: 성공·변경 없음 0, 오류 1
```

프롬프트는 `ai_gitgen/prompts.py`의 `COMMIT_SYSTEM`(한국어 커밋, 제목 72자 이하·50자 권장, 보이는 변경만 설명)과 `PR_SYSTEM`(정확한 Title/Why/What/How to Test 배치, 테스트 완료를 지어내지 말 것)입니다. 개념 사이의 관계는 [개념지도][concepts]에서 볼 수 있습니다.

## 5. 요구사항별 구현 및 검증 근거

**요구사항 출처의 한계:** 코디세이 플랫폼의 **공식 평가 원문과 평가 기준은 확보하지 못했습니다(미확인).** 아래 목록은 Owner가 2026-11-28 작업 지시서에 옮겨 적은 "공식 과제 목표"와 "공식 기능 요구사항"을 정리한 [B3-2 미션 스토리 설계 v0.4 §1·§2][design04]를 기준으로 했습니다. 원문과 글자 단위로 일치하는지는 확인할 수 없습니다. 최초 구현 때의 대조는 [requirements.md](../reports/requirements.md)(사용자 제공 통합 지시서 기준)에 있습니다.

판정: **충족** · **부분**(일부만) · **차이**(구현이 요구와 다름) · **미확인**.

| 묶음 | 요구사항 | 구현 (`be21c49`) | 판정 | 근거 |
| --- | --- | --- | --- | --- |
| Git 수집 | Git 프로젝트 루트에서 실행 | 저장소 안인지만 확인. 하위 폴더에서도 실행됨 | **차이** | 소스 `collect_changes` |
| | status·변경 파일 목록 | `status --short`, `--porcelain=v1 -z` | 충족 | 모의 `test_git_collector`, 실제 11-25 문맥 535자 |
| | diff·변경 내용 | `diff`(unstaged), `diff --cached`(staged) | 충족 | 모의, 실제 11-25 add 전후 관찰 |
| | 변경 없으면 안내 후 종료 | 안내, 종료 0, API 0회 | 충족 | 실제 11-25, 재현 12-03 D1, 모의 |
| AI API | 키를 환경변수로 | `CODYSSEY_API_KEY`만 읽고 출력하지 않음 | 충족 | 소스, 모의 |
| | 실제 API 호출·초안 출력 | commit·pr 실제 성공 | 충족 | 실제 10-20(2회), 실제 11-25(3회) |
| | 네트워크·인증 등 오류 대응 | 401/403, 기타 HTTP, 네트워크·시간 초과, JSON 아님, 빈 content 구분. 모두 종료 1 | 충족 | 모의 `test_ai_client`(401·네트워크·빈 content), 실제 11-25 HTTP 400, 나머지는 소스 |
| | model·temperature·max_tokens 옵션과 기본값 | 세 옵션 있음. model은 환경변수 필요(고정 기본값 없음), 두 선택값은 미지정 시 요청에서 생략 | **부분** | 소스, 모의 `test_no_optional_parameters_by_default` |
| | 공급자의 선택 파라미터 지원 | 코디세이 `gpt-5-mini`의 temperature·max_tokens 지원 | **미확인** | 유료 확인 요청을 하지 않음 |
| 커밋 | `commit` 명령, 변경 기반 요약 | 프롬프트가 보이는 변경만 설명하게 함 | 충족(의미 정확성은 사람 확인) | 실제 11-25 초안 |
| | 제목 한 줄 필수, 본문 선택 | 첫 줄 검사, 본문 선택 | 충족 | 모의 `test_commit_validation` |
| | 본문이 있으면 파일 1~3개 또는 핵심 변경 1~2개 불릿 | 프롬프트·검증 모두 없음 | **차이** | 소스 |
| | 제목 50자 권장, 최대 72자 | 72자 초과·8자 미만 거부. 50자는 프롬프트 권장만 | **부분** | 소스, 모의 |
| PR | `pr` 명령, 제목 최대 80자 | 80자 초과·8자 미만 거부 | 충족 | 모의 `test_pr_validation…` |
| | Why/What/How to Test, 섹션별 불릿 | 정규식과 불릿 검사 | 충족 | 모의, 실제 11-25 초안 |
| 검증 | 검증 실패 시 재생성 또는 후처리 | 후처리는 PR How to Test 교체만. 실패하면 재생성 없이 종료 1 | **부분** | 소스 |
| | 출력 구획과 사용자 검토 | `=== 검토용 초안 ===` / `=== 끝 ===` | 충족 | 실제 11-25 |
| 저장소·문서 | GitHub push | 원격 main 반영 | 충족 | `git log`, [QA](../reports/QA.md) |
| | README 실행법·키 설정·예시·출력 예시 | 있음 | 충족 | [README](../README.md) |
| | 민감정보 보호 또는 비용 안내 | 안전 모드·가림·16,000자 제한, README 비용 안내 | 충족(완전성은 보장 불가) | 모의 `test_drafts`, 재현 12-03 D5 |
| (지시서) | 실제 AI 초안을 실제 커밋에 적용 | 적용 기록 없음 | **미확인** | — |

공식 학습 목표와 이 표의 연결: ①은 AI API 행, ②는 파라미터 두 행, ③은 Git 수집 행, ④는 커밋·PR 행과 §4의 프롬프트, ⑤는 검증 행에 해당합니다.

## 6. 오류 처리 및 보안 검증

### 6.1 API를 부르기 전에 멈추는 경우 (재현 · 2026-12-03, macOS Python 3.9.6)

임시 복사본에서 실행했습니다. 코디세이 키는 설정하지 않았고, 키가 필요한 경우에는 가짜 문자열을 썼으며, API 주소는 로컬(`https://127.0.0.1:9/`)로 두었습니다. 모든 경우 **API 요청 0회**입니다.

| ID | 상황 | 출력(stderr) | 종료 코드 |
| --- | --- | --- | --- |
| D1 | 변경 없음 | stdout `변경 사항이 없습니다.` · stderr `AI API 요청 횟수: 0` | 0 |
| D2 | 저장소 밖에서 실행 | `오류: fatal: … 깃 저장소가 아닙니다: .git` (Git의 메시지, 언어 설정에 따라 다름) | 1 |
| D3 | 변경 있음, 키 없음 | `오류: 모델과 CODYSSEY_API_KEY가 필요합니다.` | 1 |
| D4 | `--temperature 3` | `오류: temperature는 0~2 범위여야 합니다.` | 1 |
| D5 | `.env`를 스테이징 | `오류: 비밀 파일로 보이는 경로가 변경 목록에 있어 전송을 중단했습니다.` | 1 |
| D6 | `--api-url http://…` | `오류: API URL은 사용자 정보와 쿼리가 없는 HTTPS 주소여야 합니다.` | 1 |

D1을 파이프나 파일로 받으면 stderr 줄이 stdout 줄보다 먼저 찍힐 수 있습니다(위 재현이 그 경우). 두 통로가 따로 버퍼링되기 때문이며, 내용은 같습니다.

### 6.2 API 응답 오류

- **실제 · 2026-11-25 Owner:** 처음 입력한 키로 `python3 main.py commit` → `오류: AI API 응답 오류 (HTTP 400).` / `AI API 요청 횟수: 1`. Python 직접 요청과 curl 최소 요청도 HTML 오류 페이지(HTTP 400)를 받았고, 키를 다시 입력하자 HTTP 200 JSON 응답으로 바뀌었습니다. **첫 400의 정확한 원인은 미확인**입니다(잘못 입력된 키일 가능성이 높지만 확정하지 않음).
- **모의:** 401(인증 또는 권한 오류), 네트워크 실패, `choices`가 빈 응답을 `test_ai_client`가 검증합니다. JSON이 아닌 응답과 시간 초과는 테스트가 없고 **소스**로만 확인했습니다. 실제 서비스 장애 상황은 일부러 만들지 않았습니다.
- 어떤 오류든 **재시도하지 않습니다.** 요청 횟수는 오류 때도 stderr에 표시됩니다.

### 6.3 보안

| 항목 | 동작 | 근거 |
| --- | --- | --- |
| 키 보관 | 환경변수에서만 읽음. 출력·저장하지 않음. 요청 본문이 아니라 `Authorization` 헤더에만 넣음 | 소스, 모의 `test_request_shape_and_response` |
| 셸 주입 방지 | Git 실행은 인수 목록, 셸 미사용 | 소스 `_git` |
| 전송 최소화 | 미추적 파일은 이름만, 16,000자 초과 시 전송 안 함 | 소스(16,000자 한도는 자동 테스트 없음) |
| 위험 경로 차단 | `.env`, `id_rsa`, `id_ed25519`, `*.pem`·`*.key`·`*.p12`·`*.pfx` | 모의 `test_sensitive_file_block`, 재현 D5 |
| 가림 | 개인키 블록, 이메일, `Bearer` 토큰, `api_key`·`secret`·`password` 등 할당값, `sk-`·`ghp_`·`github_pat_`·`AKIA` 토큰. 끝이 없는 개인키 블록은 전송 중단 | 모의 `test_safe_context`, `test_unclosed_private_key_block_and_known_token` |
| HTTPS 강제 | HTTP·사용자 정보·쿼리가 있는 URL 거부 | 소스, 재현 D6 |
| `--unsafe` | 필터 전체 해제(명시적으로 켤 때만) | 소스, 모의 `test_safe_context`(필터 함수의 `safe=False`만. CLI 옵션 자체는 테스트 없음) |
| 저장소 위생 | `.env`는 `.gitignore`에 있음. 이 문서 작성 중 저장소 전체에서 키 형식 문자열을 검색해 실제 키가 없음을 확인 | 재현 12-03 |

자동 필터는 알려진 형식만 잡습니다. **모든 비밀을 막는다는 보장은 없으므로** 외부로 보내기 전에 `git diff`와 `git diff --cached`를 사람이 확인해야 합니다.

## 7. 평가자가 확인할 핵심 질문

| 질문 | 확인할 곳 |
| --- | --- |
| Git 실행 결과가 어떻게 Python 문자열이 되어 AI 요청에 들어가는가? | §4 ①·②, `git_collector.py`, `security.prepare_context` |
| `git diff`와 `git diff --cached`는 무엇이 다르고, 프로그램은 왜 둘 다 읽는가? | `git_collector.py`, [학습 01](learning/01-git-basics-and-diff.md), 실제 11-25 add 전후 표([원문][ev1]) |
| 변경이 없을 때 API를 부르지 않는다는 것을 어떻게 확인하는가? | 재현 D1, 모의 `test_no_changes_avoids_api` |
| API 키는 어디에서 읽고, 어디에 실리며, 어디에도 출력되지 않는가? | `ai_client.py`, `main.py`, §6.3 |
| 401·400·네트워크 오류·이상한 응답은 각각 어떻게 구분되는가? 재시도는 왜 없는가? | `ai_client.generate`, §6.2 |
| `temperature`·`max_tokens`를 지정하지 않으면 요청 JSON은 어떻게 되는가? 코디세이가 지원하는가? | 모의 `test_no_optional_parameters_by_default`, §5(지원은 미확인) |
| PR의 How to Test를 왜 프로그램이 바꾸는가? | `validators.validate_pr`, §3.1 |
| 검증에 실패하면 어떻게 되는가? 다시 생성하는가? | §5 "검증" 행(재생성 없음, 종료 1) |
| 결과가 모의 테스트인지 실제 API인지 어떻게 구분했는가? | 이 문서 맨 위 근거 표시, [QA 보고서](../reports/QA.md) |
| 사람이 마지막에 판단해야 하는 이유는 무엇인가? | §5 커밋 "의미 정확성", §6.3 마지막 문단, [학습 05](learning/05-validation-and-security.md) |

## 8. 알려진 제한사항

1. 코디세이 **공식 평가 원문·평가 기준 미확보**. 요구사항 대조는 Owner가 옮겨 적은 목표·요구사항과 사용자 제공 지시서 기준입니다.
2. 프로젝트 **루트 검사 없음**. 하위 폴더에서도 실행되며, 이때 `Status:`는 현재 폴더 기준 경로, `Changed files:`는 루트 기준 경로라 섞여 보일 수 있습니다.
3. 커밋 **본문 형식 규칙**(파일 1~3개 또는 핵심 변경 1~2개 불릿) 미구현, 제목 **50자 권장**은 검사하지 않음.
4. 검증 실패 시 **재생성 없음**(요청 1회 원칙). 후처리는 PR How to Test 교체뿐입니다.
5. `temperature`·`max_tokens`의 **코디세이 지원 여부 미확인**. 프로그램의 범위(0~2, 1~8192)는 프로그램이 정한 것입니다.
6. 안전 모드는 **알려진 형식만** 가립니다. 실제 전송 문맥에 비밀이 남지 않았다는 보장은 없습니다.
7. 2026-11-25 첫 **HTTP 400의 원인 미확인**. 실제 401·네트워크 장애는 모의로만 검증했습니다.
8. README는 **Python 3.10 이상**을 안내하지만 실제 실행은 Windows 3.14.6과 macOS 3.9.6에서 확인됐고, 3.10 자체에서는 실행 기록이 없습니다.
9. **실제 AI 초안을 실제 커밋에 쓴 기록 없음.** 원본 API 응답 JSON(초안 생성 때)도 기록되지 않았습니다.
10. 학습자료 웹 페이지는 배포된 번들에 두 경로가 들어 있는 것까지만 확인했고, 화면 표시는 이 문서 작성 중 확인하지 않았습니다.

[story]: https://hyun02063185-ax-beginner.github.io/codyssey-mission-tech-glossary/#/missions/main-M06/story
[concepts]: https://hyun02063185-ax-beginner.github.io/codyssey-mission-tech-glossary/#/missions/main-M06/story/concepts
[ev1]: https://github.com/hyun02063185-AX-beginner/codyssey-mission-tech-glossary/blob/9620db0417f175d78ea6523942c077ac3aeb525d/content/mission-stories/main-m06/assets/evidence/lab-v0.3-owner-2026-11-25.txt
[ev2]: https://github.com/hyun02063185-AX-beginner/codyssey-mission-tech-glossary/blob/9620db0417f175d78ea6523942c077ac3aeb525d/content/mission-stories/main-m06/assets/evidence/lab-v0.3-r1-owner-2026-11-25.txt
[design04]: https://github.com/hyun02063185-AX-beginner/codyssey-mission-tech-glossary/blob/9620db0417f175d78ea6523942c077ac3aeb525d/content/mission-stories/main-m06/design-v0.4.md
