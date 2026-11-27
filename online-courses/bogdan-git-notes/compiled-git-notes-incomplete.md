---
layout: post
title: Git Notes
---

# Git Notes

## Introduction
Git is a distributed version control system (VCS). Distributed means that team members in a project got their own repository copy in their local computers.

Git works offline and the repository is stored in the local computer.

## Remote Repository Hosting Services
A remote repository hosting service can be used when many team members are working on a project (or even if it is just a personal project you are working on alone) in order do the following:
- Update the project.
- Get the latest version of the project.
- Collaborate with other team members regardless of time, location or computer being used.
- Use the remote repository as backup in the event that the local repository is lost due to the local computer malfunctioning.

Git should be installed then the computer should be connected to the internet and an account in GitHub or GitLab is needed.

## Terminal Commands
Bash will be used. Bash (Bourne Again Shell) was released in June 8, 1989 and was written in C.

In Windows 11, `Desktop` folder can be found in `C:\Users\<name>` (ex. `C:\Users\millenniumdisk`) and `/` can be used in Git Bash instead of `\`.

- `.` is the symbol used for current directory.
- `..` is the symbol used for parent directory.
- Relative address is the location of the file or folder which is short and must be used relative to the current directory.
- Absolute address is the location of the file or folder which is complete and can be used regardless of current location.
- Hidden files or folders start with a dot (`.`) in their name.
- Using `start .` / `open .` (macOS) / `explorer .` will open the current folder in the file explorer.
- `start <filename>` / `open <filename>` (macOS) will open the file.
- Use `tab` key to autocomplete commands in the terminal. Press tab key twice to see choices. Can show available commands or possible directories in the incomplete command.
- Previously used commands can be navigated with up or down arrow keys.

### `pwd` Command
`pwd` will give us information on what is the current directory. `pwd` means print working directory.
```bash
pwd
```

### `ls` Command
`ls` and its options can be used to get information about different files and folders in a directory in different ways.

Options:
- `l` - Show output in a list (ex. `ls -l`).
- `a` - Include hidden files and folders in the output (ex. `ls -a`).

Options can be used in succession (ex. `ls -l -a`) or in combined form (ex. `ls -la`).
We can specify a path to see the files and folders in that address (`ls -la <path>`).

Show the files and folders in the current directory.
```bash
ls
```

### `cd` Command
`cd` can be used to move to a different directory.

Go to the root directory.
```bash
cd
```

Go to a specific directory (path can be an absolute or relative address).
```bash
cd <path>
```

Go back one level.
```bash
cd ..
```

### `touch` Command
Create a file.
```bash
touch <filename>
```

Create multiple files by separating the next filename with a space.
```bash
touch <filename1> <filename2>
```

### `mkdir` Command
Create a directory.
```bash
mkdir <directory>
```

Create multiple directories.
```bash
mkdir <directory1> <directory2>
```

### `rm` Command
Remove a file or empty directory.
```bash
rm <filename / directory>
```

Deleting a file inside a directory is possible (ex. `rm <directory>/<filename>`).

Remove multiple files.
```bash
rm <filename1> <filename2>
```

Remove multiple empty directories.
```bash
rm <directory1> <directory2>
```

Remove a non-empty directory.
```bash
rm -rf <directory1>
```

Remove multiple non-empty directories.
```bash
rm -rf <directory1> <directory2>
```

### `cat` Command
Show file contents.
```bash
cat <filename>
```

### `nano` Command
Edit a file. Use `ctrl + o` to save file and then `ctrl + x` to exit.
```bash
nano <filename>
```

Another way to save the file is by exiting right away and then when asked to save, press `y`.

### `echo` Command
Print a string.
```bash
echo "<string>"
```

Create a file. If the file already exists, overwrite it.
```bash
echo "<string>" > <filename>
```

Create a file. If the file already exists, append to it.
```bash
echo "<string>" >> <filename>
```

### `cp` Command
Copy a file where first argument is the source and second argument is the destination. If destination doesn't exist, create it (ex. `cp apple.txt orange.txt`).
```bash
cp <source> <destination>
```

Rename a file. If destination exists, overwrite it (ex. `cp apple.txt orange.txt`).
```bash
cp <source> <destination>
```

### `mv` Command
Move file or directory. Source and destination can be a filename, directory or path of where the file or directory is.

Rename a file (`mv quiz.txt exam.txt`).
```bash
mv <old_name> <new_name>
```

Rename a directory (ex. `mv videos movies`).
```bash
mv <old_name> <new_name>
```

Move a file (ex. `mv grocery.txt docs`).
```bash
mv <source> <destination>
```

Move a directory. Move `dir1` directory to `dir2` directory (ex. `mv f1 f2`).
```bash
mv <dir1> <dir2>
```

Move multiple files (`mv tuna.txt sardines.txt box`).
```bash
mv <file1> <file2> <directory>
```

Move multiple files with wildcard.
```bash
mv *.<file_extension> <destination>
```

Move and then rename file (ex. `mv cookie.txt container/chocolate.txt`).
```bash
mv <source> <destination>
```

### `find` Command
Find a file. There are a lot more ways to use `find`.
```bash
find <path> <options> <expression>
```

Find a specific file.
```bash
find <path> -name <filename>
```

Find all files with wildcard.
```bash
find <path> -name *.<file_extension_name>
```

Find regular files. `f` means file.
```bash
find <relative directory path> -type f
```

### `clear` Command
Clear terminal.
```bash
clear
```

### `man` Command
Show help (`ctrl + z` to close). Use `<command> --help` if `man` is not working. 
```bash
man <command>
```

### `exit` Command
Exit terminal.
```bash
exit
```

## `git init` Command
Initialize a project directory as a Git repository. Creates an empty `.git` folder inside the project directory. Affects current directory.

When we say Git repository, it can mean the whole project folder or the hidden `.git` folder inside the project directory.
```bash
git init
```

## `.git` Folder
There will be some folders that are empty inside the `.git` folder. `.git` folder will also have `config`, `description` and `HEAD` files. Don't modify the files in `.git` folder manually.

## `config` File
We can see contents of config file while inside `.git` folder. We will see default settings for Git configuration.
```bash
cat config
```

## `description` File
We will see description of repository.
```bash
cat description
```

## `HEAD` File
We will only see `ref: refs/heads/master` in the `HEAD` file.
```bash
cat HEAD
```

## Git Objects
There are four Git object types that Git stores in `objects` folder inside `.git`: `blob`, `tree`, `commit` and `annotated tag`.

## `objects` Folder
Git stores files independently in its `objects` folder inside `.git` folder. It is independent from your files in the file system. It is a separate database.

## Blob
Git stores any files (video, pictures or text files) with any file extension in blobs. A blob represents a single file. Used to store raw files. Blobs don't have filenames.

## Tree
Git stores information about folders with tree object type. A tree may be empty or contain files or other folders or a mix so a tree can have blobs or trees. A tree represents a folder. Filenames for blobs are in trees.

## Commit
We can store different project versions with the commit object type.

## Annotated Tag
A persistent text pointer to a specific commit.

## Management Of Blobs And Trees
We will use low level commands to manage blobs and trees.

Low level commands:
- `git hash-object`
- `git cat-file`
- `git mktree`

With `git hash-object`, we can create a new Git object.

With `git cat-file`, we can read Git objects.

With `git mktree`, we can create a new Git tree object.

## `git hash-object` Low Level Command
While inside the initialized Git repository or project folder, we will use a command.

Create a Git object inside the Git file structure. A new file will be in the `objects` folder.
```bash
`echo "Hello, Git" | git hash-object --stdin -w`
```

`--stdin` option means that `git hash-object` command will take its input from standard input and `|` means the output of the first command will be the standard input of the next command. A hash of the string will be shown in the output. `-w` will create the object.

## Hexadecimal
Hexadecimal or base 16 got 16 characters (0 to F). Base 10 format only got 10 characters (0 to 9). Binary or base 2 only got 2 characters (0 and 1).

## Generate SHA1 In Terminal
Use `man shasum` to know more about the command. `shasum` will generate hash from a string or file. The `-n` in `echo -n "Hello, Git"` won't generate newline at the end. `echo -n "Hello, Git" | shasum` will generate 40 hex characters. We need single quotes to use `!` in `echo -n 'Hello, Git!' | shasum`.

## `git cat-file` Low Level Command
`git cat-file` have many options and needs a hash.
Options:
- `p` - See the contents of the object.
- `s` - See the size of the object.
- `t` - See the type of the object.

See content of object by putting the hash or first four or more characters of the hash of the object (ex. `git cat-file -p b7aec520de`).
```bash
git cat-file -p <hash>
```

When looking for object type, we can get `blob` as output (ex. `git cat-file -t b7aec520de`)..
```bash
git cat-file -t <hash>
```

We might get `11` bytes from the object (ex. `git cat-file -s b7aec520de`)..
```bash
git cat-file -s <hash>
```

## `git hash-object` Low Level Command With A File
Create a `.txt` file first then check its contents with `cat file1.txt`. Go to the project folder with `.git` and then use `git hash-object ../file1.txt -w`.
Create a Git object inside `objects` folder inside Git repository based on a file.
```bash
git hash-object <filepath> -w
```

## Git Object Structure
A Git object got four fields: a `content`, `type`, `length` and `delimiter`. An example for each is `Hello, Git`, `blob`, `11` and `\0`. Git stores files in compressed binary format so `cat` command won't work. Hash is generated with `content` + `type` + `length`. `\0` is null character.

## Echo Option
Use `-e` option to interpret escaped characters (ex. `echo -e "blob 11\0Hello, Git"`) when `\0` can be seen in output when using `echo "blob 11\0Hello, Git"`.

## Tree Object Structure
Structure of tree is similar to blob but it got a type `tree` and it got information about `permissions`, `object type`, `hash` and `name` for each blob or tree inside it. Git will reuse the same objects and not create new objects since filenames are inside the `tree` object type.

## Permissions
Only directory and regular non-executable file permissions are common. We need permissions because root folder or project folder is a separate file system from Git repository (we can also use low level commands to create files in our project folder based on `objects` folder).

Permissions:
- `040000` - Directory permission.
- `100644` - Regular non-executable file permission.
- `100664` - Regular non-executable group-writeable file permission.
- `100755` - Regular executable file permission.
- `120000` - Symbolic link permission.
- `160000` - Gitlink permission.

## Create A Tree Object
While in the project folder with `.git` folder. `git mktree --help` will show description of command. Create `.txt` file first with the contents `100644 blob b7ae...   file1.txt` for the first line where `b7ae...` should be a complete hash and next is a tab character then filename. Second line is `100644 blob 4400...  file2.txt`.

Create tree based on a file. We will get hahs of object.
```bash
cat ../blueprint.txt | git mktree
```

## Three Areas Where Files Can Live In Git
Files in Git can live in `working directory` (project folder), `staging area` and `Git repository`.
- `Staging Area` - Prepares files from working directory to be inserted into Git repository. Staging area also prepares files taken from Git repository to be placed into the working directory. Putting files into staging area is required for all Git operations and it is between working directory and Git repository.

## `git ls-files` Low Level Command
Show all files that are in the staging area. If there is no output, it means that the staging area is empty.

Read contents of staging area. We will see filenames of files in the staging area.
```bash
git ls-files
```

Option `-s` will to make output be in table format. Permissions, hash, a digit and filename will be listed for each file. The digit can be `0` which means the files in the staging area are the same files in Git repository. It means those files were not modified.
```bash
git ls-files -s
```

## Root Tree
When nothing points to a Git tree object, it is the root tree in the Git repository or project folder.

## `git read-tree` Low Level Command
Get files from Git repository and put them in the staging area (ex. `git read-tree 3b95`). Arugment is a Git tree object.

Files from Git repository will appear in staging area.
```hash
git read-tree <hash>
```

## `git checkout-index` Low Level Command
Move files from staging area into working directory.

`-a` option, we can read all files in staging area and put them into working directory.
```bash
git checkout-index -a
```

We can use `ls` and `cat` commands to check files in working directory.

## Files In Three Areas
Same files can be in Git repository, staging area and working directory. It just means that no modification was made in the files.

## `git status` Command
Check status of Git repository. It will show current branch. We can also see changes (or added files) to be committed if we have some.

## Commit Git Object
Commit got the same structure as blob object. A commit got a `type`, `length` and `content`. Each commit got information about `author name`, `author email`, `description`, `parent` (pointer to parent commit) [optional], `hash` and `pointer to a specific tree`. Commits are used to store project versions. We can move to any project version by checking out a specific commit.

## `git config` Command
Set name and email that will be attached in commits. Can be set globally or per project. Usually set globally. The only thing that can be changed is the settings for your local computer.

Use `--global` option to set name and email globally. Don't use `--global` to set name and email per project but command must be used inside a Git repository.

Set a global name (ex. `git config --global user.name "Millennium Disk"`).
```bash
git config --global user.name "<name>"
```

Set a global email (ex. `git config --global user.email millenniumdisktte@gmail.com`).
```bash
git config --global user.email <email>
```

Read configuration of Git. `user.name` and `user.email` can be seen.
```bash
git config --list
```

## `git commit` Command With Description
There should be changes and those changes should be placed in the staging area then creating a commit is possible.

We can add description with `-m` option. We will see in what branch the commit is created. `root-commit` means it is the first commit and it doesn't have any parents. We will see its hash and description. Commit will have information about the author (who made changes), committer (who used commit command), time, time zone and description.

Create a commit in Git repository. Git will create objects if those objects are not yet in the `objects` folder.
```bash
git commit -m "<description>"
```

## `git log` Command
Show commit history.

## File Status
Files that are newly added in working directory are `untracked` files.

Tracked files are `modified`, `staged` and `unmodified`.

Untracked can change to tracked with staging.

Staged files will become unmodified with commit (we can say unmodified state is when a file is in Git repository, staging area and working directory).

Unmodified will change to modified when file is edited.

Modified files will become staged with staging.

A committed file can become untracked with untracking.

When an unmodified file became modified and it turned into staged state, it can be unstaged and will become unmodified.

An untracked that is staged can become untracked after unstaging.

## `git add` Command
Add files from working directory into staging area. New untracked files will become tracked.

Modified, newly added and deleted files will be affected by `git add`.

Stage a file from working directory (ex. `git add file1.txt`).
```bash
git add <filename>
```

Stage all files from working directory.
```bash
git add .
```

## Unstage A File
When a file is staged but not yet committed, it can be unstaged. File will be removed from staging area but it will not be removed in working directory.

Remove file from staging area (ex. `git rm --cached file1.txt`).
```bash
git rm --cached <filename>
```

## `git checkout` Command
Takes files from Git repository, puts them into staging area under the hood and then replaces the files in working directory. We can check out a commit or branch. With this command, we can go to old project versions. 

This command only moves the HEAD pointer.

We need to put the branch name to go to a branch.

Go to a branch (`ex. git checkout br1`). Only moves HEAD pointer to branch.
```bash
git checkout <branch>
```

We need to put the hash of the commit to go to a commit.

Go to a commit (`git checkout ba5e7c02ed`). Only moves HEAD pointer to commit.
```bash
git checkout <hash>
```

## Branch
A branch is just a pointer to a specific commit (a branch is like a bookmark on a commit that also automatically moves to the latest commit in it).

The default branch is `master` branch or `main` branch.

Sometimes the name of `master` is `release`.

A Git repository can have many branches.

Pointers for branches are in `.git/refs/heads` folder.

Branch names can't have spaces.

Going inside `.git` folder with `cd .git/refs/heads`, we can see one file named `master`. Using `cat master` will show the hash of a commit. It means master branch points to a commit.

## HEAD
Working directory can only be in one version of project at a time.

- HEAD is a reference to the currently checked out branch or commit (it points to current project version) so it automatically moves.
- HEAD is locally significant.
- File location is at `.git/HEAD`.
- Default pointer is `ref: refs/heads/master`.
- There is only one HEAD.

In `.git`, we can check contents of HEAD file with `cat HEAD`. We will see `ref: refs/heads/master` and when we use `cat ref: refs/heads/master`, we get hash of commit that the current branch points to.

## Deleted File State
Another file state is deleted. It is like modified state.

## `git commit` Command
`git commit` will open default editor to enter description and then a commit will be created.
```bash
git commit
```

Vim might be the default editor.
To enter insert mode press `i` key then type description.
To exit insert mode press `esc` key then type `:wq` to save file and exit (`w` is write and `q` is quit).

Using `cat .git/HEAD` will give `ref: refs/heads/master` which is the same as before.
Using `cat .git/refs/heads/master` will give a new hash because of new commit.

If we delete all files in working directory, stage and commit them, files won't be deleted in Git repository. Staging area will be empty but Git repository will keep all history.

## Detached HEAD State
Normally, HEAD points to a branch. Detached HEAD state is when HEAD points to a commit.

Checking out old commits won't show new commits in commits history.

Checking out commits instead of branch is not the preferrable way to change project version.

It is not reccommended to create new commits while in detached HEAD state. After creating a commit while in detached HEAD state and then checking out a branch, the commits created while in detached HEAD state will be lost and deleted automatically by Git and you won't be able to return to those commits.

## Why Do We Need Branches
Branches can be created when collaborating with other team members is needed. If you are working in `br1`, someone can work on a different `br2` branch at the same time.

It is possible that you are working in `br1` branch and another team member is also working on the same `br1` branch.

If master or main branch is the main project, a branch `br1` can be created so that changes in `br1` won't affect master or main branch.

We create branches so that different features can be developed at the same time.

When a feature is ready, tt will be tested and verified and then the branch with the feature can be merged to master or main or release branch.

Having multiple branches is like each having their own separate history line.

Use consistent branch names so making all branch names be descriptive is ok (ex. `refactor-main-menu`).

With branches, checking out other branches is easy because we only need to remember the branch name instead of a commit hash.

## Branch Management
List all local branches. Currently checked out branch will be marked.
```bash
git branch
```

Create a new branch based on the current branch (ex. `git branch br1`). Doesn't automatically checks out the new branch. Branch should have at least one commit.
```bash
git branch <name>
```

Delete a merged branch (ex. `git branch -d br1`). We can't delete a branch if it is current branch.
```bash
git branch -d <name>
```

Rename a specific branch and apply immediately (ex. `git branch -m br1 DEV-1532`).
```bash
git branch -m <old_name> <new_name>
```

Force delete a non-merged branch (ex. `git branch -D br1`).
```bash
git branch -D <name>
```

If branch name doesn't exist, create a branch based on the current branch and automatically check out the new branch.
```bash
git checkout -b <name>
```

Using `ls .git/refs/heads` will show branches.
Using `cat .git/HEAD` will show `ref: refs/heads/master` which is the same as before.
After changing branches with `git checkout`, `cat .git/HEAD` will show `ref: refs/heads/temp` because a branch like `temp` is the current branch.

## Public Repository
A public repository is a Git repository that can be viewed in a repository hosting service like GitHub or GitLab and we can always get the latest updated repository since it is public.

Author and committer can be different in a public repository.

We can clone a public Git repository to our local computer and then create local commits or local branches.

If we don't have write access to the public Git repository, we can't push to it.

## `git clone` Command
We can clone our own private remote repository or a public remote repository owned by others.

We want to clone a public repository so in GitHub's website go to Developers -> Explore -> Trending repos -> Collections -> Learn to Code -> `leachim6 / hello-world` to find a Git repository with different programming languages inside it.

Click the green `Code` button. Copy the URL (`Download Zip` won't include `.git` folder so we don't want it).

The URL can be:
`https://github.com/leachim6/hello-world.git`

