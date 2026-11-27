# Pull From Remote Repository

There is a way to pull from remote repository without creating a new merge commit which will involve `git pull --rebase` or `git pull --ff-only` but that will be discussed later.

We want the changes in remote branch to be merged into local branch.

We need a tracking branch for `git pull`.

`git pull` is performed partially only locally in Git repository.

`git pull` only writes changes to one local branch.

`git pull` merges remote branch into current local remote branch.

`git pull` will do actions automatically.

`git pull` under the hood:
1. Automatically do `git fetch` and fetches all updates from remote repository and writes them into local repository (all new branches and all new commits in remote repository will be created in local Git repository)
2. Automatically do `git merge`. Merge is performed locally in local Git repository. We don't involve remote repository. All actions is done locally. Current local branch is the receiving branch. Feature branch is the corresponding remote branch. Git will merge remote branch into local branch.

`FETCH_HEAD` is the name used instead of name of remote branch (`git merge FETCH_HEAD` is done under the hood).

After `git merge`, remote branch is merged into local branch (fast forward or three way merge with new merge commit in local branch).

Staging area and working directory is updated after merge.

Current branch is the branch where remote branch is merged into.

Only one local branch is updated with `git pull`. Current local branch is updated.

Other local branches won't be updated.

## Pull Process
1. Check out local branch. Make sure it is a tracking branch (use `git branch -vv` to check).
2. Use `git pull`.

- `git fetch` will happen in the background.
- After fetching, Git updates FETCH_HEAD (a file in root of .git) that contains hash of last commits in remote repository for all tracking branches.
- Git merges (if both remote and local branch were changed, three way merge is used then a new merge commit will appear in local branch) remote branch into current branch (`git merge FETCH_HEAD` is done).

`git merge FETCH_HEAD` will look into FETCH_HEAD and find the corresponding remote branch and look for the hash of the last commit.

There is no pull operation that is done in the remote repository.

There is only fetch operation from remote repository.

`-v` is verbose option to see more details about pulling.
```bash
git pull -v
```

When pull happens, before fetching, local objects in current branch will be uploaded to remote repository and remote Git compares its objects in remote branch with yours that was sent in compressed format. Remote may not see any new files in local branch that are absent in remote branch. Git fetch will then happen.

## Pull
Use `git branch -a`.
Use `git branch -vv`.
Use `git remote show <server>` (might be `git remote show origin`).
Use `git fetch -v`.
Use `git pull`.
Use `git pull -v`.

`-v` is verbose option. We will see URL of remote repository we fetched from. If it is `up to date`, then there is nothing to update.
```bash
git fetch -v
```

Use `cd .git`.
Use `ls -la`.
Use `cat FETCH_HEAD`

FETCH_HEAD contains lines. Each line contains a hash of last commit, tag, name of remote branch and URL to remote repository. The first line is for the current branch and its tag is empty. The second line will have a tag of not-for-merge. In `git pull`, Git will fetch and then merge with `git merge FETCH_HEAD`. Git will find first branch without not-for-merge tag and merges it into current local branch.

## Pull With Fast Forward Merge
No new commits should be in current local branch.

1. Make changes in remote repository.
2. Use `git pull -v`, we can then see the old hash and new hash of the remote repository.

Git will update current local branch with a merge.

We can check with `git log`.

## Pull With Three Way Merge
Make changes in local branch.
In VS Code, the number `1` can appear in bottom left if we have changes that we can push to remote repository.
Make changes in remote branch in remote repository.
We can look at FETCH_HEAD with `cat .git/FETCH_HEAD`. We can see hash of latest commit in remote branch.
Use `git log`. We won't see new commit in remote branch because merge didn't happen yet.

Manual pull operation:
1. `git fetch -v`
2. `git merge FETCH_HEAD`

Git will ask us for description for merge commit which is a sign for three way merge. Just type `:wq` and enter to use default description.

Remote branch in remote repository will point to a different commit than local branch because we didn't push our changes to remote repository.