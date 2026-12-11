# B3-2 동료평가 안내서

> 작성 2026-12-03 · 보강 2026-12-10(§0 공식 평가문항별 확인 안내 추가) · 기준 소스 `be21c49`(Python 소스는 `ea81ed9`까지 바뀌지 않음) · 이 문서는 프로그램을 바꾸지 않고, 이미 있는 구현과 실행 기록을 평가자가 빠르게 확인하도록 모은 것입니다.

## 읽는 법: 근거 표시

이 문서의 모든 결과에는 출처를 붙였습니다. **실제 API 결과와 모의 테스트를 섞지 않습니다.**

| 표시 | 뜻 | AI API 호출 |
| --- | --- | --- |
| **실제 · 2026-10-20 사용자** | Windows PowerShell에서 사용자가 코디세이 API로 실행한 결과(요약만 제공됨) | 2회 |
| **실제 · 2026-11-25 Owner** | macOS 교육장 공용 PC(Python 3.9.6)에서 Owner가 실행한 결과. 원문: [lab-v0.3-owner][ev1], [lab-v0.3-r1-owner][ev2] | 기록된 성공 3회 + HTTP 400 오류 |
| **재현 · 2026-12-03** | 이 문서를 쓰며 임시 복사본에서 다시 실행한 결과. API 주소는 `https://127.0.0.1:9/`(로컬, 아무것도 받지 않음)로 두어 유료 API에 닿지 않게 함 | **0회** |
| **재현 · 2026-12-10** | 문서 보강 작성자가 macOS Python 3.12.13에서 실행한 세 가지. ① 자동 테스트 14개(`urlopen` 모의) ② `security.py` 정규식 상수만 가짜 값으로 직접 실행 ③ 임시 clone에서 키 없이 CLI 실행(변경 없음, 키 없음, 주소·모델 없음, 잘못된 명령). 별도 로그 파일은 없고 결과는 이 문서에 옮겨 적음 | **0회** |
| **모의** | `unittest`가 `urlopen`을 가짜 응답으로 바꿔 검증한 결과. 네트워크 없음 | **0회** |
| **소스** | `be21c49` 코드를 읽어 확인한 동작 | 해당 없음 |
| **미확인** | 근거가 없음. 추정으로 채우지 않음 | — |

## 0. 공식 평가문항별 확인 안내

2026-12-10에 확보한 B3-2 공식 평가문항(항목 1~4의 18개 문항과 항목 5 보너스)을 문항 순서대로 정리했습니다. 문항 문구는 Owner가 작업지시서에 정리한 표현을 따릅니다. 이 문서는 문항마다 **시연 방법과 근거만** 제시합니다. 평가 통과나 보너스 획득 여부는 판단하지 않습니다.

- 실제 API를 쓰는 시연은 명령 1회에 요청 1회가 발생하며 비용이 생길 수 있습니다. 반드시 연습용 복제본에서 하세요.
- 키 없이 할 수 있는 시연은 "키 없이"로 표시했습니다.

### 항목 1 — 실행 및 기능 검증

**1-1. 프로젝트 루트에서 커밋 메시지 생성 및 출력**

- 시연(키 필요, 요청 1회): 연습용 복제본의 루트에서 민감정보가 없는 파일 한 줄을 고친 뒤 `python3 main.py commit`을 실행합니다.
- 근거:
  - **실제 · 2026-11-25 Owner**: 새로 clone한 저장소에서 `python3 main.py`로 실행했습니다. 즉 `main.py`가 있는 루트에서 실행한 것입니다. 출력은 §3.1에 있습니다.
  - **실제 · 2026-10-20 사용자**: Windows에서 실행했습니다.
  - **모의** `test_cli.test_commit_one_request_and_safe_context`: 요청 1회, 초안 출력, 이메일 가림을 확인합니다.
- 주의: 프로그램은 루트인지 검사하지 않습니다. 하위 폴더에서도 실행됩니다(§8의 2).

**1-2. PR 제목과 본문 초안 생성 및 출력**

- 시연(키 필요, 요청 1회): 1-1과 같은 변경 상태에서 `python3 main.py pr`을 실행합니다.
- 근거:
  - **실제 · 2026-11-25 Owner**: §3.1의 PR 출력. Title, Why, What, How to Test가 모두 나왔습니다.
  - **모의** `test_cli.test_pr_structure_and_missing_key`