Go to `Desktop`.

Clone a remote repository and create new folder. A new folder will be created. Local repository will be connected to remote repository. One branch will be created and it is the default branch in remote repository.
```bash
git clone <url>
```

## Merge Commit
If a commit is a `merge commit`, it means someone else has created a `pull request` and the author in the commit merged the pull request into a branch like master branch.

## Empty Objects Folder
In a public repository, the `objects` folder may only have `info` and `pack` folders. It is empty because the repository is optimized to save space. All Git objects are in the pack file (archived file) inside `pack` folder. The file with `.idx` inside `pack` folder is a file that contains index of Git objects. We can unpack the `.pack` file.

## `git upack-objects` Low Level Command
Unpack objects to `objects` folder. The `file` argument is the pack file. Output contents of pack file to the second command.
```bash
cat <file> | git unpack-objects
```

1. Move `.pack` file to `.git` folder (`.pack` file will disappear in `pack` folder).
2. Go to `.git` folder with `cd .git`.
3. Use `cat pack-a1a6323.pack | git unpack-objects`
4. Delete `.pack` file with `rm pack-a1a6323.pack` because we don't need it anymore (Use `rm -f pack-a1a6323.pack` to forcefully delete it if it won't work the first time).

## GitHub Desktop
`Fetch origin` button in GitHub Desktop will download all updates or latest changes in remote repository.

