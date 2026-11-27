# Delete Remote Branch With Local Terminal

1. Create a new local branch (name can be `temp`).
2. Create a remote branch based on local branch with `git push -u <server> <branch>` (can be `git push -u origin temp`).
3. Delete remote branch with `git push <server> -d <branch>` (can be `git push origin -d temp`).

1. Use `git checkout -b temp`.
2. Use `git branch`.
3. Use `git branch -a` (no new remote branch is created yet).
4. Use `git push -u <server> <branch>` (can be `git push -u origin temp` where `-u` means `set upstream` or `create upstream`).
5. Use `git branch -vv`.
6. Use `git push <server> -d <branch>` (can be `git push origin -d temp` to delete remote repository and we will see remote branch is deleted message).
7. Use `git branch -a` (we will see remote branch is deleted).
8. Use `git checkout master`.
9. Use `git branch -D temp` to remove local branch.
10. Use `git branch -a` (local and remote branch are removed).

In GitHub, we can reload branch list to see new remote branch. We can see `even with master` means a branch matches master branch while `n commits ahead` means master is not up to date.