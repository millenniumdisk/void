# Create A Tracking Branch

Let's say there is a remote branch but no local branch as tracking branch.

Create tracking branch:
1. Use `git branch -vv` to see tracking branches.
2. Use `git branch -a` to see branches in remote repository.
3. Use `git checkout <branch>` to check out the branch in remote repository (ex. `git checkout br1`) and then check with `git branch -vv`.

We will get a message that the local branch will track remote branch in `origin`.