## Visual Studio Code
In most bottom left corner of Visual Studio Code, current branch name can be seen.

Revert changes by clicking `Discard Changes` on a file when in `Source Control: Git` in Visual Studio Code. File will return to original state.
There are file labels when using Visual Studio Code:
`M` - File is modified.
`D` - File is deleted.

## Source Control
When in Visual Studio Code, `Source Control: Git` will show old version and new version when the changed file is clicked before committing.

## Last Commit Of Remote Repository
We can see the last commit of a remote repository when there is a `origin/master` (`origin` means it is in remote repository and `master` is the remote branch name) and `origin/HEAD`.

## `git diff` Command
Use `git diff`. If there are no output, it means there are no changes.

If there are changes and changes are not yet staged and not yet committed, the command will show old and modified versions of every file that was changed.

Show sections of file `a` (old version) and file `b` (modified version).
```bash
git diff
```
The command will show `@@ -<n1>, <n2> +<n3>, <n4> @@` where `-` means old file and `+` means new file (ex. `@@ -3,6 +3,8 @@`).

Old File:
`n1` - Line number start.
`n2` - Total number of lines.
New File:
`n3` - Line number start.
`n4` - Total number of lines.

Comparison can be done with Visual Studio Code since using this command can be inconvenient.

## `git commit` Command With `-a` Option
Automatically stage `modified` and `deleted` files to staging area and commit them (ex. git `commit -a -m "Changed program1.py"` or `commit -am "Initial commit"`). Doesn't work on files that aren't `modified` or `deleted`.
```bash
git commit -a -m "<description>"
```

