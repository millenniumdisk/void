# Collection Of Git Commands

## Create
- `git init` - Initialize a project directory as a Git repository.

## Setup
- `git config --list` - Show Git configuration.
- `git config --global user.name "<name>"` - Set global name.
- `git config --global user.email <email>` - Set global email.

## Low Level Commands
- `git ls-files` - Low level command that shows all files in staging area.
- `cat <file> | git unpack-objects` - Low level command to unpack (delete pack file after unpacking) a pack file to objects folder (move the pack file to .git folder first then go inside .git folder).

## Staging
- `git add <filename>` - Add a file from working directory to staging area.
- `git add .` - Add all files from working directory to staging area.
- `git rm --cached <filename>` - Remove a file in staging area only.
- `git add <file1> <file2>` - Stage multiple files.

## Committing (Snapshotting)
- `git commit -m "<description>"` - Create a commit.
- `git commit -am "<description>"` - Automatically stage modified and deleted files to staging area and commit them.
- `git checkout <hash>` - Go to a commit.
- `git commit` - Create a commit and an editor will appear to enter description.

## Branches
`git branch <name>` - Create a new branch based on the current branch.
`git branch -d <name>` - Delete a merged branch.
`git checkout <branch>` - Go to a branch.
`git branch -D <name>` - Force delete a non-merged branch.
`git checkout -b <name>` - Create and checkout a branch.
`git branch -m <old_name> <new_name>` - Rename a branch.

## Merging Branches
- `git merge <arg1>` - Merge `arg1` branch into the current branch.

## Cloning
`git clone` - Clone a remote repository and create a new folder.

## Inspect
### Inspect Local Repository
- `git status` - Show status of Git repository.
- `git log` - Show commit history.
- `git diff` - Show old and modified versions of every changed file.
### Inspect Branch
- `git branch` - Show all local branches.
- `git branch -r` - Show all remote branches.
- `git branch -a` - Show all local and remote branches.
- `git branch -vv` - Show all tracking branches.
### Inspect Remote
- `git remote` - Show all remote servers for local Git repository.
- `git remote -v` - Show remote server URL for fetch and push operations.
- `git remote show <server>` - Show information about remote server (ex. `git remote show origin`). `server` is name of remote server.

## Interact With Remote Repository
`git checkout <remote_branch>` - Create a local tracking branch. `remote_branch` is name of the branch in remote repository.
`git fetch` - Download all updates from remote repository (use `git fetch -v` for verbose fetch.).
`git pull` - Start fetch operation and then merge (use `git pull -v` for verbose pull) remote branch into current local branch (fast forward merge or three way merge).
`git remote prune <server>` - Remove stale remote branch (ex. `git remote prune origin`).
