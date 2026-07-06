# Git

버전 관리 시스템(VCS) 학습 정리.

[task02](./task02/)는 팀 협업 흐름(fork → clone → PR → merge)을 연습하며 작업한 Todo 예제이다.

## 버전 관리 시스템

원하는 시점(버전)으로 이동할 수 있으며,
각 버전별로 여러 개발자가 협업할 수 있는 최적의 환경을 제공하는 시스템(체계, 약속).

### SVN

- 작업 내역 커밋 시, 변경사항과 히스토리가 즉시 서버로 전송되기 때문에 편하다.
- 또한 간단한 설치와 사용 방법으로 별도의 교육 없이도 초보자가 쉽게 사용할 수 있다.
- 하지만 원격 저장소(SVN 서버)를 필요로 하며, 서버 간 버전 관리 및 복구가 힘들다.

### Git

- SVN이 가지고 있던 클라이언트와 서버 간의 버전 관리 문제를 많이 보완해준 시스템이다.
- 서버뿐만 아니라 로컬에서도 버전 관리가 가능하며, 로컬이 서버가 될 수도 있고 서버가 로컬이 될 수도 있다.
- 브랜치라는 개념을 사용해서 개발자가 마음대로 로컬 환경에서 커밋과 버전 관리가 가능하다.
- 브랜치를 어떻게 나누고 합칠지 정한 전략을 **브랜치 전략**이라고 하며, 대표적으로 **git-flow**가 있다. 브랜치 전략은 회사와 프로젝트마다 다르다.

## 저장소의 종류

- **로컬 저장소(local)** : 개인 전용
- **원격 저장소(remote)** : 서버 전용

## 초기 설정

```bash
git config --global user.name "이름"
git config --global user.email "이메일"
git config --list       # 스크롤 형태로 나오면 q 로 빠져나가기

git config --global -e
```

### VIM editor

```
i              # INSERT MODE
내용 작성
esc
:wq
```

```bash
git config --global --list
```

## 로컬 작업

```bash
git init
# 작업 진행
git status
git add .
git commit
```

기존 파일을 수정하거나 삭제한 경우엔 `git commit -am` 옵션으로 add 와 commit 을 한 번에 할 수 있다.

```bash
git status
git log --pretty=oneline
git log --oneline
```

## 버전 이동

```bash
git log --oneline
git checkout <커밋 ID>
```

버전을 이동한 다음 작업은 절대 불가.
해당 버전에서 작업하고 싶다면 브랜치를 따서 이동 후 작업한다.

## 브랜치 생성 및 이동

```bash
git checkout -b <브랜치명>    # 새롭게 만들고 이동
git checkout <브랜치명>       # 기존에 있는 브랜치로 이동
```

## 병합

받을 곳으로 이동해서 가져올 브랜치를 작성한다.

```bash
git merge <가져올 브랜치명>
```

1. **fast-forward**
   하나의 브랜치에서만 작업(커밋)하면 fast-forward.

2. **merge**
   각 브랜치에서 각자 작업(커밋)하면 일반 merge (새로운 버전으로 생성).

3. **conflict**
   각자 같은 파일을 수정하고 merge 하면 충돌 발생.
   - 되돌릴 때 : `git merge --abort`
   - 해결할 때 : 충돌난 파일을 열어서 1가지 선택 후 commit

## 원격 서버 연결

```bash
git remote add <이름> <URL>
git remote -v

# 작업
git add .
git commit -m ""
git push -u <이름> <브랜치명>
git branch -vv
```

### 서버 작업 불러오기

```bash
git fetch
git diff --stat origin/master
git merge origin/master
```

fetch + merge 는 `pull` 로 사용하자.

```bash
git pull origin master
```

## 입사 첫 날

```bash
git clone -b <브랜치명> <URL> <clone 받을 경로>

# 예시
git clone -b master <URL> .
git clone <URL> .
```

## Organization

### 팀장
- Organization 레포지토리 생성
- 작업
- push
- 팀원 초대

### 전원
- fork

### 팀원
- clone
- 작업
- add
- commit
- push
- PR

### 팀장
- merge

### PR 요청자 제외 전원
- sync
- pull