## Branch Merging
We can merge any branch into any other branch.

In most cases, other branches will be merged into master or main branch.

There are two ways merging is done: fast forward merge and three way merge.

To incorporate the changes made in a branch, we use merging so that the other branch will get the changes.

Merge branch into current branch (ex. `git merge br1`).
```bash
git merge <branch>
```

After merge, Git updates local staging area and working directory.

## Receiving Branch
It is the branch that will receive changes from another branch because of branch merging.

## Feature Branch
It is the branch that was created to develop a feature while at the same time not affecting the master or main branch when making changes.

Feature branch can be merged into a receiving branch which can be master or main branch.

## Fast Forward Merge
Git only moves the branch pointer of the receiving branch to point to the feature branch's latest commit. No new commits will be created.

Fast forward merge happens when the receiving branch have no further commits at the time when the other branch that will be incorporated to it was made.

## Try Fast Forward Merge
If we want to merge a feature branch (`br1`) into a receiving branch (master or main branch):
1. Create new feature branch from the master or main branch.
2. Check out new feature branch.
3. Make changes in the new branch and commit them (test changes first before merging).
4. Check out the receiving branch.
5. Merge feature branch into the current branch or receiving branch (if feature branch is `br1` then use `git merge br1`).
6. You can delete the feature branch if you are not going to make any changes to it by using `git branch -d <branch>` (`br1` is feature branch so use `git branch -d br1`).

