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

## Stage Files
- `git add <filename>` - Add a file from working directory to staging area.
- `git add .` - Add all files from working directory to staging area.
- `git rm --cached <filename>` - Remove a file in staging area only.
- `git add <file1> <file2>` - Stage multiple files.

## Create Commits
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
- `git merge <branch>` - Merge the specified branch into the current branch.

## Cloning
`git clone <url>` - Clone a remote repository and create a new folder.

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

## Git Definitions
### Git
Git is a distributed version control system (VCS).

### Distributed
Distributed means that team members in a project got their own repository copy in their local computers.

### Version Control System
A VCS will track the project and all of project's previous versions in its own database.

### Reference
A reference is an address container. It doesn't hold the actual data but rather the location of where the data is stored. A reference can described as a pointer or bookmark.

### Working Directory
Working directory is the current workspace for the project where changes can be made.

### Staging Area
We add changes to the staging area in order to create commits in the Git repository. We also change the files in the staging area automatically when we want to go to a previous project version.

### Git Repository
Git repository can mean two things. The whole project folder in the computer can be called a Git repository. The hidden `.git` folder inside the project can also be called the Git repository.

### Branch
A branch is a reference on a commit. A branch will always be on the latest commit.

### Tracking Branch
A tracking branch is a local branch that is tracking a remote branch in remote repository.

### Stale Branch
A stale branch is a local reference on a remote branch in remote repository. It is stale because the remote branch is already deleted. The tracking branch isn't tracking anything anymore.

### Upstream Branch
If a local branch is a tracking branch then it means that the local branch is connected to a remote branch. The remote branch is an upstream branch.