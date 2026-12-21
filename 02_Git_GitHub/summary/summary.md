# Git·GitHub 기초 및 버전 관리

> 작성일: 2026년 12월 21일 · 작성: 이참 ([@ketchup0211](https://github.com/ketchup0211))
> SeSAC 의료데이터 기반 AI·Computer Vision 개발자 양성과정

---

## 1. 오늘 배운 내용

- 터미널과 셸, 기본 명령어 (pwd, ls, cd, mkdir, touch)
- Git 초기 설정(git config)과 저장소 만들기(git init)
- Git의 세 영역(작업 폴더·스테이징 영역·저장소)과 파일 상태
- 커밋 만들기와 기록 보기 (add, commit, log, diff)
- 커밋 단위·해시값과 커밋 메시지 컨벤션
- 되돌리기(restore, reset, revert)와 .gitignore
- GitHub 원격 저장소 (remote, push, clone, fetch·pull)

![Git의 세 영역과 파일 상태](./images/git_three_areas.png)

### 🎮 직접 눌러 보며 이해하기

[![Git 놀이터](https://raw.githubusercontent.com/ketchup0211/git-playground/main/preview.png)](https://ketchup0211.github.io/git-playground/)

👉 **[Git 놀이터 열기](https://ketchup0211.github.io/git-playground/)** · [코드](https://github.com/ketchup0211/git-playground)
add·commit·push·pull, 브랜치 만들기·전환·병합, 충돌 해결까지 버튼으로 눌러 보며
커밋 그래프와 파일이 옮겨 가는 모습을 직접 볼 수 있습니다.

```mermaid
flowchart LR
  W["작업 폴더<br/>Working Directory"] -- "git add" --> S["스테이징 영역<br/>Staging Area"]
  S -- "git commit" --> L["로컬 저장소<br/>.git"]
  L -- "git push" --> R[("원격 저장소<br/>GitHub")]
  R -- "git pull / clone" --> L
  S -. "git restore --staged" .-> W
```

**pull로 합쳐지는 과정**

```mermaid
%%{init: {'gitGraph': {'rotateCommitLabel': false, 'mainBranchName': 'main(내 컴퓨터)'}} }%%
gitGraph
  commit id: "A"
  commit id: "B"
  branch GitHub
  checkout GitHub
  commit id: "C"
  checkout "main(내 컴퓨터)"
  commit id: "D"
  merge GitHub id: "E"
```

- A·B: 내 컴퓨터와 GitHub에 함께 있는 커밋
- C: GitHub 웹에서 고친 커밋 / D: 그사이 내 컴퓨터에서 만든 커밋
- E: `git pull`로 둘을 합친 커밋(merge). 이후 push 하면 GitHub도 같아집니다.

**스스로 확인해 보기** (누르면 답이 열립니다)

<details><summary>Q1. git add 후 git diff를 쳤는데 아무것도 안 나와요. 왜일까요?</summary>
변경이 이미 스테이징 영역으로 옮겨졌기 때문입니다. <code>git diff --staged</code>로 확인합니다.
</details>
<details><summary>Q2. 파일을 고치고 바로 push 하면 GitHub에 올라갈까요?</summary>
올라가지 않습니다. push로 주고받는 단위는 파일이 아니라 커밋이라, 먼저 add → commit 해야 합니다.
</details>
<details><summary>Q3. push가 rejected 됐어요. 어떻게 해야 할까요?</summary>
GitHub에 내가 아직 받지 않은 커밋이 있다는 뜻입니다. <code>git pull</code>로 먼저 받은 뒤 다시 push 합니다.
</details>
<details><summary>Q4. .gitignore에 적었는데 파일이 계속 추적돼요.</summary>
이미 커밋한 파일이기 때문입니다. <code>git rm --cached 파일</code>로 추적에서 빼야 하고, 과거 커밋에는 남아 있습니다.
</details>
<details><summary>Q5. 이미 push한 커밋을 되돌리려면 reset과 revert 중 무엇을 쓸까요?</summary>
revert입니다. reset은 기록을 지워서 팀원의 기록과 어긋나고, revert는 취소하는 커밋을 새로 더합니다.
</details>

## 2. 핵심 개념

| 개념 | 뜻 |
| --- | --- |
| 저장소 | Git이 변경 기록을 관리하는 폴더. `git init`으로 `.git`이 생긴다 |
| 스테이징 영역 | 다음 커밋에 담을 변경만 골라 두는 곳 |
| 커밋 | 그 순간 저장소 전체의 스냅샷. 해시값으로 가리킨다 |
| HEAD | 지금 보고 있는 커밋. `HEAD~1`은 바로 이전 커밋 |
| 브랜치 | 커밋이 쌓이는 작업 줄기. 기본 이름은 main |
| origin | 원격 저장소 주소에 붙이는 관례적인 별명 |
| .gitignore | Git이 무시할 파일과 폴더를 적는 파일 |

## 3. 실습 내용

- 수업에서 공유받은 템플릿으로 이 저장소(Computer-Vision-with-SeSAC)를 만들고,
  내 컴퓨터에 clone했습니다.
- 연습용 저장소 `git-practice`에서 아래 흐름을 직접 실습했습니다.
  (원격 저장소는 연습 후 비공개로 전환)

```txt
$ git log --oneline
0cf6860 docs: gitignore 내용 추가
dfcff81 add: self-introduce file
e1762c4 mod: write-down today's goal
487c427 add: test-file
```

| 단계 | 한 일 |
| --- | --- |
| 1 | `test.md`를 만들고 첫 커밋 |
| 2 | `test.md`에 오늘의 목표를 적고 다시 커밋 (Untracked → Staged → Unmodified → Modified 흐름 확인) |
| 3 | `about-me.md` 자기소개 파일 추가 |
| 4 | `private-memo.txt`, `local.env`, `data/`를 만들고 `.gitignore`로 제외 (`private-memo.txt`, `data/`, `*.env`) |
| 5 | `git remote add origin`으로 GitHub 원격 저장소에 연결하고 `git push origin main` |

![로컬 저장소와 원격 저장소](./images/git_remote.png)

## 4. 새롭게 알게 된 점

- push와 pull로 주고받는 단위는 파일이 아니라 커밋입니다.
- 해시값에는 부모 커밋의 해시가 들어가서, 과거 커밋 하나를 고치면 이후 모든 해시가 바뀝니다.
- reset은 기록을 지우고 revert는 취소 커밋을 더합니다. 이미 push한 커밋은 revert로 되돌립니다.
- .gitignore는 아직 Git이 모르는 파일에만 효과가 있습니다. 이미 커밋한 파일은
  `git rm --cached`로 빼야 하고, 과거 기록에는 그대로 남습니다.

## 5. 어려웠던 점

- 특별히 어려웠던 점은 없었습니다.

## 6. 추가로 공부할 내용

- 브랜치 전략, Pull Request, 충돌 해결 (이후 협업 과정)
- 데이터셋·모델 파일의 버전 관리: Git LFS, DVC
- GPU 서버 작업에 필요한 리눅스 명령어: ssh, chmod, grep

## 7. 수업 밖에서 더 찾아본 것

Windows 수강생은 Git Bash를, Mac 수강생은 터미널을 여는 것을 보고
둘이 무엇이 다른지 궁금해져 따로 찾아봤습니다.

- 터미널은 명령을 입력하는 '창'이고, 셸은 그 명령을 해석하는 '통역사'입니다.
  Git Bash는 Windows에서 유닉스 계열 셸과 명령어를 쓰게 해 주는 도구라 Mac에는 필요 없습니다.
- Mac이 Linux에서 갈라져 나왔다고 생각했지만, 둘은 유닉스를 닮은 형제였습니다.
  (macOS는 BSD 계열, Linux는 새로 만든 유닉스 계열) POSIX 표준 덕분에 명령어가 같습니다.
- AI 모델을 학습시키는 GPU 서버는 대부분 Linux로 돌아가서,
  터미널과 셸에 익숙해지는 것이 비전 AI의 기본기로 이어집니다.

![운영체제 계보](./images/os_family_tree.png)

## 8. 직접 정리한 내용 (Notion)

| 파트 | 링크 |
| --- | --- |
| 0. 터미널과 셸 | [🔗](https://app.notion.com/p/43d090237aeb81ba9ce6f2b33eefd2b2) |
| 1. 터미널 기본 명령어 | [🔗](https://app.notion.com/p/43d090237aeb818084fff497472b95c3) |
| 2. Git 설치와 설정 | [🔗](https://app.notion.com/p/43d090237aeb81af8642efb4eb01b722) |
| 3. 커밋과 버전 관리 | [🔗](https://app.notion.com/p/43d090237aeb8105ab0ada94d1b0c783) |
| 4. 커밋 단위와 해시값 | [🔗](https://app.notion.com/p/43d090237aeb8105b155c65054c5e9cf) |
| 5. 기록 보기 : git log, git diff | [🔗](https://app.notion.com/p/43d090237aeb8153927fca8d2a551874) |
| 6. 커밋 메시지 컨벤션 | [🔗](https://app.notion.com/p/43d090237aeb8105996bf5746ccb88b8) |
| 7. 되돌리기 | [🔗](https://app.notion.com/p/43d090237aeb812681b0c4fb1291c416) |
| 8. .gitignore | [🔗](https://app.notion.com/p/43d090237aeb81378199ea02c58ad2fa) |
| 9. GitHub와 원격 저장소 | [🔗](https://app.notion.com/p/43d090237aeb815e96d7d3a7a3fdda59) |

전체 목차: [Git & GitHub Basics](https://app.notion.com/p/43d090237aeb8155bc45f15793f39cb0)

---

## 참고 자료

- 새싹(SeSAC) 12월 21일 「Git·GitHub 기초 및 버전관리」 강의
- [Pro Git (한국어)](https://git-scm.com/book/ko/v2)
- [Git 공식 문서](https://git-scm.com/docs)
