# Update Tracking Statuses Of Local Branches

We want to update tracking statuses of branches if a remote branch is deleted.

1. Create a new branch in remote repository (maybe `temp` branch).
2. Check out the new remote branch locally with `git checkout <branch>` (use `git checkout temp` and a new local tracking branch with the same name will be created).
3. Delete remote branch `temp`.
4. Use `git fetch`.
5. Use `git branch -vv` (we will see that local branch `temp` is still tracking remote branch `temp`).
6. Update tracking statuses of local branches by using `git remote update <server> --prune` (ex. `git remote update origin --prune`).
7. Use `git branch -vv`.

A new local branch won't be created automatically.
1. Create a new remote branch.
2. If we don't see new remote branch in `git branch -a`, we need to fetch first.
3. Use `git fetch` (a new reference file will be created in `.git/refs/remotes/origin` folder).
4. Use `git branch -a`.
5. Use `git checkout temp` (new local branch is now a tracking branch and will track remote branch).
6. Use `git branch -a`.
7. Use `git branch -vv`.
8. Delete remote branch `temp`.
9. Use `git branch -a` (we will still see remote branch).
10. Use `git branch -vv` (we will still see local branch tracks remote branch).
11. Use `git fetch -v` (we will see all remote branches and `temp` branch is gone).
12. Use `git branch -vv` (local branch still tracks remote branch).
13. Use `git remote update <server>` (or `git remote update origin`).
14. Use `git branch -vv` (local branch still tracks remote branch).
15. Use `git remote update <server> --prune` (might be `git remote update origin --prune`) and we will see remote branch `temp` is deleted.
16. Use `git branch -vv` (we will see remote branch is gone so local Git repository now knows that remote branch is gone or deleted and we can create a remote branch again with setting an upstream with `git push --set-upstream <server> <branch>` or `git push --set-upstream origin temp` but now we can delete local branch).
17. Use `git checkout master`.
18. Use `git branch -D temp` (we will have an error with `git branch -d temp`).
19. Use `git branch -vv` to see the `temp` remote branch is gone and the `temp` local branch is also deleted.