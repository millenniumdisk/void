## Push

In VS Code, we can see in bottom left the number of commits we can push.

Git will ask for credentials if you haven't pushed to GitHub. Enter username and password for GitHub. Remote branch will point to new a new commit hash. Git will also update local tracking ref (might be `refs/remotes/origin/feature-1`).

Push changes in local branch to remote branch. Local branch must be a tracking branch.
```bash
git push
```

After push, remote branch will have one or multiple new commits.

Only in the first push is where Git will ask for credentials.

Push with `-v` option.
```bash
git push -v
```