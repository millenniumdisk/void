# Show Remote Repository Information

Another way to see information about tracking branches and remote repository.

Show entire information about connection between local repository and remote repository.

Show information about remote server (ex. `git remote show origin`). `server` is name of remote server.
```bash
git remote show <server>
```
Command will show:
- URLs for fetch and push.
- Name of default branch in remote repository.
- List of all remote branches (see their status if tracked).
- Local branches configured for `git pull` (like a local `br1` will be merged to remote `br1` or remote branch will be merged into local branch).
- Local refs configured for `git push` (like a local `br1` will push changes to remote `br1`).

It means the local branches listed can be used for `git pull` and `git push` operations because they are tracking branches.

When we see `up to date`, it means local branch and remote branch are in sync or there are no changes in local branch and in remote branch.