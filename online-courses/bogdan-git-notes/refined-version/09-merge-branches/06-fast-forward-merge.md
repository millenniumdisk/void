# Fast Forward Merge

Git only moves the branch pointer of the receiving branch to point to the feature branch's latest commit. No new commits will be created.

Fast forward merge happens when the receiving branch have no further commits at the time when the other branch that will be incorporated to it was made.

## Try Fast Forward Merge
If we want to merge a feature branch (`br1`) into a receiving branch (master or main branch):
1. Create new feature branch from the master or main branch.
2. Check out new feature branch.
3. Make changes in the new branch and commit them (test changes first before merging).
4. Check out the receiving branch.
5. Merge feature branch into the current branch or receiving branch (if feature branch is `br1` then use `git merge br1`).
6. You can delete the feature branch if you are not going to make any changes to it by using `git branch -d <branch>` (`br1` is feature branch so use `git branch -d br1`).

We will see that the receiving branch will point to a commit with a new hash instead of the old hash after merging.

Git will automatically determine what merging technique to use (fast forward merge or three way merge).