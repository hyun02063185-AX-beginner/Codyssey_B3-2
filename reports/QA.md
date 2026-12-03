# B3-2 최종 QA 보고서

검증일: 2026-10-20 (Asia/Seoul). 대조 기준: 사용자가 제공한 B3-2 통합 지시서. 별도 **공식 B3-2 평가 원문**은 저장소와 공개 자료에서 확인되지 않아 원문과의 최종 대조는 미완료다. 아래에서 사용자 제공 실제 API 실행 결과와 Codex 직접 테스트를 구분한다.

## 실행 환경과 결과

- 로컬 저장소: `main`, 초기에는 커밋 없음. GitHub 원격 주소 `https://github.com/hyun02063185-AX-beginner/Codyssey_B3-2`.
- Windows, Python 3.14.6, Git 2.54.0.
- Codex 직접 테스트: `python -m unittest discover -s tests -v` → **14개 통과, 0개 실패**. `python -m compileall -q main.py ai_gitgen tests` 통과. 이 테스트에는 실제 유료 API 호출이 없다.
- 사용자 제공 실제 실행 결과(2026-10-20, Windows PowerShell): `https://copa.codyssey.kr/v1/chat/completions`, 모델 `gpt-5-mini`, `CODYSSEY_API_KEY` 환경변수로 `python main.py commit`과 `python main.py pr`이 각각 성공했다. API 요청은 명령별 1회, 합계 **2회**다. Codex는 이 호출을 재실행하지 않았다. 원본 터미널 출력 전문은 제공되지 않아 이 기록은 사용자의 실행 결과 요약에 근거한다.
- 실제 응답 품질: 커밋 제목 `학습 문서에 실습 메모 추가: AI 생성 커밋 메시지 검토 필요`(35자). 사용자는 본문이 `docs/learning/02-python-ai-api.md`의 실습 메모 추가를 정확히 설명했다고 확인했다. PR 제목 `docs(learning): AI 생성 커밋 메시지 검토 안내 추가`(37자). 사용자는 Why에 목적, What에 실제 파일·문구, How to Test에 실행 권장 명령이 있음을 확인했다. 제공되지 않은 본문 문장은 재구성하지 않았다.
- 모의 API: JSON 요청·응답과 CLI 통합 흐름 검증. 정상 `commit`/`pr` 실행마다 1회 요청, 변경 없음·키 없음은 0회. 자체 저장소의 미커밋 README·프롬프트·학습자료 변경으로 만든 문맥을 모의 API에 보냈고 `commit`/`pr` 형식을 각각 1회 확인했다. 이것은 실제 AI 품질 검증이 아니다. 모의 커밋 제목 `학습자료와 한국어 초안 지시 추가`를 문서 커밋에 활용했다.

## 2026-11-25 교육장 Mac 실습 결과 (Owner 실제 실행)

