# Fetch From Remote Repository

Let's say there is a new remote branch in remote repository.

`git branch -r` won't show the new remote branch.

Look for default origin remote server. Fetch remote changes and download them into local Git repository. Won't modify working directory and staging area. It won't merge any changes from a remote branch into local branch. Will not create any local branch. Updates FETCH_HEAD list.
```bash
git fetch
```

New Git objects like commits, blobs and trees from tracking remote branches in remote repository will be added in local Git repository but not merged to current local branch.
We can see URL used.
We can see a new remote branch is created in remote server origin.
Command can be used in any branch.

We can see what URL is used in fetching with `git remote -v`.

Use `git branch -vv` and we can see local branches are the same.

Use `git branch -r`, we can see new remote branch.

We need to use `git checkout` to create a local tracking branch (ex. `git checkout temp`).

Use `git branch -vv` again and `git remote show <server>` (might be `git remote show origin`).

Let's say we want to delete a remote branch in remote repository.

In GitHub:
1. Click `branches`.
2. Click `All branches`.
3. Click trash can icon in a branch (may be `temp`).

Use `git remote show <server>` again (might be `git remote show origin`).

We will see that remote branch `refs/remote/origin/temp` is stale.

We will use `git remote prune <server>` (might be `git remote prune origin`).

`origin/temp` will be pruned.

Remove stale remote branch.
```bash
git remote prune <server>
```

Use `git remote show origin` and we will still see local branch.

Use `git branch -vv` and we will see local branch `temp` but the remote branch is gone. We can create remote branch again with `git push` but we will not do any push.

Delete branch with `git branch -d temp`.

We will only see tracking branches when we use `git branch -vv` and `git remote show <server>` (might be `git remote show origin`).