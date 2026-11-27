# Show Remote And Local Refs

Show all references for local and remote.
```bash
git show-ref
```

If a branch have `refs/heads` then that's a local branch.
If a branch have `refs/remotes/origin` then that's remote branch in remote repository while the other is remote HEAD.

Local refs can be inspected with `ls .git/refs/heads`.
Remote refs can be inspected with `ls .git/refs/remotes/origin`.
Using `git show-ref` is faster.

Compare references for a specific branch (ex. `git show-ref master` to see references for master branch). Local and remote references for a branch will appear.
```bash
git show-ref <branch>
```

If we make changes in local branch and create a commit. We can see the local and remote branch references become different.
1. Make changes in local branch (`br1`).
2. Stage changes.
3. Create a commit.
4. Use `git show-ref br1` (local and remote branch will have different references).
5. Use `git log` (using `git log` can also show differences).
6. Use `git push -v`.
7. Use `git show-ref br` (local and remote branch will have the same references).
