# Create A Remote Branch Based On A Local Branch

1. Create a new local branch named `br1`.
2. Make changes and commit them in new local branch.
3. Use `git push -u` to create `br1` remote branch based on local branch `br1`.

When creating a local branch, a remote branch won't be created automatically.

1. Use `git checkout -b <branch>` (ex. `git checkout -b br1`) to create a branch and switch to it.
2. Use `git branch`.
3. Use `git branch -r`.
4. Use `git branch -vv`.

Make changes in local branch.

1. Use `git log`.
2. Use `git branch -a`.

When we use `git push -v`, it will fail. It is because local branch `br1` don't have an upstream branch.

Local branch `br1` is also not a tracking branch.

Command (ex. `git push --set-upstream origin br1`) will create a remote branch. The remote branch will have the same name as the local branch. The remote branch will become upstream.
```bash
git push --set-upstream <server> <branch>
```

The command below is the same as the command above. Below is just a shorter version.
```bash
git push -u <server> <branch>
```

We can also use `-v`.
```bash
git push -v -u <server> <branch>
```

We will see that a new branch is created.
We will also see that local branch will track remote branch.
Local branch will become tracking branch.

Use `git branch -vv`.

After create a new commit, we only need `git push` to push changes since local branch is a tracking branch.