추가 기록일: 2026-12-03. 출처는 Owner가 남긴 원문 기록 두 개다: [lab-v0.3-owner-2026-11-25.txt](https://github.com/hyun02063185-AX-beginner/codyssey-mission-tech-glossary/blob/9620db0417f175d78ea6523942c077ac3aeb525d/content/mission-stories/main-m06/assets/evidence/lab-v0.3-owner-2026-11-25.txt), [lab-v0.3-r1-owner-2026-11-25.txt](https://github.com/hyun02063185-AX-beginner/codyssey-mission-tech-glossary/blob/9620db0417f175d78ea6523942c077ac3aeb525d/content/mission-stories/main-m06/assets/evidence/lab-v0.3-r1-owner-2026-11-25.txt) (용어사전 저장소 `9620db0` 고정). 이 절의 결과는 Owner의 실제 실행이며, 이 보고서를 갱신하면서 실제 API를 다시 호출하지 않았다.

- 환경: macOS 교육장 공용 PC, 관리자 권한(sudo) 없음, **Python 3.9.6**. API `https://copa.codyssey.kr/v1/chat/completions`, 모델 `gpt-5-mini`, 키는 `CODYSSEY_API_KEY` 환경변수.
- 대상: 이 저장소를 새로 clone한 연습 사본. `README.md` 끝에 빈 줄과 `실습 메모: AI가 작성한 초안은 사람이 검토한다.`를 추가. 커밋·PR·push 없음. clone한 커밋 SHA는 기록되지 않았다(문맥 길이 535자가 `be21c49` 재현과 일치해 `be21c49`로 판단, 확정 아님).

| 확인 | 결과 | 판정 |
|---|---|---|
| 변경 없음 (`python3 main.py commit`) | `변경 사항이 없습니다.`, `AI API 요청 횟수: 0`, 종료 0 | 실제 통과 |
| `git add` 전후 | status ` M README.md` → `M  README.md`, 변경이 `git diff`에서 `git diff --cached`로 이동 | 실제 관찰 |
| 전송 문맥 | Branch `main`, Status ` M README.md` 등 여섯 칸, 길이 535자 | 실제 관찰 |
| 첫 키로 `commit` | `오류: AI API 응답 오류 (HTTP 400).`, `AI API 요청 횟수: 1`. 직접 요청·curl 최소 요청도 HTML 오류 페이지(HTTP 400) | 실제 오류 경로 확인. **원인 미확인** |
| 키 재입력 후 최소 연결 요청 | HTTP 200, `chat.completion`, `gpt-5-mini`, usage 8·101·109 (커밋·PR 요청이 아닌 연결 확인용) | 실제 성공 |
| `python3 main.py commit` | 제목 `README에 실습 메모 문장 추가`, 본문 1문단, 요청 1회 | 실제 성공 |
| `python3 main.py pr` | 제목 `README에 'AI 초안은 사람이 검토' 실습 메모 추가`, Why·What 각 불릿 1개, How to Test는 `실행 권장: python -m unittest discover -s tests`로 교체됨, 요청 1회 | 실제 성공 |
| stdout·stderr 분리 (`> stdout 2> stderr`, 별도 1회 호출) | 초안은 stdout, `AI API 요청 횟수: 1`은 stderr | 실제 통과. **종료 코드는 기록 없음(미확인)** |

이 실습에서 새로 확인된 점과 남은 점:

- README는 Python 3.10 이상을 안내하지만 **3.9.6에서도 commit·pr이 정상 동작**했다. 2026-12-03 같은 3.9.6 환경에서 자동 테스트 14개도 통과했다. Python 3.10 자체의 실행 기록은 여전히 없다.
- 실제 HTTP 오류 경로(400 → `응답 오류`, 종료 1, 요청 횟수 1, 재시도 없음)가 처음으로 실제 서비스에서 관찰됐다. 401·네트워크 장애는 여전히 모의 테스트로만 확인했다.
- 원본 API 응답 JSON(commit·pr 호출), clone SHA, stdout·stderr 분리 실행의 종료 코드는 기록되지 않아 **미확인**으로 둔다.
- 생성된 초안으로 실제 커밋을 만든 기록은 이번에도 없다.
- 기록된 실제 API 호출: 성공 3회(commit·pr·분리 확인) + 400 오류 1회 이상 + 최소 연결 요청. 정확한 총 호출 수는 기록에서 확정할 수 없다.

## 2026-12-03 재검증 (API 호출 없음)

- macOS, Python 3.9.6, 기준 `be21c49`. `python3 -m unittest discover -s tests -v` → **14개 통과, 0개 실패**. `compileall` 통과. 모든 API 호출은 `urlopen`을 바꾼 **모의**다.
- 임시 사본에서 API에 닿기 전에 멈추는 6가지(변경 없음, 저장소 밖, 키 없음, temperature 범위 밖, `.env` 경로, HTTP 주소)를 재현했다. 모두 요청 0회이며 결과는 [동료평가 안내서](../docs/peer-review.md#6-오류-처리-및-보안-검증)에 있다. 코디세이 키는 설정하지 않았다.
- 코디세이 **공식 평가 원문·평가 기준은 여전히 확보하지 못했다(미확인).** 동료평가 안내서의 대조표는 Owner가 2026-11-28 지시서에 옮겨 적은 공식 목표·기능 요구사항 기준이다.

## 요구사항별 상태

전체 항목의 재대조 결과는 [요구사항 표](requirements.md)에 기록했다. 아래는 핵심 항목 요약이다.

| 항목 | 판정 | 근거·한계 |
|---|---|---|
| 저장소·브랜치·status·diff·staged·미추적·변경 없음 | 모의/로컬 통과 | 임시 저장소 테스트 및 자체 변경 수집. 미추적은 파일명만 전송 |
| 안전한 Git subprocess | 통과 | 인수 목록, 셸 미사용 |
| `CODYSSEY_API_KEY`, REST, JSON, 정상 인증 | 실제 실행 성공(사용자 제공) | 지정 URL·모델로 두 명령 성공; 오류 경로는 모의 테스트 |
| 모델·temperature·max_tokens | 모델 실제 성공, 선택 파라미터 모의 통과 | `gpt-5-mini` 정상 응답 확인. 코디세이의 `temperature`·`max_tokens` 지원은 미검증 |
| `commit` 제목·본문 선택·길이·출력 | 실제 실행 성공(사용자 제공) | 제목과 본문의 변경 정확성을 사용자가 확인. 길이 경계는 모의 테스트 |
| `pr` 제목 80자·Why/What/How to Test 불릿 | 실제 실행 성공(사용자 제공) | 제목과 세 섹션 내용을 사용자가 확인. 길이·불릿 경계는 모의 테스트 |
| 테스트 수행 사실 날조 방지 | 부분 충족 | How to Test를 권장 명령으로 교체, Why/What의 대표적 성공 주장 차단. 모든 의미적 허위 주장은 사람이 확인해야 함 |
| 기본 안전 모드·마스킹·전송 제한 | 모의 통과 | 알려지지 않은 비밀 형식은 탐지 보장 불가 |
| 실제 AI API 연동·응답 평가 | 사용자 제공 결과로 충족 | 2회 정상 응답 및 변경 정확성 확인; Codex의 독립 재실행은 없음 |
| GitHub 반영 | 통과 | 기존 제출 커밋 `268fa7ba0a404e26b34dc9890d123f0631c93721`의 원격 일치 확인; 이번 갱신도 push 후 재확인 |
| README·Stage 학습자료·실행 기록 | 작성 | 소스 함수·명령과 대조 |
| 공식 B3-2 원문과 대조 | **미완료** | 통합 지시서와는 대조했으나 별도 공식 평가 원문 미확보 |
| macOS 실행 | 실제 실행 성공(2026-11-25 Owner) | Python 3.9.6. commit·pr·변경 없음·stdout/stderr 분리 확인 |
| 실제 HTTP 오류 처리 | 실제 400 관찰(2026-11-25 Owner) | 메시지·요청 횟수 확인. 400의 원인은 미확인 |

## 오류·보안 검증

저장소가 아닌 디렉터리, 변경 없음, 미추적/스테이징/추가 편집, 키 누락, 모의 401·네트워크 실패·잘못된 응답, 제목 길이, PR 필수 불릿, 이메일·토큰 마스킹, `.env` 경로, 불완전한 개인키 블록, 안전 모드 해제 차이를 테스트했다. 자체 코드 변경을 모의 검증할 때 테스트 파일의 개인키 시작 표지가 안전 모드에 걸려 전송이 중단됐다. 이 동작을 성공적인 차단으로 기록하고, 테스트 파일을 커밋한 뒤 남은 실제 변경분에 대해 모의 생성 검증을 다시 수행했다.

## 남은 미검증 항목

1. B3-2 공식 평가 원문과의 직접 대조. 현재 대조는 사용자가 제공한 통합 지시서 기준이다.
2. 코디세이 공급자에서 `temperature`와 `max_tokens`를 지원하는지 여부. 필요할 때 공식 문서로 확인한다. 이를 검증하려고 유료 요청을 추가하지 않는다.
3. 안전 모드가 실제 전송 문맥의 모든 민감정보를 가렸는지 여부. 자동 패턴 검사에는 한계가 있으므로 외부 전송 전 diff의 사람 검토가 계속 필요하다.
4. 실제 AI가 생성한 제목을 Git 커밋에 사용한 기록. 실제 초안은 확인됐지만 적용 커밋은 보고되지 않았다.
5. 2026-11-25 첫 HTTP 400의 정확한 원인(키 재입력 후 200으로 바뀜).
6. 2026-11-25 stdout·stderr 분리 실행의 종료 코드, clone SHA, commit·pr 호출의 원본 응답 JSON.
7. Python 3.10에서의 실행. 실제 실행은 3.14.6(Windows)과 3.9.6(macOS)에서 확인됐다.

통합 지시서의 핵심 실행 경로와 실제 API 정상 응답은 확인됐으며, 별도 공식 평가 원문이 없으므로 **공식 요구사항 전체 완료 판정은 보류**한다.