We will see that the receiving branch will point to a commit with a new hash instead of the old hash after merging.

Git will automatically determine what merging technique to use (fast forward merge or three way merge).

## Ancestor Commit
Ancestor commit is a commit that is both in the feature branch and receiving branch.

## Three Way Merge
When there are new commits in the receiving branch (which can be master or main branch) and we want to merge a feature branch, three way merge will be used to avoid losing commits if fast forward merge is used.

In three way merge a new merge commit will be created. It will contain all changes. The new merge commit will be based on three commits and those commits are: the first nearest ancestor commit in receiving branch and feature branch, the latest commit in receiving branch and the latest commit of feature branch.

New merge commit will have two parents.

Commits can have two or more parents when merging multiple branches.

## Try Three Way Merge
1. Create new feature branch from the master or main branch.
2. Check out new feature branch.
3. Make changes in the new feature branch and commit them (test changes first before merging).
4. Check out master or main branch (receiving branch)
5. Make changes in the master or main branch and commit them.
6. Merge feature branch into the current branch or receiving branch (if feature branch is `br1` then use `git merge br1`).
7. When using `git merge br1`, Git will ask us for a commit description for new merge commit. It is ok to use default description. You can edit it if Vim is used with `I` to type then `Esc` to use `:wq` to save and exit file.
8. You can delete the feature branch if you are not going to make any changes to it by using `git branch -d <branch>` (`br1` is feature branch so use `git branch -d br1`).

Merge commit will become the last commit in receiving branch.

Three way merge preserves all history of changes.

## Sourcetree
In Sourcetree's Workspace, we can click on `File Status` to see the changes in files.

Double click on a commit to check it out.

## Merge Conflict
Merge conflicts won't appear when different files are changed in the feature branch and the receiving branch when merging.

Merge conflicts may appear when the same file or files are changed in both feature branch and receiving branch when merging.

Merge conflicts may happen when there are new commits in receiving branch after the feature branch is created.

If there are merge conflicts, merging will stop and Git will ask you to resolve conflicts.

Fix:
1. Resolve conflicts manually and decide which changes you want to keep in the merge commit. You can keep the changes from receiving branch (might be master or main branch), changes from feature branch or other changes (editing files with conflicts in any way is possible).
2. Stage changes after editing.
3. Commit changes.

Git will create merge commit.

## Try Merge Conflict
1. Create a feature branch (`br1`).
2. Make changes in feature branch.
3. Stage changes in feature branch.
4. Commit changes in feature branch.
5. Check out receiving branch (might be master or main branch).
6. Make modifications to the same files in the same places in receiving branch.
7. Stage changes in receiving branch.
8. Commit changes in receiving branch.
9. Merge (use `git merge br1`) feature branch into current branch (merge will be unsuccessful and using `git status` will show that there are unmerged paths while if `git merge --abort` is used then merge will be aborted).
10. Resolve conflicts manually (use Visual Studio Code or other editor).
11. Stage changes after resolving conflicts to mark conflicts as resolved.
12. Commit changes.

A new merge commit will appear.

While trying to resolve conflicts, in Visual Studio Code's `Source Control: Git`, we can see the files with conflicts and see both versions (a section only). The changes in receiving branch (`<<<<<<<`) will have `HEAD` and `Current Change` as labels while changes from feature branch will have the label of (might be `br1`) feature branch name (`>>>>>>>`) and `Incoming Change`. The changes are divided by `=======`.

We can click one of the following in the part that will have conflicts:
- `Accept Current Change`
- `Accept Incoming Change`
- `Accept Both Changes`

We can delete the entire section in the files with conflicts and write other texts.

In Visual Studio Code, using `Alt + Z` will show the content using word wrap.

When using `git ls-files -s`, we can see three numbered files for each file with conflicts where 1 is the common content, 2 is the one from receiving branch while 3 is the one from feature branch. When looking at working directory, it will combine the three files to show the common, change from receiving branch and change from feature branch.

## Resolve Merge Conflicts With `nano`
When using command line to resolve merge conflicts:
1. If the file with conflicts is small, `nano` can be used to edit the file (use `nano <filename>`).
2. When using `nano`, use `Ctrl + k` to delete a line.
3. If we only want the changes from the receiving branch, we can delete all lines (including the `<<<<<<<`, `=======`, `>>>>>>>` and then delete the empty lines made by newlines) except the text content from the receiving branch (master or main branch).
4. Save with `Ctrl + o`.
5. Press enter if filename is acceptable.
6. Use `Ctrl + x` to exit.
7. Use `git add <filename>` to stage the file with resolved conflicts (ex. if file is `file1.txt` use `git add file1.txt` and this will remove the other files with the same filename that are numbered in the staging area).

Use Visual Studio Code to make resolving merge conflicts easier instead of the command line to edit the files.

