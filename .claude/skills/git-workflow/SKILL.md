---
name: git-workflow
description: 이 저장소(개인 프로젝트)의 브랜치·커밋·푸시·PR·병합 절차. "커밋해줘", "PR 만들어줘", "이 작업 올려줘", "브랜치 만들어줘", "main에 합쳐줘", "첫 업로드 하자", "README 고쳐줘"처럼 Git·GitHub 작업을 요청받으면 사용.
---

# 개인 프로젝트 Git 작업 절차

규칙의 기준은 `docs/GIT_WORKFLOW.md`와 `AGENTS.md`. 이 스킬은 실행 순서만 담음. 규칙이 다르면 `docs/GIT_WORKFLOW.md`를 따르고 사용자에게 알리기.
첫 업로드면 `docs/처음_한_번.md`도 읽기.

## 0. 하지 않는 것
- 사용자가 요청하지 않은 커밋·푸시·병합
- `git push --force`, `git reset --hard`
- 비밀 파일(`.env`) 열기·출력·stage
- 실행하지 않은 확인을 "확인됨"으로 적기
- GitHub 이메일·아이디 추측 (필요하면 사용자에게 묻기)
- AI 도구 서명 줄(`Generated with …`, `Co-Authored-By: Claude …`) 붙이기

## 1. 현재 상태
```bash
git branch --show-current
git status
git diff --stat
```
- `main`에 변경이 있으면 작업 브랜치를 만들지 사용자에게 묻기 (오타·README 한 줄 같은 작은 수정은 `main`에서 바로 커밋해도 됨)
- 이미 작업 브랜치면 3번으로

## 2. 작업 브랜치
1. 이름 `<종류>/<영어-소문자-설명>` (이슈를 쓰면 `<종류>/#<이슈>-<설명>`, 종류: `feat` `fix` `exp` `refactor` `docs` `chore`)
2. 이름을 보여 주고 확인받은 뒤
```bash
git checkout main
git pull origin main
git checkout -b <브랜치>
```
- 커밋 안 된 변경은 `git checkout -b`로 그대로 가져가기, `stash`·되돌리기 안 함

## 3. stage 전 검사
```bash
git status --porcelain
```
아래가 있으면 **멈추고 사용자에게 알리기** (stage 안 함)
- `.env`(`.env.example` 제외), `*.keystore`, `*.jks`, `*.pem`, 키·토큰 파일
- 데이터·모델·결과: `*.mp4`, `*.pptx`, `db.sqlite3`, `staticfiles/`
- `__pycache__/`, 가상환경(`venv/`, `.venv/`), `CLAUDE.local.md`

`.gitignore`에 빠진 게 있으면 추가를 제안 (별도 `chore` 커밋).

## 4. 커밋
1. 바뀐 파일을 의미별로 묶은 계획을 사용자에게 보여 주기 (예: 패키지 추가 `chore` / 화면 추가 `feat` / README `docs`)
2. 묶음마다
```bash
git add <관련 파일만>
git diff --cached --stat
git commit -m "<종류>: <변경 내용>"
```
- 메시지는 한국어, 실제 diff에 있는 내용만, `git add .`·`-A` 안 씀 (첫 업로드는 `docs/처음_한_번.md`대로)

## 5. 확인 → 푸시 → PR 본문
1. `docs/GIT_WORKFLOW.md` 확인 표 중 실행 가능한 것 실행. 직접 못 하는 확인은 사용자에게 결과를 물어서 기록
2. 기능·실행 방법·폴더가 바뀌었는데 README가 그대로면 사용자에게 알리기
3. 푸시
```bash
git push -u origin <브랜치>
```
4. `.github/pull_request_template.md` 양식대로 **PR 제목과 본문을 만들어 사용자에게 보여 주기** (코드 블록으로)
5. 웹에서 할 일 안내: **Compare & pull request → base `main` 확인 → 붙여 넣기 → Create pull request → Files changed 확인 → Merge (merge commit) → Delete branch**
   - `gh`가 설치·로그인돼 있고 사용자가 원하면 `gh pr create --base main --head <브랜치> --title … --body-file …`

## 6. 병합 후
```bash
git checkout main
git pull origin main
git branch -d <브랜치>
```

## 7. README 작업
- `docs/README_작성법.md` 순서·요령을 따름
- README를 처음 쓰거나 소개·기능이 바뀌면 저장소 오른쪽 **About(한 줄 소개·Website)·Topics** 문구도 만들어 사용자에게 주기 (작성법 4번, 웹 ⚙에서 사용자가 입력하거나 `gh repo edit`)
- 그림은 `docs/images/`, 비밀값·개인 정보 금지, `{{ }}` 빈칸이 남지 않게
- 브랜치는 `docs/readme`, 커밋은 `docs: README …`

## 8. 보고
- 한국어, 결과 먼저: 브랜치, 커밋 목록, 푸시 여부, PR 본문, 실행한 확인과 못 한 확인
