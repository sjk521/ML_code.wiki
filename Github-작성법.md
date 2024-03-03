# Github Usage Example

Github에서 repository 만들기

Local 에서 코드를 저장할 폴더 열기

```
git clone [github 레포 주소] . #폴더에 새로운 폴더를 만들지 않고 현재 디렉토리에 넣으려면 . 추가

git remote update #원격 저장소의 모든 브랜치에 대한 최신 이력 정보를 확인하는 명령어입니다.
git pull #최신 이력을 내려받기

git switch -c dev # dev라고 하는 브랜치 만들기

git commit --allow-empty -m [comment] # allow-empty는 내용이 없어도 commit 해줌. 

git remote update #

git push 
#error - 내가 만든 branch가 원격 저장소에 없을 때 나오며 아래 코드가 나옴.
git push --set-upstream origin dev # 에러에서 시키는대로 하면 됨

git switch -c 'feat/draft'

git commit --allow-empty -m add_nothing3

git push
git push --set-upstream origin feat/draft

# PR 만들기
# Merge commit
# feat/draft 삭제

git remote update
git pull

git switch -c 'feat/new_branch'

git commit --allow-empty -m add_nothing6-8

git push
git push --set-upstream origin feat/new_branch

# PR 만들기
# Merge commit into dev
# feat/new_branch 삭제

git remote update
git remote update --prune # 가지치기. 원격 브랜치 중 참조불가능한 객체만 제거하는 작업.
# update process simply removes any remote-tracking names that exist in your repository, but no longer correspond to a branch name in the repository at remote.

# test server commit 발생
# PR에 대한 review : add server 1-4
# merge

git remote update
git pull # feat/test server의 add server 1-4

git rebase dev # feat/test server에 있는 내용을 dev로 합침
git push #
# fast forward 불가 에러 -- 내 시점이 더 이전이어서
git push -f # 강제로 push (test-server의 내용)

# PR : add notihing sorry 1-4
# Squash merge

git remote update
git remote update --prune # local에 있는 test server 제거
git pull

git commit --allow-empty -m 'test'
git push -f

# PR 승인
# feat/reset test 브랜치 생성됨
# add test1, add test 2 내용에 대한 commit 발생

git pull
git reset --hard HEAD~2 # 두칸 아래로 가기 : 내 시점 보다 위에 add test1, add test2 있는 상황

git commit --allow-empty -m 'test2' # 두칸 아래 시점에 test2 추가

git push 
# non-fast-forward error : 내 시점이 origin보다 과거이기 때문.
git push -f # dev 가장 상단에 test2를 강제로 추가

```

# Pull Request & Merge
### PR 만들기
base: 여기로 올리려고 함 (주의!) ← compare: 여기에 내가 작성한 코드

reviewers에 리뷰를 해줄 사람 추가

assignees에 나를 추가

### Merge 방식
+ merge commit : 

    + 기본이 Non fast forward. 기존 commit들을 가져가고, merge commit을 추가로 만듦. 그래서 한칸 되돌아가면 분기점으로 돌아감. 그러면 누가 작업한 결과를 되돌릴 때 어디까지가 누군지 알 수 있어서 좋음.

    + 코드로 하면 기본이 fast-forward인데, 그러면 합쳐지는 곳에 commit들을 다 가져감. —no-ff

+ squash merging : Commit message들을 하나의 message로 합침. (중간단계로 갈 수 없음)

+ rebase merging : 내가 만든 commit들을 모두 신규작성으로 가져온다.

# Rebase
git rebase [rebase 기준 branch] [rebase 할 branch]

git rebase [rebase 기준 branch] 만 입력하면 rebase 기준 branch를 기준으로 현재 branch의 내용들을 rebase 함.


# Git Graph 읽는 법

origin이 원격 저장소

dev | origin : 원격저장소의 dev

dev : local에 있는 dev

origin/HEAD : 원격 저장소의 HEAD

![Screenshot 2024-03-03 at 12.50.57 AM.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/7bab67f3-66f3-4be2-bd85-761e233233c9/5ac26b1b-2332-453e-bc9d-c13cee4a182d/Screenshot_2024-03-03_at_12.50.57_AM.png)
