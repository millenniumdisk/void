merging process

1. create new feature branch from main branch
2. make changes in the new branch and commit them
3. checkout main branch (receiving branch)
4. merge feature branch to the current receiving branch

use `git merge <feature-branch>` to merge a branch to main after checking out main branch

you need to test all changes in feature branch and only when you are happy with those changes, you can merge those changes into main branch

git will automatically define which merging technique to use, either fast forward merge or three way merge