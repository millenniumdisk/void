# Git Commands

## Initialize A Local Git Repository

- `git init` - Initialize project folder as Git repository.
- `git config --list` - Show Git configuration.
- `git config --global user.name "<name>"` - Set global name.
- `git config --global user.email <email>` - Set global email.
- `git config user.name "<name>"` - Set local name.
- `git config user.email "<email>"` - Set local email.

## Inspect

- `git status` - Show status of current local repository.

## Staging

- `git ls-files` - Show files in staging area (low level command).
- `git ls-files -s` - Show files in staging area in table format (low level command).
- `git add <filename>` - Add a file to staging area.
- `git rm --cached <filename>` - Unstage a file.
- `git add .` - Add all files to staging area.
- `git add -u` - Add previously tracked files to staging area.

## Committing

- `git commit -m "<description>"` - Create a commit.
- `git log` - Show commits history.
- `git checkout <hash>` - Checkout a commit.

## Branches

- `git branch` - Show all local branches.
- `git branch <branch>` - Create a new branch based on current branch.
- `git branch -d <branch>` - Delete a merged branch.
- `git checkout <branch>` - Checkout a branch.
- `git branch -D <branch>` - Force delete a non-merged branch.
- `git checkout -b <branch>` - Create and checkout a branch.
- `git branch -m <old_name> <new_name>` - Rename a branch to a new name from an old name.

## Clone A Remote Repository

- `git clone <url>` - Creates a new folder with contents based on a remote repository (includes `.git` folder).

## Merge Branches

- `git diff` - Show old and new version of a file.
- `git merge <branch>` - Merge a specified branch into the current branch (when in conflict, `git merge --abort` is an option to stop merge).

## Interact With A Remote Repository

- `git remote` - Show remote server for local repository.
- `git remote -v` - Show URLs for fetch and push operations.
- `git branch -a` - Show all local and remote branches.
- `git branch -r` - Show all remote branches.
- `git branch -vv` - Show tracking branches.
- `git checkout <branch>` - Create a local tracking branch by specifying the name of remote branch.
- `git branch -d <branch>` - Delete local tracking branch.
- `git remote show <server>` - Show remote repository information.
- `git fetch` - Fetch from remote repository (`git fetch` is the same with `git remote update`).
- `git fetch -v` - Fetch with detailed output.
- `git remote prune <server>` - Remove stale remote branch or deleted remote branch (after using the command, we can delete the local branch).
- `git pull` - Fetch from remote repository and then merge the remote branch into the current local branch.
- `git pull -v`- Pull with detailed output.
- `git push` - Push changes in local branch to remote branch.
- `git push -v` - Push with detailed output.
- `git push -u` - Create a remote branch based on current local branch.
- `git push --set-upstream <server> <branch>` - Create a remote branch based on current local branch.
- `git push -u <server> <branch>` - Create a remote branch based on current local branch.
- `git push -v -u <server> <branch>`
- `git remote update <server> --prune` - Update tracking statuses of local branches if a remote branch is deleted.
- `git remote update <server>`
- `git push <server> -d <branch>` - Delete remote branch With local terminal.
- `git show-ref` - Show remote And local refs.
- `git show-ref <branch>` - Show local and remote references for a specific branch.