# AI 코딩 도구 규칙 (AI_Shopping)

Claude Code·Codex 같은 AI 도구가 이 저장소에서 작업할 때 지킬 규칙. Git 규칙·명령어는 `docs/GIT_WORKFLOW.md`.

## 1. 작업 전
1. 현재 브랜치와 상태 확인
   ```bash
   git branch --show-current
   git status
   git diff
   git diff --cached
   ```
2. `main`이면 작업 브랜치부터 (`<종류>/<설명>`), 아주 작은 수정은 사용자에게 물어보고 `main`에서
3. 고칠 파일과 그 파일을 부르는 쪽 먼저 읽기
4. 요청 범위 밖 수정·대규모 정리 금지
5. 기존 구조·이름·말투 따르기
6. 사용자가 "설명부터"라고 하면 설명 후 확인받고 코드 수정

## 2. 비밀·큰 파일
- `.env`은 **열지도, 출력하지도, stage하지도 않기**
- 키·토큰·계정 비밀번호도 같은 취급
- 데이터·모델·결과 파일 커밋 금지 (`.gitignore`)
- 비밀 파일이 diff·stage 목록에 보이면 작업을 멈추고 사용자에게 알리기

## 3. Git
- 커밋·푸시·PR·병합은 사용자가 요청할 때만
- 관련 파일만 stage (`git add .`·`-A` 금지), 커밋 메시지는 실제 diff 기준 (`<종류>: <내용>`)
- AI 도구 서명 줄(`Generated with …`, `Co-Authored-By: Claude …` 등)은 붙이지 않기
- `--force`, `reset --hard` 금지

## 4. 확인
| 영역 | 명령 |
| --- | --- |
| 서버 설정 (`ai_shopping/`, `accounts/`) | `python manage.py check` |
| 전체 실행 (Docker) | `docker compose up --build` 후 http://localhost:8000 접속 |
| 화면 (`templates/`, `static/`) | 브라우저에서 해당 화면 직접 확인 |

- 실행 못 한 확인은 이유와 함께 보고, 실패를 숨기거나 "확인됨"으로 쓰지 않기
- 실제 서비스에 영향이 가는 명령(실제 DB 쓰기, 알림 보내기, 배포)은 사용자 확인 후 실행

## 5. README
- 기능·실행 방법·폴더 구조가 바뀌면 `README.md`의 해당 절도 같이 고치기를 제안
- README에 비밀값·개인 정보(이메일, 비밀번호, 내부 주소) 넣지 않기

## 6. 보고
- 한국어, 결과 먼저