**1-3. API Key 미설정 시 오류 출력 및 종료**

- 시연(키 없이, 요청 0회): 변경이 있는 연습 저장소에서 실행합니다. 가짜 모델 이름과 로컬 주소를 넣으므로 외부 서비스에 닿지 않습니다.

  ```sh
  env -u CODYSSEY_API_KEY CODYSSEY_API_URL=https://127.0.0.1:9/ CODYSSEY_MODEL=test-model python3 main.py commit; echo "exit=$?"
  ```

  출력(**재현 · 2026-12-10**, 임시 clone):

  ```text
  오류: 모델과 CODYSSEY_API_KEY가 필요합니다.
  AI API 요청 횟수: 0
  exit=1
  ```

- 주소나 모델까지 비어 있으면 그 검사가 먼저 실행됩니다. 이때는 `오류: 확인된 API 주소와 모델이 필요합니다. --api-url, --model 또는 환경변수를 설정하세요.`가 나오고 종료 코드는 1입니다(**소스** `main.py`).
- 근거:
  - **재현 · 2026-12-10**: 위 출력. 주소·모델을 비운 경우도 같은 방식으로 실행해 위 메시지와 종료 코드 1을 확인했습니다.
  - **재현 · 2026-12-03** D3(§6.1)
  - **모의** `test_pr_structure_and_missing_key`: 키가 빈 문자열이면 종료 1, 요청 0회.

**1-4. Git 변경 사항이 없을 때 안내 출력**

- 시연(키 없이, 요청 0회): 깨끗한 clone에서 `python3 main.py commit; echo "exit=$?"`를 실행합니다. 변경 여부를 키 확인보다 먼저 검사하므로 키가 필요 없습니다.
- 예상 출력: `변경 사항이 없습니다.`, `AI API 요청 횟수: 0`, `exit=0`
- 근거:
  - **실제 · 2026-11-25 Owner** Lab 02([원문][ev1])
  - **재현 · 2026-12-03** D1, **재현 · 2026-12-10**(키 없는 터미널에서 같은 결과)
  - **모의** `test_cli.test_no_changes_avoids_api`

**1-5. PR Why/What/How to Test 구조 및 섹션별 불릿**

- 시연:
  - 1-2의 출력에서 확인합니다.
  - 키 없이 하려면 `python3 -m unittest tests.test_drafts -v`를 실행합니다.
- 근거:
  - **소스** `validators.validate_pr`: 정규식으로 `Title:`과 세 섹션이 순서대로 있는지 확인하고, 섹션마다 `-` 뒤에 공백과 내용이 있는 줄(정규식 `^-\s+\S`)이 하나 이상 있는지 검사합니다.
  - **모의** `test_pr_validation_and_testing_claim_replacement`: 섹션 이름이 바뀐 경우, 불릿이 빠진 경우, 제목이 81자인 경우를 거부합니다.
  - **실제 · 2026-11-25**: 세 섹션 모두 불릿 1개 이상이었습니다.

**1-6. temperature 또는 max-tokens 변경에 따른 출력 차이 재현**

- 상태: **실제 API로 출력 차이를 비교한 기록은 없습니다(미실시).** 유료 호출을 추가하지 않았습니다.
- 확인된 것:
  - 지정한 값이 요청 JSON에 들어갑니다(**모의** `test_ai_client.test_request_shape_and_response`, 0.2와 250).
  - 지정하지 않으면 요청 JSON에서 빠집니다(**모의** `test_no_optional_parameters_by_default`).
  - 허용 범위를 벗어난 값은 요청 전에 거부합니다. temperature는 **재현 · 2026-12-03** D4, max_tokens는 **소스** `ai_client.py`로 확인했습니다.
  - 응답이 짧게 잘리면 PR 검증에서 거부되는 동작은 교육용 시뮬레이션 [max_tokens 기록][mt]으로 확인했습니다. 이 기록은 모의 응답을 썼고, 공백으로 나눈 글 조각을 토큰 대신 세었으므로 실제 토큰 수가 아닙니다.
