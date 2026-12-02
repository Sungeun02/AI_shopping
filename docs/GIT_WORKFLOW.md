# Git 작업 규칙·순서 (개인 프로젝트)

혼자 하는 프로젝트라 규칙은 이 파일 하나에. 처음 한 번 할 일은 `docs/처음_한_번.md`, AI 도구 규칙은 `AGENTS.md`.

## 규칙

### 브랜치
| 브랜치 | 역할 | 직접 push |
| --- | --- | --- |
| `main` | 항상 실행되는 안정 버전 | 하지 않음 (작업 브랜치 → PR로) |
| 작업 브랜치 | 기능·수정 하나, `main`에서 만들고 병합 후 삭제 | 함 |

- 혼자여도 PR로 합치면 "언제 무엇을 왜 바꿨는지"가 기록으로 남음 (포트폴리오에서 보기 좋음)
- 아주 작은 수정(오타, README 한 줄)은 `main`에 바로 커밋해도 됨 — 대신 확인은 하고
- 병합 방식: **Create a merge commit**

### 브랜치 이름
```text
<종류>/<짧은-설명>          예: feat/login-screen
<종류>/#<이슈번호>-<설명>    이슈를 쓸 때만, 예: fix/#3-crash-on-start
```
| 종류 | 용도 |
| --- | --- |
| `feat` | 기능 추가 |
| `fix` | 오류 수정 |
| `exp` | 실험 (모델·데이터·성능 비교) |
| `refactor` | 동작 그대로 구조 정리 |
| `docs` | 문서 (README 포함) |
| `chore` | 설정·패키지·정리 |

### 커밋 메시지
```text
<종류>: <변경 내용>
```
```text
feat: 로그인 화면 추가
fix: 비밀번호가 틀려도 넘어가던 문제 수정
docs: README에 실행 방법 추가
```
- 관련 파일만 stage (`git add .` 지양), 의미가 다른 변경은 커밋 분리
- 실제 diff에 없는 내용은 쓰지 않기
- AI 도구 서명 줄(`Generated with …`)은 붙이지 않음

### 확인 (자동 테스트 대신)
| 영역 | 확인 |
| --- | --- |
| 서버 설정 (`ai_shopping/`, `accounts/`) | `python manage.py check` |
| 전체 실행 (Docker) | `docker compose up --build` 후 http://localhost:8000 접속 |
| 화면 (`templates/`, `static/`) | 브라우저에서 해당 화면 직접 확인 |

### 올리면 안 되는 것
- **비밀**: `.env`, 키·비밀번호·토큰 → 설정은 `.env.example`(값 비운 예시)만
- **큰 파일**: 발표 자료(PPT·PDF), 시연 영상, `db.sqlite3` → 따로 백업 (개인 PC). `ml_models/`의 작은 모델 파일은 실행에 필요해서 올림
- **개인 환경**: `__pycache__/`, 가상환경(`venv/`, `.venv/`), `staticfiles/`, `CLAUDE.local.md`
- 실수로 올렸으면 키는 발급한 곳(콘솔)에서 삭제 후 새로 발급 (파일만 지워도 기록에 남음)

## 매번 쓰는 순서

### 1. 최신 main 받기
```bash
git checkout main
git pull origin main
```

### 2. 작업 브랜치 만들기
```bash
git checkout -b feat/login-screen
```

### 3. 작업 중 확인
```bash
git status
git diff
```

### 4. 관련 파일만 stage → 커밋
```bash
git add src/login.tsx src/api/auth.ts
git diff --cached --stat        # 비밀·큰 파일 없는지
git commit -m "feat: 로그인 화면 추가"
```

### 5. 푸시
```bash
git push -u origin feat/login-screen
```

### 6. PR + 병합 (GitHub 웹)
1. **Compare & pull request** → **base `main`** 확인
2. 양식 채우기 → **Create pull request**
3. **Files changed**에서 비밀·큰 파일 없는지 확인
4. **Merge pull request → Create a merge commit** → **Delete branch**

### 7. 병합 후 정리
```bash
git checkout main
git pull origin main
git branch -d feat/login-screen
```

### 8. 제출·발표·공개 전
- README가 지금 코드와 맞는지 (실행 방법, 스크린샷, 폴더 구조) — `docs/README_작성법.md` 5번 체크
- 저장소 오른쪽 About·Topics가 채워져 있는지 (`docs/README_작성법.md` 4번)
- 필요하면 태그
  ```bash
  git tag v1.0
  git push origin v1.0
  ```

## 하지 않기
- `git push --force`, `git reset --hard` (기록이 사라짐)
- 공용 컴퓨터에서 GitHub 로그인
- 확인 안 된 상태로 "됨"이라고 PR 작성
