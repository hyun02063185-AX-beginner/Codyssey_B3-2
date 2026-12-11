# B3-2 실습 상세 가이드 — README 한 줄 변경

[README](../README.md)의 [실습: README 한 줄 변경](../README.md#실습-readme-한-줄-변경)을 운영체제별 명령, 안전 확인 스크립트, Python 실험 코드까지 포함해 그대로 재현하는 문서입니다. README에는 대표 명령 5단계만 남기고, 상세 명령과 재현 기록은 이 문서의 1~9단계에 보존합니다.

| README 실습 | 이 문서 |
| --- | --- |
| 1. 연습용 Git 저장소 준비 | [1단계](#1단계-새-연습-폴더-만들기) 새 연습 폴더, [2단계](#2단계-변경-없는-상태-powershell) 변경 없는 상태 |
| 2. README 한 줄 변경 | [3단계](#3단계-메모-추가와-두-가지-diff-자동-확인-스크립트) 자동 추가 스크립트 |
| 3. Git 변경사항 확인 | 3단계 두 가지 diff, [4단계](#4단계-python이-git-결과를-받는-방법-subprocess-실험) subprocess, [5·6단계](#56단계-보낼-git-문맥과-요청-json-보내지-않는-모의-요청) Git 문맥·요청 JSON |
| 4. 커밋 메시지 초안 생성 | 7단계 (명령과 실제 출력은 README) |
| 5. PR 초안 생성 및 검토 | 8단계 (명령, 실제 출력, 비교 표는 README) |
| 실습 정리 | [9단계](#9단계-출력-통로와-종료-코드-확인-실습-정리) 출력 통로와 종료 코드 |

macOS·Linux는 `python3`, Windows PowerShell은 `python`을 씁니다. 기록 표기: **실제** = 실제 API 실행, **재현** = 키 없이 다시 실행, **모의** = 자동 테스트의 가짜 응답.

## 안전 수칙

① 아래 [새 연습 폴더](#1단계-새-연습-폴더-만들기)로 만든 **연습용 복제본**(`b32-practice.…` 폴더)에서만 합니다. 파일을 바꾸는 3·9단계 명령은 그 밖에서는 실행되지 않습니다. ② 커밋·push·PR 등록은 하지 않습니다. ③ 실제 API를 쓰는 것은 7단계 `commit`과 8단계 `pr`(README 실습 4·5단계)을 한 번씩 실행할 때뿐이며, 프로그램이 세는 전송 시도는 **모두 2회**입니다. 사용량과 비용이 생길 수 있고, 실패한 요청도 1회로 셉니다. 나머지 단계는 요청 0회입니다. 동료평가 안내서의 파라미터 비교 시연(4회)은 별도입니다.

API 키 설정은 README [환경변수 설정](../README.md#환경변수api-key-설정-방법)의 숨김 입력 방법을 씁니다.

## 1단계: 새 연습 폴더 만들기

실습·평가용으로는 매번 **새 연습 폴더**에 받습니다. 아래 명령은 API 키 없이 실행됩니다(요청 0회).

```bash
cd "$(mktemp -d "$HOME/b32-practice.XXXXXX")" &&
  git clone https://github.com/hyun02063185-AX-beginner/Codyssey_B3-2.git && cd Codyssey_B3-2 &&
  python3 main.py --help                     # 사용법과 옵션
```

```powershell
$p = New-Item -ItemType Directory "$HOME\b32-practice.$(Get-Random)"
if ($p) { Set-Location $p -ErrorAction Stop; git clone https://github.com/hyun02063185-AX-beginner/Codyssey_B3-2.git }
if ($p -and $LASTEXITCODE -eq 0) { Set-Location Codyssey_B3-2; python main.py --help }
```

clone이 실패하면 빈 연습 폴더에 머무릅니다.

## 2단계: 변경 없는 상태 (PowerShell)

README 실습 1단계의 bash 명령과 같은 확인을 PowerShell에서 합니다.

```powershell
Remove-Item Env:CODYSSEY_* -ErrorAction SilentlyContinue; python main.py commit; "exit=$LASTEXITCODE"
```

## 3단계: 메모 추가와 두 가지 diff (자동 확인 스크립트)

README에서는 편집기로 메모를 추가합니다. 아래 첫 명령은 같은 일을 자동으로 하며 두 셸 공통입니다. 연습용 복제본이 아니면 멈추고, 여러 번 실행해도 메모는 한 번만 붙습니다.

```bash
python3 -c "import subprocess as s; r=s.run(['git','rev-parse','--show-toplevel'],capture_output=True,text=True).stdout; assert '/b32-practice.' in r, '연습용 복제본이 아닙니다'; m='실습 메모: AI가 작성한 초안은 사람이 검토한다.'; t=open('README.md',encoding='utf-8').read(); t.rstrip().endswith(m) or open('README.md','a',encoding='utf-8').write('\n'+m+'\n')"
[[ "$(git rev-parse --show-toplevel)" == */b32-practice.*/Codyssey_B3-2 ]] && {
  git status --short; git diff; git diff --cached     # add 전
  git add README.md; echo '--- add 후'
  git status --short; git diff; git diff --cached
  git restore --staged README.md                      # 스테이징만 풀고 수정은 남김
}
```

```powershell
if ((git rev-parse --show-toplevel) -like '*/b32-practice.*/Codyssey_B3-2') {
  git status --short; git diff; git diff --cached
  git add README.md; '--- add 후'
  git status --short; git diff; git diff --cached
  git restore --staged README.md
}
```

예상 결과는 README 실습 3단계의 add 전·후 표와 같습니다.

## 4단계: Python이 Git 결과를 받는 방법 (subprocess 실험)

저장소 안(`.`)과 밖(`..`)에서 같은 Git 명령을 실행합니다.

```bash
python3 -c "for d in ('.', '..'): r = __import__('subprocess').run(['git', 'status', '--short'], cwd=d, capture_output=True, text=True); print(d, r.returncode, repr(r.stdout), repr(r.stderr))"
```

`..`(연습 폴더)는 저장소 밖입니다. 안은 `0 ' M README.md\n' ''`, 밖은 `128 '' 'fatal: not a git repository …'`입니다(재현 · 2026-12-11, 요청 0회, 문구는 Git 언어 설정에 따라 다름). `capture_output=True`를 빼면 출력이 터미널로 가고 `r.stdout`은 `None`입니다. 성공은 종료 코드(`returncode`)로 판단하며, 프로그램은 실패 시 Git의 stderr를 `GitError`로 알립니다. [학습 문서 01](learning/01-git-basics-and-diff.md)

## 5·6단계: 보낼 Git 문맥과 요청 JSON (보내지 않는 모의 요청)

실제 함수로 문맥과 요청 본문을 만들고, `urlopen`을 바꿔 **보내지 않고** 출력합니다(요청 0회, 키 불필요).

```bash
python3 -c "
import json
from pathlib import Path
from ai_gitgen import ai_client
from ai_gitgen.git_collector import collect_changes
from ai_gitgen.security import prepare_context
from ai_gitgen.prompts import COMMIT_SYSTEM
context = prepare_context(collect_changes(Path.cwd()))
print(context, '\n--- Git 문맥', len(context), '자 ---')
def show(req, timeout):
    print(json.dumps(json.loads(req.data), ensure_ascii=False, indent=2))
    print('--- 보내지 않고 멈춤 · 헤더:', ', '.join(req.headers))
    raise SystemExit(0)
ai_client.request.urlopen = show
ai_client.AIClient('https://127.0.0.1:9/', 'gpt-5-mini', 'FAKE-KEY').generate(COMMIT_SYSTEM, context)
"
```

- Git 문맥은 `Branch` · `Status` · `Changed files` · `Untracked files (names only)` · `Staged diff` · `Unstaged diff` 여섯 칸이며, 메모 줄은 `Unstaged diff`에 있습니다. 2026-11-25 기록은 535자였고, 길이는 README 내용에 따라 달라집니다.
- Safe Mode가 가리는 경우는 README [ON/OFF 비교](../README.md#안전-모드safe-mode-고도화-정책-및-onoff-비교)의 가짜 값 예시로 봅니다. 메모 줄은 가릴 값이 없어 통과합니다.
- 요청 JSON의 `system`에는 작성 규칙, `user`에는 Git 문맥이 들어가고, 키는 `Authorization` 헤더에만 있습니다. `--temperature`·`--max-tokens`는 지정했을 때만 들어갑니다(모의 [`test_ai_client.py`](../tests/test_ai_client.py)의 `test_request_shape_and_response`·`test_no_optional_parameters_by_default`).
- 코드 설명: [학습 문서 02](learning/02-python-ai-api.md) · [05](learning/05-validation-and-security.md), 미션 스토리 장면 3·4·6.

## 9단계: 출력 통로와 종료 코드 확인, 실습 정리

API 설정을 먼저 지워 요청이 나갈 수 없게 하고, 연습용 복제본일 때만 메모를 되돌린 뒤 stdout과 stderr를 나눠 봅니다(요청 0회).

```bash
unset CODYSSEY_API_KEY CODYSSEY_API_URL CODYSSEY_MODEL
[[ "$(git rev-parse --show-toplevel)" == */b32-practice.*/Codyssey_B3-2 ]] && git restore README.md
git status --short                                  # 출력 없음 = 깨끗함
python3 main.py commit > ../out.txt 2> ../err.txt; echo "exit=$?"
cat ../out.txt ../err.txt                           # 변경 사항이 없습니다. / AI API 요청 횟수: 0
```

```powershell
Remove-Item Env:CODYSSEY_* -ErrorAction SilentlyContinue
if ((git rev-parse --show-toplevel) -like '*/b32-practice.*/Codyssey_B3-2') { git restore README.md }
git status --short
cmd /c "python -X utf8 main.py commit > ..\out.txt 2> ..\err.txt"; "exit=$LASTEXITCODE"
Get-Content -Encoding UTF8 ..\out.txt, ..\err.txt
```

초안과 `변경 사항이 없습니다.`는 stdout, 요청 횟수와 오류는 stderr입니다(재현 · 2026-12-11, Bash·PS 5.1·7). 설정을 먼저 지웠으므로 변경이 남아 있어도 요청은 0회입니다. 출력 파일은 저장소 밖(`..`, 1단계에서 만든 연습 폴더)에 둡니다. 안에 두면 그 이름이 Git 문맥에 들어갑니다. PS 5.1의 `2>`는 한글 stderr를 깨뜨려 `cmd /c`로 나눕니다. 끝나면 터미널을 닫고, 보관할 파일이 없으면 연습 폴더를 지웁니다.

## 자동 테스트 실행 기록과 파일별 테스트

```bash
python3 -m unittest discover -s tests -v
python3 -m compileall -q main.py ai_gitgen tests
```

2026-10-20 Windows와 2026-12-03 macOS 3.9.6에서 **14개 통과, 실패 0개**와 컴파일 검사를 확인했고, 2026-12-10 macOS 3.12.13에서 같은 14개 테스트가 통과했습니다(작성자 실행, 별도 로그 없음). 모두 모의 API이며 실제 호출은 0회입니다.

| 파일 | 검증하는 테스트 |
| --- | --- |
| `git_collector.py` | `test_git_collector` (실제 임시 저장소) |
| `security.py` | `test_drafts`의 안전 모드 테스트 |
| `prompts.py` | (상수만 정의) |
| `ai_client.py` | `test_ai_client` (모의 `urlopen`) |
| `validators.py` | `test_drafts` |
| `main.py` | `test_cli` (모의 API 통합) |

예외 상황의 출력 원문은 README [예외 상황 출력 예시](../README.md#3-예외-상황-출력-예시), 문항별 재현 방법은 [동료평가 안내서 §6](peer-review.md#6-오류-처리-및-보안-검증)에 있습니다.