- 시연 방법(키 필요, 요청 4회, 비용 발생 가능): 같은 변경 상태에서 다음을 실행합니다. 출력 파일은 반드시 **저장소 밖**에 저장하세요. 저장소 안에 만들면 셸이 실행 전에 파일을 만들고, 그 이름이 미추적 파일로 Git 문맥에 들어가 실행마다 입력이 달라집니다(**소스** `git_collector.py`).

  ```sh
  OUT=$(mktemp -d)
  python3 main.py pr --temperature 0   > "$OUT/t0-a.txt";  echo "exit=$?"
  python3 main.py pr --temperature 0   > "$OUT/t0-b.txt";  echo "exit=$?"
  python3 main.py pr --temperature 1.2 > "$OUT/t12.txt";   echo "exit=$?"
  python3 main.py pr --max-tokens 50   > "$OUT/mt50.txt";  echo "exit=$?"
  ```

  - 각 실행의 종료 코드와 stderr의 요청 횟수를 먼저 확인합니다. 종료 코드 0으로 끝난 초안끼리만 비교하세요. 예를 들어 세 실행이 모두 0이었다면 다음과 같이 비교합니다.

    ```sh
    diff "$OUT/t0-a.txt" "$OUT/t0-b.txt"
    diff "$OUT/t0-a.txt" "$OUT/t12.txt"
    ```

  - 볼 점: 같은 값으로 두 번 실행했을 때의 차이, 값을 바꿨을 때의 차이, 작은 max-tokens에서 검증 오류(종료 1)가 나는지.
  - 한 번의 비교로 일반화하지 마세요.
  - 공급자나 모델이 값을 지원하지 않으면 HTTP 오류로 끝날 수 있으며, 그 경우에도 요청 1회로 집계됩니다.

**1-7. 커밋 및 PR의 길이·형식 규칙 충족**

- 근거:
  - **소스** `validators.py`:
    - 커밋: 제목 8~72자, `fix`·`수정` 같은 무의미한 제목 거부, 코드 블록 표시(백틱 세 개)로 시작하는 응답 거부, `#`·`-`·`Title:`로 시작하는 제목 거부.
    - PR: 제목 8~80자, 세 섹션과 불릿, Title·Why·What의 테스트 수행 주장 거부.
  - **모의** `test_commit_validation`(73자 거부), `test_pr_validation_and_testing_claim_replacement`(81자 거부).
  - **실제 · 2026-11-25**: 커밋 제목 19자, PR 제목 32자(`Title: ` 제외)로 모두 한도 안이었습니다.
- 충족하지 못한 부분:
  - 커밋 본문 형식(파일 1~3개 또는 핵심 변경 1~2개를 불릿으로)은 구현하지 않았습니다(**차이**).
  - 제목 50자 권장은 프롬프트에서만 요청하고 검사하지 않습니다(**부분**). §5와 §8의 3을 참고하세요.

### 항목 2 — 코드 구조와 설계 이유