## Resolve Merge Conflicts With Visual Studio Code
1. In `Source Control: Git`, we can see the file with conflicts in `Merge Changes` section. If there are other files with resolved conflicts, we will see them in the `Staged Changes` section.
2. Decide what to keep. You can also delete the entire section with conflicts and write another version for the section of the file with conflicts. You can also just click one of the choices. If we want to keep the changes from the feature branch we select `Accept Incoming Change`.
3. Stage the file (only one version of the file that was resolved will be in the staging area).
4. Use `git commit` (there is no need to enter a description).
5. Git will show default description of commit and use `:wq` then enter to use default description (if you are not going to commit the merge, only remove file `.git/MERGE_HEAD`).
6. We can delete the feature branch (ex. if `br1` is feature branch then use `git branch -d br1`).

When inside the repository, use `cat .git/MERGE_HEAD`. We may see commit object from feature branch that we want to keep.

During merge process, Git will create another HEAD file named `MERGE_HEAD`.

Save the file.

## More On Remote Repository Hosting Services
You can create Git repositories on your local computer and then upload them to a remote repository hosting service.

If repository in the remote repository hosting service is a public repository, anyone can clone the repository and use it locally on their computer.

Private repositories on the other hand will only be visible to you or probably other team members or collaborators.

Remote Repository Hosting Services:
- GitHub
- GitLab
- Bitbucket

Having a remote repository will create a backup copy of your local Git repository.

If you accidentally deleted your local Git repository, you will be able to clone it from remote repository. Collaboration on the same remote repository is also possible.

Development can happen simultaneously with different branches on the same remote repository any time anywhere.

It is possible to also do code reviews, create pull requests, integrate automation build systems like Travis CI, etc.

## GitHub

Create a GitHub account.

Some operations we will do are:
- `fetch` from remote repositories.
- `pull` from remote repositories.
- `push` to remote repositories.

We need to use special tokens (not passwords).

We will create `personal access token` and use it later to interact with remote repositories.

### Classic Tokens
We will be using classic tokens.

In your GitHub account, go to Settings -> Developer settings -> Personal access tokens -> Tokens (classic) -> Generate new token -> Generate new token (classic).

Create any note for the token.

Set an expiration (like 90 days) on the token (reccommended so change tokens from time to time).

Put a check on `repo` for full control of private repositories and public repositories, read or write.

Click `Generate token` button.

