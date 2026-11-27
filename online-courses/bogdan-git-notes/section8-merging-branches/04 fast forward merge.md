if we want to incorporate changes made in one branch into another branch

other branches are merged to main branch

when creating a branch from main, the last commit of main branch is the parent commit of the new branch's first commit

if you made new commits in the new branch and you are happy with the changes and you want to merge changes made in this new branch to main, main is called receiving branch and it receives changes from other branch

if there are no new commits in main branch after the commit where the new branch was created, fast forward merge is possible


if you want to merge new branch to main, you need to checkout main branch first and head will point to main

after merge, git will simply move the main pointer to point to the last commit of the new branch

git will not create any new commits

commits from new branch are now incorporated into main branch

history will become consistent or same with main branch and new branch

you can then safely remove new branch if you are not going to make any other changes in it

use `git branch -d <branch_name>` to delete the branch