설계 이유의 상세 설명은 README [주요 설계 선택과 이유](../README.md#주요-설계-선택과-이유)에 있습니다. 코드 주석에 남은 **기록된 의도**와, 지금 구조에서 확인되는 **구조상 장점**을 구분했습니다.

**2-1. Git 변경 수집과 AI API 호출 로직을 분리한 이유** (README 설계 1·2번)

- 구조: `git_collector.collect_changes()`는 `GitChanges`를 돌려주고, `ai_client.AIClient.generate()`는 문자열만 받습니다. 그 사이에 `security.prepare_context()`가 전송 전 검사를 맡습니다.
- 시연(키 없이): `python3 -m unittest tests.test_git_collector tests.test_ai_client -v`
  - Git 수집은 실제 임시 저장소로 검증합니다.
  - API 통신은 가짜 응답으로 따로 검증합니다.

**2-2. 프롬프트 구성과 출력 포맷팅을 분리한 방식과 이유** (README 설계 3번)

- 역할 분담:
  - 요청 규칙: `prompts.py`
  - 결과 검사와 How to Test 교체: `validators.py`
  - 출력 구획 `=== 검토용 초안 ===`: `main.py`
- 이유: 프롬프트는 규칙을 지킨다는 보장이 없으므로 Python이 독립적으로 다시 검사합니다. 프롬프트 문구를 바꿔도 검사 기준은 유지됩니다.

**2-3. API 파라미터를 CLI 옵션으로 설계한 이유** (README 설계 4번)

- 시연(키 없이): `python3 main.py --help`
- 이유:
  - 코드를 고치지 않고 실행마다 값을 바꿔 비교할 수 있습니다.
  - 지원이 확인되지 않은 선택값은 기본적으로 보내지 않습니다.
  - 키는 CLI 옵션으로 받지 않고 환경변수에서만 읽으므로 실행 명령에는 키가 남지 않습니다. 단, `export` 명령에 키를 직접 입력하면 셸 이력에 남을 수 있습니다(README [환경변수 설정](../README.md#환경변수api-key-설정-방법)).

**2-4. API Key 누락, 네트워크 오류 등의 처리 방식과 이유** (README 설계 5번)

| 상황 | stderr 출력 | 요청 횟수 | 근거 |
| --- | --- | --- | --- |
| 키 누락 | `오류: 모델과 CODYSSEY_API_KEY가 필요합니다.` | 0 | 재현 D3, 재현 · 2026-12-10, 모의 |
| 401 | `오류: 인증 또는 권한 오류 (HTTP 401).` | 1 | 모의 `test_bad_key_and_network` |
| 403 | `오류: 인증 또는 권한 오류 (HTTP 403).` | 1 | 소스(테스트 없음) |
| 그 밖의 HTTP 오류 | `오류: AI API 응답 오류 (HTTP 상태 코드).` 실측 예: `HTTP 400` | 1 | 소스, 400은 **실제 · 2026-11-25** |
| 네트워크·시간 초과(30초) | `오류: AI API 네트워크 연결에 실패했습니다.` | 1 | 모의(연결 실패), 소스(시간 초과) |
| JSON이 아닌 응답 | `오류: AI API 응답이 올바른 JSON이 아닙니다.` | 1 | 소스 |
| 텍스트 없는 응답 | `오류: AI API 응답에 텍스트가 없습니다.` | 1 | 모의 `test_missing_content` |

- 위 표의 모든 오류는 stderr에 출력되고 종료 코드 1로 끝나며, 재시도하지 않습니다.
- 이유(구조상 장점):
  - 메시지가 실패한 단계를 알려 줘 사용자가 무엇을 고칠지 알 수 있습니다.
  - 종료 코드로 스크립트가 성공 여부를 판단할 수 있습니다.
  - 재시도가 없으므로 요청 수가 늘지 않습니다.

### 항목 3 — AI 파라미터 및 프롬프트

**3-1. temperature 변화에 따른 결과 차이**

- 일반적인 의미: 낮을수록 확률이 높은 후보를 고르는 경향이 강해지고, 높을수록 표현이 다양해질 수 있습니다. 낮은 값도 같은 결과나 사실 정확성을 보장하지 않습니다.
- 이 프로그램에서: 형식 검증이 출력 다양성에 대한 안전망입니다.
- 이 저장소에는 **실제 비교 결과가 없습니다.** 시연 방법은 1-6을 참고하세요.

**3-2. max_tokens의 영향과 설정 기준**

- 설정 기준과 절단 시 동작은 README [API 파라미터 절](../README.md#3-api-파라미터max_tokens-temperature의-출력-품질-영향-및-절단-주의)의 "값 선택 기준"에 정리했습니다.
- 소스에서 확인한 주의점:
  - PR 응답이 How to Test 안에서 잘려도, 제목·Why·What이 검사를 통과하고 How to Test에 `-` 뒤 공백과 내용이 있는 줄이 남아 있으면 그 섹션이 교체되어 통과합니다.
  - 커밋은 본문이 잘려도 제목만 맞으면 통과합니다.
  - `finish_reason`은 검사하지 않습니다.

**3-3. 커밋·PR용 프롬프트에 포함한 정보와 구성 이유**

- system 메시지: `COMMIT_SYSTEM` 또는 `PR_SYSTEM`.
  - 공통: 한국어 작성, 길이 한도, 주어진 Git 문맥에 보이는 변경만 설명, 테스트 수행을 지어내지 말 것.
  - 커밋 전용: 마크다운 코드 블록 금지, 제목 50자 권장.
  - PR 전용: `Title:`과 세 섹션의 정확한 배치, 섹션마다 불릿 1개 이상.
- user 메시지: 여섯 항목의 Git 문맥입니다. 실제 예는 2026-11-25 Lab 05의 535자 문맥입니다([원문][ev1]).

  | 항목 | 담는 정보 | 넣은 이유(구조상) |
  | --- | --- | --- |
  | Branch | 현재 브랜치 이름 | 작업 맥락의 단서 |
  | Status | 변경 상태 요약 | 무엇이 어떤 상태로 바뀌었는지 범위 파악 |
  | Changed files | 변경 파일 목록 | 범위 파악 |
  | Untracked files (names only) | 미추적 파일 이름 | 새 파일의 존재만 알리고 내용은 보내지 않음(전송 최소화) |
  | Staged diff | 스테이징한 변경 내용 | 실제로 바뀐 내용 |
  | Unstaged diff | 스테이징하지 않은 변경 내용 | 실제로 바뀐 내용 |

- 길이 상한(72자, 80자)과 PR 섹션 규칙은 프롬프트와 검증 코드가 같은 값을 씁니다. 다만 검증에는 프롬프트에 없는 규칙도 있습니다. 제목 최소 8자, `fix`·`수정` 같은 무의미한 제목 거부, `#`·`-`·`Title:`로 시작하는 커밋 제목 거부가 그 예입니다. 따라서 프롬프트를 따른 응답이라도 검증에서 거부될 수 있습니다. 코드 블록은 커밋 프롬프트가 금지하고, 커밋 검증은 백틱 세 개로 시작하는 응답만 거부합니다.

**3-4. 재생성 또는 후처리 선택 이유**

- 이 프로그램의 선택: 재생성하지 않고 형식을 검증하며, PR How to Test만 후처리합니다.
- 코드에 남은 의도:
  - `ai_client.py`: "초안당 요청 1회"
  - `validators.py`: "테스트 수행 주장은 diff로 확인할 수 없으므로 재현 가능한 행동으로 바꾼다"
- 상세 설명과 감수한 점은 README 설계 6번에 있습니다.

### 항목 4 — 검토, 보안 및 실무 활용

**4-1. AI 생성 결과를 사람이 검토해야 하는 이유** (README 설계 7번)

- 검증은 길이와 구조만 확인하고, 의미가 정확한지는 확인하지 않습니다.
- 프로그램에는 변경 목적을 입력받는 칸이 없어 AI가 Git 문맥에서 목적을 추론합니다. 2026-11-25 PR의 Why("사용자에게 명시적으로 사람이 검토한다는 점을 알리기 위해")도 실제 목적과 맞는지 작성자가 확인해야 합니다. 당시의 원본 요청은 기록되지 않았습니다.
- 테스트 수행 주장 검사(`TEST_CLAIM`)는 대표적인 표현만 잡습니다.
- 마스킹은 알려진 형식만 가립니다.

**4-2. git diff에 민감정보가 포함되는 상황과 방지 방안**

- 상황:
  - `.env`나 키 파일을 실수로 스테이징한 경우
  - 코드나 설정 파일에 키를 직접 적은 경우
  - 테스트 데이터나 로그에 실제 이메일·토큰이 들어간 경우
  - 문서 예시에 실제 값을 쓴 경우
- 현재 구현의 방지 장치는 §6.3과 README [Safe Mode 정규식 표](../README.md#python-re-정규식으로-구현한-검사-securitypy)에 있습니다.
  - 위험 경로 차단, 마스킹, 미추적 파일은 이름만 수집, 16,000자 제한
  - HTTPS 강제, 키는 헤더에만 넣음
- 근거:
  - **모의** `test_safe_context`, `test_sensitive_file_block`, `test_unclosed_private_key_block_and_known_token`
  - **재현 · 2026-12-03** D5
  - 정규식이 놓치는 예(`client_secret=…`, `.envrc` 등): **재현 · 2026-12-10**(정규식 상수 직접 실행)
- 운영 수칙: 비밀 파일은 `.gitignore`에 넣고, 전송 전에 `git diff`와 `git diff --cached`를 직접 확인하며, `--unsafe`는 쓰지 않습니다.

**4-3. 실제 팀 프로젝트 적용 시 우선 개선할 기능과 이유**

README [향후 개선 방향](../README.md#향후-개선-방향-현재-미구현)에 우선순위와 함께 정리했습니다. 네 가지 모두 **현재 구현이 아닙니다.**

1. 전송 전 가린 문맥 미리보기와 사용자 확인: 외부로 보낸 문맥은 되돌릴 수 없기 때문입니다.
2. 커밋과 PR의 수집 범위 구분: 현재는 이미 커밋한 변경이 PR 초안에 들어가지 않습니다.
3. 변경 목적(Why) 입력: Why를 추측이 아니라 작성자의 설명에 근거하게 합니다.
4. 프로젝트별 템플릿 설정: 팀의 커밋·PR 규칙을 코드 수정 없이 적용합니다.

### 항목 5 — 보너스

| 보너스 과제 | README 증빙 | 근거 종류 | 미완료·한계 |
| --- | --- | --- | --- |
| Safe Mode 고도화 및 ON/OFF 비교 | [안전 모드 고도화](../README.md#안전-모드safe-mode-고도화-정책-및-onoff-비교) | 모의 `test_safe_context`, 재현 · 2026-12-03 D5 | CLI `--unsafe`로 실제 비교 호출을 하지 않음 |
| 커밋/PR 템플릿 커스터마이징 | [템플릿 커스터마이징](../README.md#커밋pr-템플릿-커스터마이징-작성-규칙-및-적용-결과) | 소스 `prompts.py`, 모의 How to Test 교체 | 설정 파일 기반 템플릿 미구현, 실제 적용 전후 품질 비교 없음 |
| 실제 리포지토리에 적용해 PR 1건 완성 | [실제 리포지토리 적용](../README.md#실제-리포지토리에-적용하여-pr-1건-완성하기) | 실제 · 2026-11-25 초안 생성 | AI 초안을 사용한 커밋·PR 등록 기록 없음(**미완료**) |

보너스가 인정될지는 이 문서에서 판단하지 않습니다.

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

실제 초안 생성(명령 1번에 전송 시도 1회, 재시도 없음):

```bash
printf 'API 키: '; IFS= read -rs CODYSSEY_API_KEY; echo; export CODYSSEY_API_KEY   # bash·zsh. 화면·셸 기록에 남지 않음
export CODYSSEY_API_URL='https://copa.codyssey.kr/v1/chat/completions'
export CODYSSEY_MODEL='gpt-5-mini'
python3 main.py commit
python3 main.py pr
```

Windows PowerShell의 키 입력과 연습용 복제본·요청 2회 실습 순서는 README [환경변수 설정](../README.md#환경변수api-key-설정-방법)과 [따라 하기](../README.md#따라-하기--readme-한-줄-변경)에, 연습 폴더 생성과 운영체제별 상세 명령은 [실습 상세 가이드](practice-lab.md)에 있습니다. URL·모델은 2026-10-20과 2026-11-25에 실제로 성공한 값이며, 이후 바뀔 수 있습니다. 키를 명령 인수로 넘기지 마세요(터미널 기록에 남습니다).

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

**요구사항 출처의 한계:** 공식 평가문항은 2026-12-10에 확보했으며, 문항별 대응은 §0에 있습니다. 이 절의 표는 그 전에 만든 **기능 요구사항 대조**로, 기존 기준을 유지합니다. 아래 목록은 Owner가 2026-11-28 작업 지시서에 옮겨 적은 "공식 과제 목표"와 "공식 기능 요구사항"을 정리한 [B3-2 미션 스토리 설계 v0.4 §1·§2][design04]를 기준으로 했습니다. 원문과 글자 단위로 일치하는지는 확인할 수 없습니다. 최초 구현 때의 대조는 [requirements.md](../reports/requirements.md)(사용자 제공 통합 지시서 기준)에 있습니다.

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
| | model·temperature·max_tokens 옵션과 기본값 | 세 옵션 있음. model은 `--model` 또는 환경변수 `CODYSSEY_MODEL`로 지정해야 함(고정 기본값 없음), 두 선택값은 미지정 시 요청에서 생략 | **부분** | 소스, 모의 `test_no_optional_parameters_by_default` |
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
| 가림 | 개인키 블록, 이메일, `Bearer` 토큰, `api_key`·`secret`·`password` 등 할당값, `sk-`·`ghp_`·`github_pat_`·`AKIA` 토큰. 시작 표지가 있는데 완전한 개인키 블록이 하나도 없으면 전송 중단 | 모의 `test_safe_context`, `test_unclosed_private_key_block_and_known_token` |
| HTTPS 강제 | HTTP·사용자 정보·쿼리가 있는 URL 거부 | 소스, 재현 D6 |
| `--unsafe` | 필터 전체 해제(명시적으로 켤 때만) | 소스, 모의 `test_safe_context`(필터 함수의 `safe=False`만. CLI 옵션 자체는 테스트 없음) |
| 저장소 위생 | `.env`는 `.gitignore`에 있음. 이 문서 작성 중 저장소 전체에서 키 형식 문자열을 검색해 실제 키가 없음을 확인 | 재현 12-03 |

자동 필터는 알려진 형식만 잡습니다. **모든 비밀을 막는다는 보장은 없으므로** 외부로 보내기 전에 `git diff`와 `git diff --cached`를 사람이 확인해야 합니다.

## 7. 평가자가 확인할 핵심 질문

공식 평가문항 확보 전(2026-12-03)에 만든 질문입니다. 공식 문항별 안내는 §0에 있습니다.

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

1. 공식 **평가문항은 2026-12-10 확보**(§0)했지만, 문항별 채점 기준은 이 문서에서 다루지 않으며 통과 여부를 판정하지 않습니다. §5의 기능 요구사항 대조는 Owner가 옮겨 적은 목표·요구사항과 사용자 제공 지시서 기준입니다.
2. 프로젝트 **루트 검사 없음**. 하위 폴더에서도 실행되며, 이때 `Status:`는 현재 폴더 기준 경로, `Changed files:`는 루트 기준 경로라 섞여 보일 수 있습니다.
3. 커밋 **본문 형식 규칙**(파일 1~3개 또는 핵심 변경 1~2개 불릿) 미구현, 제목 **50자 권장**은 검사하지 않음.
4. 검증 실패 시 **재생성 없음**(요청 1회 원칙). 후처리는 PR How to Test 교체뿐입니다.
5. `temperature`·`max_tokens`의 **코디세이 지원 여부 미확인**. 프로그램의 범위(0~2, 1~8192)는 프로그램이 정한 것입니다.
6. 안전 모드는 **알려진 형식만** 가립니다. 실제 전송 문맥에 비밀이 남지 않았다는 보장은 없습니다.
7. 2026-11-25 첫 **HTTP 400의 원인 미확인**. 실제 401·네트워크 장애는 모의로만 검증했습니다.
8. README는 **Python 3.10 이상**을 안내하지만 실제 API 실행은 Windows 3.14.6과 macOS 3.9.6에서 확인됐습니다. 3.10 자체에서는 실행 기록이 없습니다. macOS 3.12.13에서는 자동 테스트, 정규식 상수 직접 실행, 키 없는 CLI 재현을 수행했고, 실제 API 실행은 확인하지 않았습니다(**재현 · 2026-12-10**).
9. **실제 AI 초안을 실제 커밋에 쓴 기록 없음.** 원본 API 응답 JSON(초안 생성 때)도 기록되지 않았습니다.
10. 학습자료 웹 페이지는 배포된 번들에 두 경로가 들어 있는 것까지만 확인했고, 화면 표시는 이 문서 작성 중 확인하지 않았습니다.
11. `commit`과 `pr`이 **같은 수집 범위**(작업 트리의 staged·unstaged diff)를 씁니다. 이미 커밋한 변경은 PR 초안에 들어가지 않습니다.
12. `finish_reason`을 읽지 않아 **출력 절단을 따로 알리지 않습니다**. How to Test 안에서 잘린 PR이나 본문이 잘린 커밋은 검증을 통과할 수 있습니다.
13. temperature·max_tokens에 따른 **실제 출력 비교는 미실시**입니다(§0의 1-6).

[story]: https://hyun02063185-ax-beginner.github.io/codyssey-mission-tech-glossary/#/missions/main-M06/story
[concepts]: https://hyun02063185-ax-beginner.github.io/codyssey-mission-tech-glossary/#/missions/main-M06/story/concepts
[ev1]: https://github.com/hyun02063185-AX-beginner/codyssey-mission-tech-glossary/blob/9620db0417f175d78ea6523942c077ac3aeb525d/content/mission-stories/main-m06/assets/evidence/lab-v0.3-owner-2026-11-25.txt
[ev2]: https://github.com/hyun02063185-AX-beginner/codyssey-mission-tech-glossary/blob/9620db0417f175d78ea6523942c077ac3aeb525d/content/mission-stories/main-m06/assets/evidence/lab-v0.3-r1-owner-2026-11-25.txt
[design04]: https://github.com/hyun02063185-AX-beginner/codyssey-mission-tech-glossary/blob/9620db0417f175d78ea6523942c077ac3aeb525d/content/mission-stories/main-m06/design-v0.4.md
[mt]: https://github.com/hyun02063185-AX-beginner/codyssey-mission-tech-glossary/blob/9620db0417f175d78ea6523942c077ac3aeb525d/content/mission-stories/main-m06/assets/evidence/max-tokens-v0.5-claude-2026-11-28.json