Copy token and paste it somewhere safe (copy it now since it can't be copied later on).

We can also delete token later on.

### Fine-grained Token
We will not use fine-grained tokens.

In your GitHub account, go to Settings -> Developer settings -> Personal access tokens -> Tokens (classic) -> Generate new token -> Generate new token.

Add token name and set expiration.

You can specify repository access to `Public Repositories (read-only), `All repositories` (token will become classic) or `Only select repositories` (specific or up to 50 repositories).

You can also set `Repository permissions`.

Then click `Generate token` button.

### More On Tokens

Instead of password, token will be used for communication between local repositories, local programs and remote repositories.

We can use the token to write to all repositories and read from all your repositories if they are private.

You can read public repositories without any token.

GitHub API can be used to generate new token.

We can create classic tokens or fine-grained tokens.

Classic tokens will let you access all of your repositories and let you perform different actions in your repositories.

Fine-grade tokens can be used to create more restrictive tokens (restrict to specific repositories).

## Create A Remote Repository In GitHub
Public repository is where anyone can clone or download the remote repository (by default only you can contribute or commit and add branches, etc. to the project but you can choose people who will have write access and make changes).

Private repository is hidden from public but you can choose people who will be able to see the remote repository, clone it and commit to it.

Don't put a README.md file if you are going to import an already existing Git repository.

We will put a README.md file right away since we will not import an already existing Git repository.

Create remote repository:
1. Put a repository name (uppercase letters, lowercase letters and `-` are allowed but not space characters).
2. Add repository description.
3. Choose repository type (choose public for now).
4. Put a check to the checkbox in `Initialize this repository with a README`.
5. Set `Add .gitignore` to `None` for now.
6. Set `Add a license` to `None` for now.
7. Click `Create repository` button.

GitHub will create repository and automatically add a commit for the README.md file.

The remote repository will have the permanent URL of `github.com/<username>/<repository>` where `username` will be the account name while the `repository` is the name of the new repository.

The remote repository will have one branch and have one contributor (you).

It is a convention or good practice to have a README.md file in the root folder of any repository (plus, we may not be able to create a new branch right away if we don't have at least one commit).

Explore remote repository:
1. Click `commit` to see commits.
2. Clicking on `<>`, you can go to an old project version using the commit. We will see `tree` and its hash.
3. Click `tree` (`tree` is not a tree Git object but is just a pointer to branch or commit) with a hash and then choose a branch which can be master or main branch to change current branch.
4. Click `branch` to see the list of branches in the remote repository.
5. Default branch is `master` with a tag of `Default`.
6. Click `Code` to view remote repository at its latest version.
7. The area with files is the working directory.
8. A file can be edited by clicking on the pen icon. After editing a file, we can use default description and we select `Commit directly to the master branch` and click `Commit changes` button.
9. We can go to `commits` and click the hash of a commit to see the details of the commit object then we can click `Split` to see old and new version of a file (`Unified` view will only show changes in one view).
10. We can click `<>` to see `source diff` and the document icon beside it to see `rich diff` to see the code or hide it in the file.
We can also add comments in the commit object.

## Create New File In Remote Repository Using GitHub
1. Click `Create new file`.
2. Write filename (we can combine `/` to the filename to create folders like in `hiking/grocery.txt` or `camping/mountain/todos.txt`) of file to add (ex. `program1.py`).
3. Add any file content.
4. Select `Commit directly to master branch`.
5. Click `Commit new file` button.

## Create New Branch In Remote Repository Using GitHub
1. Click `Branch: master`
2. Type name of new branch (ex. `feature-1`).
3. Click `Create branch: feature-1 from master`.

New branch will be automatically checked out.

When there is a `This branch is even with master`, it means the branches point to the same commit object.

Click `Branch: feature-1` to change current branch.

## Explore Remote Repository Branches In GitHub
1. Click `branches` to see list of branches.
2. Click `Yours` to see branches you created.
3. Click `Active` to see branches you or your collaborators are currently working on.
4. Click `State` to see branches that were not updated for a long time.
5. Click `All branches` to see all branches.

## Make Changes In Another Branch In Remote Repository In GitHub
1. Click `Branch: master` and select another branch (might be `feature-1`).
2. Click `Create new file`.
3. Add a filename (ex. `list.txt`).
4. Add a content.
5. Change description.
6. Select `Commit directly to feature-1 branch`.
7. Click `Commit new file`.

Branch will have `1 commit ahead of master` which means changes in `feature-1` branch is not yet incorporated (not yet merged) into master or main branch.

There will also be a message that there are some `recently pushed branches`. This is a notification to know if some other collaborator `pushed any branches to remote repository`.

## Clone Remote Repository Hosted In GitHub
After cloning our remote repository to our local computer, we can make changes to the local Git repository locally and then we can update the remote repository by pushing changes.

Go to Desktop so that new folder will be created there.

1. Click `Clone or download` -> Clone with HTTPS -> Copy the URL.
2. Use `git clone <URL>`.

Git will automatically create folder with the same name as remote repository.

Our local Git repository will be connected to remote repository and we can interact with it.

Remote repository also got a working directory, staging area and Git repository.

When we make changes in local Git repository, remote repository won't update automatically. We need to manually `push changes from local Git repository to remote repository` to update the remote repository.

When remote repository is updated, local Git repository won't update automatically. We need to download updates manually from remote repository.

Using Git GUI applications may `fetch updates from the remote repository` in the background but we need to `pull` them manually. We may see which changes were made in remote repository and we can decide to download or not.

We need to grant write access to our remote repository so other collaborators can push changes to remote repository.

When remote repository is public, anyone can read or clone the remote repository. If remote repository is private, only people you select can clone the remote repository.

## Why We Need Remote Repositories
We need remote repositories because we can have a centralized point. When someone make changes in their local Git repository they can `push their changes to the remote repository`. The remote repository can get new files or changes after push. If we don't have a remote repository and there are many collaborators, it will be hard to share files when there a local Git repository is updated. Other collaborators can `pull` the remote repository to update their local Git repositories. A new file or changes will happen to the local Git repository after pull.

## Interact With Remote Repository Using Terminal
`git add`, `git commit` and `git checkout` are commands used in locat Git repository.

Commands to interact with remote repository:
- `git pull`
- `git push`
- `git fetch`

We usually push changes that were already committed to local Git repository to remote Git repository.

One must have write access in order to push to a remote repository.

It is a good practice to have a preparation phase where testing happens in the local computer and features are verified.

Push after being sure 100% that your changes won't break anything in the project.

After the remote repository is updated, get the updates and apply them to your local Git repository with `git fetch` and `git pull`.

`git fetch` doesn't update local working directory and staging area so we can say it is a non-destructive operation.

The files and folders you see won't be affected by `git fetch`.

`git fetch` only updates the local Git repository.

`git fetch` will download updates from remote repository to your local Git repository.

`git fetch` Example:
Let's say a new branch was created in remote repository.
1. The new branch will not be created automatically in your local Git repository.
2. `.git/refs/heads` is where branches are located.
3. After using `git fetch`, `.git/refs/heads` in your local Git repository will be automatically updated.
4. You will then be able to see new branches that were created in remote repository.

`git pull` will write changes in local working directory (destructive operation).

`git pull` will do some actions under the hood.
1. Perform `git fetch` to update local Git repository.
2. Merge changes into local working directory (if there are any new changes from remote repository).
3. Applies changes to staging area too.

`git pull` Example:
Let's say we want to create a new file in master branch in remote repository.
1. Clone remote repository.
2. Check out master branch in local Git repository.
3. In remote repository, make changes (ex. a new file) and commit them in master branch.
4. In local Git repository, use `git pull`.
5. Remote changes will be fetched and local Git repository will be updated.
6. After fetching, Git will merge remote master branch into local master branch (fast forward or three way merge).
7.  New file will be created in local working directory.
8.  Staging area will also be updated.

## Origin
By default, when cloning, Git automatically creates a binding between remote repository and local repository. Git will create default remote repository for your local repository.

Default name of remote repository is `origin`.

You can connect your local repository to multiple remote repositories (every remote repositories will have different name).

When pushing, pulling or fetching, you will choose which remote repository you want to interact with.

If `git pull` is used as is, you will pull from `origin` which is the default remote repository.

List all remote servers for your local Git repositories.
```bash
git remote
```

We can see `origin` in the list.

If `git remote` returns nothing, it means there are no remote servers in the local Git repository.

We can use `-v` option to see what URL will be used for fetch and push commands.
```bash
git remote -v
```

We can see the name of remote repository which can be `origin` then URL and then the label of fetch or push.

## Show All Local and Remote Branches
List all branches locally and in remote server.
```bash
git branch -a
```

Remote branches will have a prefix `remotes` followed by name of remote Git server then next is branch name. If HEAD pointer points to `origin/master` which means master branch is default branch in remote repository.

List remote branches in remote repository.
```bash
git branch -r
```

## Tracking Branch
Tracking branch is a local branch that is connected to a specific remote branch.

After cloning a remote repository, Git will create and check out one tracking branch in local Git repository. The name of the tracking branch will match the default name of the branch in remote repository.

In GitHub, go to `branches` -> `All branches` -> `Change default branch` -> `master` then select a new branch that will become the default branch then click `Update` button.

Just create a remote branch in remote repository to make a local branch into a tracking branch.

Just check out the remote branch while in local Git repository to create a local branch that is a tracking branch.

How to know which branches are tracking branch? Read below.

See all local branches and the corresponding remote branches. We wil see `origin/master` so it means it is tracking branch that tracks `origin/master` branch.

See information about tracking branches.
```bash
git branch -vv
```
We will see local branch name, hash of last commit, `origin/master` and commit description.

## Create A Tracking Branch
Let's say there is a remote branch but no local branch as tracking branch.

Create tracking branch:
1. Use `git branch -vv` to see tracking branches.
2. Use `git branch -a` to see branches in remote repository.
3. Use `git checkout <branch>` to check out the branch in remote repository (ex. `git checkout br1`) and then check with `git branch -vv`.

We will get a message that the local branch will track remote branch in `origin`.

## Delete Local Tracking branch

1. Checkout a different branch.
2. Use `git branch -d <branch>` to delete a local branch that is a tracking branch.

If we delete the new local branch that is a tracking branch, we will get a message that the local branch is not yet merged to HEAD. We can delete local branch since there is a remote branch.

## `git remote show` Command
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

## `git fetch` Command
Let's say there is a new remote branch in remote repository.

`git branch -r` won't show the new remote branch.


Look for default origin remote server. Fetch remote changes and download them in into local Git repository. Won't modify working directory and staging area. It won't merge any changes from a remote branch into local branch. Will not create any local branch. Updates FETCH_HEAD list.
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

## `git pull` Command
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

## Merge Conflicts While Pulling From Remote Repository
When `git pull -v` is used and there is a message of `Merge conflict`, it means that there is a merge conflict in one or more files and we need to fix them. Any editor can be used to open the file with conflicts.

The changes with the label `HEAD` or `Current Change` are the changes from local branch or receiving branch.

The changes with the hash of last commit and the label `Incoming Change` is from the remote branch. We see hash of last commit because it is the hash in FETCH_HEAD.

In staging area, we can see numbered files 1 to 3. 1 is common, 2 is file from receiving branch and 3 is from remote branch.

Removing the whole section with conflicts is ok to write a new content. The part of the file that doesn't have any conflicts should stay as content though then save the file.

Use `git commit -a` to add all changes to staging area and then commit them. Git will ask us for commit description. Enter `:wq` to use defuault description.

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

Set local username for specific repository. Overrides global settings.
```bash
git config user.name "<name>"
```

Set local email for specific repository. Overrides global settings.
```bash
git config user.email "<email>"
```

## Checking If Remote and Local Branches Are In Sync
Use `git pull -v`.
Use `git push -v`.

We can see a ref.
We can use `cat .git/refs/remotes/origin/feature-1`.
We will see hash of last commit in remote branch.
We can use `cat .git/refs/heads/feature-1`.
We will see hash last commit in local branch.
The two hash of commit should match.

## Create A Remote Branch Based On A Local Branch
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

## Update Tracking Statuses Of The Branches
We want to update tracking statuses of branches if a remote branch is deleted.

1. Create a new branch in remote repository (maybe `temp` branch).
2. Check out the new remote branch locally with `git checkout <branch>` (use `git checkout temp` and a new local tracking branch with the same name will be created).
3. Delete remote branch `temp`.
4. Use `git fetch`.
5. Use `git branch -vv` (we will see that local branch `temp` is still tracking remote branch `temp`).
6. Update tracking statuses of local branches by using `git remote update <server> --prune` (ex. `git remote update origin --prune`).
7. Use `git branch -vv`.

A new local branch won't be created automatically.

1. Create a new remote branch.
2. If we don't see new remote branch in `git branch -a`, we need to fetch first.
3. Use `git fetch` (a new reference file will be created in `.git/refs/remotes/origin` folder).
4. Use `git branch -a`.
5. Use `git checkout temp` (new local branch is now a tracking branch and will track remote branch).
6. Use `git branch -a`.
7. Use `git branch -vv`.
8. Delete remote branch `temp`.
9. Use `git branch -a` (we will still see remote branch).
10. Use `git branch -vv` (we will still see local branch tracks remote branch).
11. Use `git fetch -v` (we will see all remote branches and `temp` branch is gone).
12. Use `git branch -vv` (local branch still tracks remote branch).
13. Use `git remote update <server>` (or `git remote update origin`).
14. Use `git branch -vv` (local branch still tracks remote branch).
15. Use `git remote update <server> --prune` (might be `git remote update origin --prune`) and we will see remote branch `temp` is deleted.
16. Use `git branch -vv` (we will see remote branch is gone so local Git repository now knows that remote branch is gone or deleted and we can create a remote branch again with setting an upstream with `git push --set-upstream <server> <branch>` or `git push --set-upstream origin temp` but now we can delete local branch).
17. Use `git checkout master`.
18. Use `git branch -D temp` (we will have an error with `git branch -d temp`).
19. Use `git branch -vv` to see the `temp` remote branch is gone and the `temp` local branch is also deleted.

## Remove Remote Branch With Local Terminal
1. Create a new local branch (name can be `temp`).
2. Create a remote branch based on local branch with `git push -u <server> <branch>` (can be `git push -u origin temp`).
3. Delete remote branch with `git push <server> -d <branch>` (can be `git push origin -d temp`).

1. Use `git checkout -b temp`.
2. Use `git branch`.
3. Use `git branch -a` (no new remote branch is created yet).
4. Use `git push -u <server> <branch>` (can be `git push -u origin temp` where `-u` means `set upstream` or `create upstream`).
5. Use `git branch -vv`.
6. Use `git push <server> -d <branch>` (can be `git push origin -d temp` to delete remote repository and we will see remote branch is deleted message).
7. Use `git branch -a` (we will see remote branch is deleted).
8. Use `git checkout master`.
9. Use `git branch -D temp` to remove local branch.
10. Use `git branch -a` (local and remote branch are removed).

In GitHub, we can reload branch list to see new remote branch. We can see `even with master` means a branch matches master branch while `n commits ahead` means master is not up to date.

## Check Remote Refs And Local Refs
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

## Pull Requests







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