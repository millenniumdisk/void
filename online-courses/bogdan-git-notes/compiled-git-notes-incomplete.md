# Git Notes

## All Commands
`hash` can only mean the hash of a commit.
`reference` can be HEAD, branch, or hash of a commit.

- `git init`

- `git ls-files` (low level)
- `git status`

- `git config user.name "<name>"` (Option: `--global`)
- `git config user.email <email>` (Option: `--global`)
- `git config --list`

- `git commit` (Option: `-a`)
- `git commit -m "<description>"` (Options: `-a` and `--amend`)
- `git log` (Options: `--graph`, `--oneline`, `--stat`, `-p`, `-<number>`, `--merges`, `--no-merges`, `--author="<name>"`, `--grep="<query>"` and `--pretty=format:"%H"` where `%H` is a variable)

- `git checkout <reference>` (`reference` can be a `branch`, `hash` or a counter from `reflog` like `HEAD@{<number>}`)
- `git branch <branch> <hash>`

- `git add <filename>`
- `git add .`
- `git rm --cached <filename>`

- `git branch`
- `git branch <branch>` (Options: `-d` and `-D`)
- `git branch -m <old_name> <new_name>`
- `git checkout -b <branch>`

- `git clone <url>`
- `git diff`

- `git merge <branch>` (Option: `-v`)
- `git merge --abort`

- `git remote` (Options: `-v`, `-a`, `-r` and `-vv`)
- `git remote show <server>`

- `git fetch` (Option: `-v`)
- `git remote prune <server>`
- `git pull` (Option: `-v`)
- `git push` (Option: `-v`)

- `git push -u <server> <branch>` (Option: `-v`)

- `git remote update <server>` (Option: `--prune`)

- `git push <server> -d <branch>`

- `git show-ref`
- `git show-ref <branch>`

- `git commit --amend --author="Millennium Disk <millenniumdisk@gmail.com>"`
- `git remote add <server> <url>`
- `git fetch <server> -v`
- `git pull <remote> <branch>` (Option: `-v`)

- `git tag <tag>` (Option: `-v`)
- `git tag -a <tag> -m "<description>"`
- `git tag`
- `git show <reference>` (`reference` can be a `tag` or a `hash`)
- `git push --tags` (Option: `-v`)
- `git push -v <server> <tag>`

- `git rebase <branch>`
- `git shortlog` (Options: `-n`, `-s` and `-e`)
- `git reset <hash>` (Options: `--hard`, `--mixed` and `--soft`)
- `git reset <reference>~<number>` (`reference` can be `HEAD`)
- `git revert <reference>` (`reference` can be `HEAD` or a `hash`)
- `git revert --continue`
- `git cherry-pick <hash>` (Option: `--no-commit`)
- `git reflog`
- `git reflog show <branch>`
- `git stash`
- `git stash pop`
- `git gc`
- `git rebase -i <hash>`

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
2. Use `git clone <url>`.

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

`git fetch` will fetch all changes from remote repository.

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
7. Use `git show-ref br1` (local and remote branch will have the same references).

## Pull Requests (PRs)
We will create PRs, approve PRs and merge PRs and make protected branch (we can't perform automatic merging to branch and we can set two approvals as requirement to merge PR into protected branch and master or release branch are usually set as protected branch). PR is a feature of Git hosting service like GitHub. PRs are usually created online. You can open PRs with GitHub Desktop.

## Collaboration Between Contributors

Different branches are created and updated by different people.

It is important to communicate with other developers.

It is common practice for other collaborators review the work of other developers.

If they find mistakes or errors or have suggestions for improvements or changes.

Communication is where a team member should be able to review, approve or decline, suggest changes, etc.

Communication can happen using PRs.

## What Is A PR?
When a developer is finished testing the feature in a branch and they are ready to merge into master or main branch, they make a PR.

PR is a proposal of potential changes.

When any developers completed work in a specific branch and changes are all committed and branch is published to remote repository, in most cases it is not a good practice to directly merge changes into master, main or release branch.

So they need to create a PR to make a proposal of changes to be applied (may be approved or not).

After review by other developers, changes may be rejected and PR may be closed and corresponding branch will be simply deleted.

The goal is to apply changes and make development move further so PRs help developers to communicate and collaborate. This will make development process move easily and quicker.

## Why Is PR Called PR?
When a developer finishes a feature in a branch, he or she will push the branch to remote repository and the developer may ask only specific developers to pull changes and review them.

Additional features were added to PRs like discuss changes, propose new changes, approve or reject changes, etc.

There will be a history of PRs.

PR can be called merge request.

## PR Or Merge Request
If there is blocking of merge until approved at least one or two other developers, merging into master or main branch will need a PR to start review process (merge request is a good name in this case).

When review process is completed and reviewers are happy, reviewers will approve and merging can happen to apply changes.

In a different case, there are two repositories involving open source projects. A contributor named `c1` wants to contrinute to a public open source project owned by `c2`. `c1` will fork the public open source project to create a copy. `c1` will create a feature branch, then when feature is complete and `c1` will create PR to start review process. `c2` will review changes, pull them and merge if possible to the public open source project. `c1` don't have write access so `c1` needs a PR.

## PR Process
Let's say there are two developers Mike and Bob.

Mike:
1. Creates new local `feature1` branch.
2. Commits changes to `feature1` branch locally.
3. After testing, Mike is happy with changes and feature works as expected.
4. Pushes changes to remote repository by creating remote feature1 branch.
5. Creates or opens PR to start review process by other developers.
6. Mike requests Bob to review newly opened PR (using email or Slack or other communication tool and start can be delayed because they are busy or they are off so there is a need to ask strongly for a review of PR from other developers as soon as possible).

Bob:
1. Starts the review of Mike's PR.
2. Bob can optionally pull update from remote repository and checkouts `feature1` branch locally to verify or test how the new feature works (if new updates are simple and don't require this step, it could be skipped and remaining process can be finalized at GitHub).
3. Bob may add some comments for specific code blocks and ask or suggest changes.

Mike:
1. Gets notified about the commends and requested changes.
2. Mike can start making those changes locally (commits created locally), pushes those commits into remote branch that already exists (new PR is not needed to be created because existing PR is automatically updated when new commits are pushed to remote then other developers that commented or reviewed the PR will be notified via email that there were some additional changes made by Mike).

Bob:
1. Bob is notified about new commits (will review again and process can repeat with new comments or request for changes, etc).
2. When Bob is happy with changes, he may approve PR (GitHub will allow merge PR into main or master or release branch after there are enough approvals).

Mike:
1. Merges changes from `feature1` branch to the main or master or release branch (Mike might not have permissions to perform this merge so in large teams there are admins of repositories who are allowed to perform merging of approved PRs but in small teams like in this case two people, both usually are the admins).
2. After merging, Mike can close PR and delets corresponding remote `feature1` branch. Local `feature1` branch may also be deleted.

New feature is implemented and can be used on production or staging.

Often master branch is `production` version and release is `staging` version of the project (there are two main branches).

## `--amend` On Last Commit
We can change name, email and commit message (type `:wq` to use the same message) in the last commit with `git commit --amend --author="Mike GitHubber <mike.githubber@gmail.com>"`. This will work if changes are not yet pushed to remote repository.

## Create A PR At GitHub
After creating a remote branch with `git push -u origin feature1` and setting remote branch as upstream making local branch a tracking branch, we can see a URL to create PRs.

## Open PR
When a new feature remote branch is created, go to GitHub and change to the feature branch.

Click on `New pull request` to create a new PR.

Clicking on `branches` can also be used for creating a new PR.

Compare:
1. Compare branches by going to `branches`.
2. Click `Compare`.
3. You can choose which branches you want to compare (default is comparing the branch you selected to default branch: master or main branch).
4. You can see number of commits that are absent in master or main branch.
5. You will also see changes in every file (in `Unified` or `Split` view).

We can also click on `Compare and pull request` button. Click it.

1. We will see `Open a pull request`. The two branches that are compared are `feature1` and `master` branch.
2. When we see `Able to merge`, it means we can automatically merge `feature1` to `master` branch (no conflicts).
3. If there are conflicts, you need to resolve conflicts first and after that create PR and merge feature branch into master or release branch.
4. Add the title and description of the PR.
5. Delete the title and change it to `[<branch>] <describe what was made in the feature branch>` (ex.`[feature1] First feature was implemented`) as a good practice (others will be able to find branch quickly and Jira task name can be used with the branch name also).
6. Add meaningful description that describes what was implemented like:
Following changes were made:
- new-feature.txt file was added
- feature1 folder was created
7. Click `Preview` to see output.
8. Click `Create pull request`.
9. PR for `feature1` branch will be opened (There will be a status `Open` and the detail of user wants to merge n commits into `master` from `feature1`).
10. `Conversation` tab is where other developers can add comments and there is also the `Commits` to see all commits made in `feature1` branch. `Checks` can be added and `Files changed` will show individual changes in each file to review changes.

## Adding Comments And Approving PR
1. In GitHub, after the PR is created, we can go to `Pull requests` to see open PR.
2. Click the PR.
3. If remote repository is public, everyone can see the PR. Other people can go to `Files changed` and add a comment to a specific line by clicking the blue plus icon.
4. Click the blue plus icon and `Preview` can be clicked to see output.
5. Click `Add single comment` to add one comment, click `Start a review` if you want to add multiple comments (the first one will give an email notification while the latter will give just one notification for multiple comments).

Replying to comment is possibble:
1. Add text as reply.
2. Click `Comment` button.

Other developers can go to `Files changed` and click `Review changes`.
1. We can add a `Comment` (a general command regarding the PR), `Approve` or `Request changes`.
2. We can click `Approve` and leave a comment like "Good job, Mike!".
3. Click `Submit review`.
4. PR will be approved.
5. We will see `This branch has no conflicts with the base branch` where base branch is master branch and only those with write access can merge PRs.
6. In right side, we can see reviewer/s who approved the PR.

Owner in GitHub:   
1. Owner of repository can see that there are that this branch has no conflicts with the base branch and that merging can be performed automatically.
2. Click drop down arrow near `Merge pull request` to see options: default is `Create a merge commit`, `Squash and merge` and `Rebase and merge`.

## Opening A PR In GitHub Desktop
1. Create a new branch (new branch will be based on current branch so make master branch current branch first).
2. Go to Branch -> Create Pull Request. If it is not available, connect GitHub account first.
3. Go to GitHub Desktop -> Preferences -> Sign In. This will connect GitHub account.

## Signing In To GitHub In GitHub Desktop
1. Go to GitHub Desktop -> Preferences -> Sign In. This will connect GitHub account.
2. Click `Fetch origin`.
3. We can see `Create Pull Request` become available.

## Creating PR With GitHub Desktop
Feature branch is already published so PR can be created.

Numbered list can be added in description.

There is a default behavior of GitHub: after creating a PR, it is possible to merge the PR even if there are no other approvals (the branch must have no conflicts with the base branch).

1. To continue, click `Merge pull request`.
2. You will see PR title and description.
3. Click `Confirm merge`.
4. PR will become `merged` and not `open` in status.
5. We will see that we can safely delete the feature branch (can be `feature2`).

You can go to `branches` and delete the merged branch.

We need to fetch in GitHub desktop so it will know that remote branch is deleted.

After fetching, it will ask us that we can publish the branch because it knows there is no remote branch.

Go to Branch -> Delete to delete local branch.

There will be a `Closed` PR.

## Adding A New Collaborator In GitHub
We can choose other people that can push changes to your repository.

Go to remote repository.
Click `Settings`.
Go to `Collaborators`

Collaborators can be added with username, full name or email. Email can only be used if they user got their email publicly visible in GitHub account.

Search with username.
Click `Add collaborator`
Email invite will be sent.

## Exploring GitHub Account
In repositories, the added collaborator will be able to see the repository owned by someone else since they are added in as a collaborator after accepting the invite.

## Opening And Merging PR By Collaborator
It is possible for a branch that is deleted after a PR is merged to be restored and then make edits in the branch and then submit new PR.

## By Default Merging Is Allowed Without Approvals
If we have a protected branch, there will be a need to have one or more approvals by reviewers before a PR is merged into master. By default, there is no need for one or more approvals. We can merge PR right away.

## Create A Protected Branch Rule
1. Go to Settings -> Branches.
2. We can change default branch here.
3. `master` branch is default branch.
4. Go to `Branch protection rules`.
5. Click `Add rule`.
6. We are going to protect master branch.
7. Write `master` in `Branch name pattern`.
8. Check the checkbox in `Require pull request reviews before merging`.
9. Set `Required approving reviews` to `1`.
10. Check the checkbox in `Dismiss stale pull request approvals when new commits are pushed` in order to avoid having a PR that becomes approved and then PR will be edited and then merged into master branch (recommended). What we want is that if a PR is approved and then it is edited, it will need approval again before merging into master branch.
11. Click `Create`.

## Trying To Merge PR After Protected Branch Rule Is Created
Admin can merge a PR even if master is a protected branch but it is not recommended so there is a red color on `Merge pull request` button.

Review required - At least 1 approving review is required by reviewers with write access.
Merging is blocked - Merging can be performed automatically with 1 approving review.

Non-admin can't click `Merge pull request` button.

1. Go to `Files changed` -> `Review changes`.
2. Select `Approve`.
3. Add a comment.
4. Click `Submit review`.

Clicking `Merge pull request` can be done now.

1. Click `Merge pull request`.
2. Click `Confirm merge`.
3. Branch will be merged into master branch.
4. We can delete remote branch.
5. Click ``Delete branch`.

## Exploring PRs In Public Repositories
We can click on link near `Open` label in branches in order to see the PR.

Labels can be added on the PR like `new-pr` or `wip`.

Code block can be commented.

The repository can have checks.

Some are required and some can be unsuccessful.

Click `Details` to see more about the check.

Blue icon means PR was merged. Checks can be partially passed.

Merging policy doesn't require all checks to be passed in order to merge PRs into master branch.

## Working With Issues At GitHub
Issues are comments from different collaborators or external people. An issue may be about a problem or bug or suggesting an improvement, etc.

Based on issues, different branches can be created, assign to new contributors or existing contributors and they may develop specific feature or fix a bug and then open a PR based on the branch that was opened based on specific feature.

1. Go to `Issues`.
2. Click `New Issue`.
3. Add title.
4. Add description (optional) that will explain new feature that is being suggested or bug that should be fixed, etc.

Ex.

Let's improve feature2 and add some additional files

Let's add one more file in the feature2 folder
`additional-file.txt`

Click `Submit new issue.

We can add a label to an issue after selecting it.

`enhancement` is a label.

An issue can be assigned to a specific person.

Assigning the issue to people will turn them into `Assignees`.

Issue creator can add additional comments inside the issue after the issue is created.

1. Click `Labels`.
2. Click `New label`.
3. Add a label name (ex. `work in progress`) and change its color then click `Create label`.
4. Assign the label to the issue.
5. Issues can have multiple labels.

Create a branch (ex. `feature2-impr`).
Go to `Issues`.
Edit title of issue.
Add the name of the branch ( [feature2-impr] Let's improve feature2 and add some additional files).

After making changes, open a PR.
Add branch name in PR title.
Add link to issue in description.
Click `Create pull request`.

A PR can also be assigned to a particular person.
The PR will be reviewed.

`Merge pull request` can be clicked.
Click `Confirm merge`.
Branch can be deleted.

Go to `Issues`.
Mark issues as `Closed` (only put `Closed` after successful implementation and testing).

After closing, issue can be reopened.

Merging of PR to master or release branch happens when feature or fixing of bug was properly tested so issues are not usually reopened.

After closing the issue, comments can still be added.

Locking the conversation is possible by clicking on `Lock conversation`.

`Resolved` can be added as reason for locking then click `Lock conversation on this issue`.

## Forks Introduction
Contribute to open source projects and participate in development of public repositories.

How to open PR into public repository.
- Create forked repository.
- Clone it into your local computer.
- Make changes in local repository.
- Open PR.

We need to setup an upstream repository.

Upstream repository will point to public repository.

Synchronize changes from upstream to origin (your own remote repository that was forked from public repository).

## Creating A Fork
Fork is a copy of another repository. Fork is a GitHub feature.
1. Click `Fork`.
2. Public repository will appear in your GitHub account.
3. Click `Clone or download`.
4. Copy URL.
5. Clone the repository in your local computer.
6. Go to cloned repository.
7. Use `git remote` to see which remotes are configured in the repository.
8. Use `git remote -v` (Git won't know or have information about the other public remote repository).
9. We can create new branches, open new PRs, etc.

How do we sync forked repository with changes in the parent repository?

How to open PR in the parent repository from the forked repository?

## How To Sync Changes From The Parent Repository
After forking and cloning, we want the changes in parent repository to be in the cloned local repository.

We need to add another remote server.

It is a convention to use the name `upstream` for the parent repository.

When you add a new `upstream` remote server, you will be able to perform pull operation.

You will be able to fetch changes from parent repository.

You will be able to pull changes into a specific local branch.

You will be able to merge branches from parent repository into branches in your local repository.

Pushing can't be done to parent repository because there is no rights to push (not a collaborator yet) but fetch and pull is ok since parent repository is a public repository.

To update your forked repository:
1. Clone forked repository.
2. Add another remote server in local repository.
3. Pull from parent repository (upstream).
4. Push to forked repository (origin).

## Adding A New Upstream Remote Repository
Add parent repository.
1. Go to the local repository after forking and cloning.
2. Use `git remote add <server> <url>` (`server` is name of remote server and `url` is where the remote repository is like `git remote add upstream https://github.com/bstashchuk/JavaScript-Bible-ES6.git`).
3. Use `git remote`.
4. Use `git remote -v`.

## Fetching Changes From Upstream Server
1. Use `git branch -a` (we won't see branches from `upstream` because no fetching is done yet).
2. Fetch from `upstream` with `git fetch <server> -v` (ex. `git fetch upstream -v` where `-v` is verbose option).
3. We will get branches from remote upstream repository.
4. Fetch will be done in URL in parent repository.
5. Use `git branch -a`.

What if you want to sync changes from remote master branch at upstream repository and make those changes appear in your local master branch.

## Synchronizing Changes From Upstream Server
1. Use `ls -la .git/refs/remotes` (we will see origin and `upstream` folders).
2. Use `ls -la .git/refs/remotes/upstream` (we will see pointers to remote branches in `upstream`).
3. Use `git branch -vv` (we see local branch is connected to origin so we only need to use `git pull`).
4. Use `git pull <remote> <branch> -v` (we need to put the name of remote server and branch because local branch is tracking branch but corresponding branch is remote branch in origin server so we use `git pull upstream master -v`).
5. We will see local master branch is up to date with upstream master branch.

When parent repository is updated, we want our forked repository to be updated also:
1. Use `git pull <remote> <branch>` (ex. `git pull upstream master -v`).
2. We will see there are changes in remote branch master branch if there is a previous hash and a new hash.
3. Local master branch will be updated.
4. Use `git push` (`git pull` and `git push`, you'll perform operations with corresponding remote branch).

If there are changes in parent repository and local repository, three way merged will be used automatically.

If there are conflicts, resolving them needs to be done first.

We can merge manually (`git merge upstream/master -v`) but fetch changes first.

Second option is to just use git pull operation specifying remote upstream server with corresponding branch (ex. `master` branch) to pull updates from remote master branch into local master branch.

## How To Open PR From The Forked Repository
If you want to make changes in the parent repository, you can't push to parent repository.

You can open PRs.

You can make changes in forked repository like create new feature branch, make some changes, commit them, etc.

After that, create a PR.

To merge changes made locally into parent repository, use PR.

Open PR in local `feature1` branch in forked repository but destination will be parent repository.

Owner of parent repository can review the PR (approve, reject or request changes).

Other people can participate in the review process, approve PR, suggest changes, etc.

Main goal is to merge `feature1` branch in forked repository into parent repository.

## Plan For Creating PR From The Forked Repository
1. Fork the remote repository owned by someone else.
2. In the forked repository, create a new feature branch.
3. Make commits in the new branch.
4. Open or create PR from the forked repository to the parent repository
5. Request the owner of parent repository to review changes and merge PR if owner is happy with changes after testing.

## Removing Remote Repository Collaborator
Go to Settings -> Collaborators -> Click x sign.

## Forking Remote Repository
1. Click `Fork`.
2. Repository will be copied to your account.
3. The forked repository can be modified (change its name, add collaborators, create new branch, etc.).

## Committing Changes In The Forked Repository
1. Create a new branch (go to parent repository and look at branches and open PRs so pick a branch name that is unique like `feature5`).
2. Create folder and create new file in the new folder.
3. We will see new branch and new file.

## Open PR From The Forked Repository
1. Create a PR by clicking `Compare and pull request` or go to branches and click `New pull request` on the new branch `feature5`.
2. Clicking on `compare across forks` will make the base branch `master` from your own forked repository and compare is `feature5` branch from your own forked repository (`feature5` of forked repository will be merged into `master` of forked repository).
3. Click `compare across forks` again.
4. We will see base repository is parent repository in master branch while head repository is forked repository in `feature5` branch (`feature5` of forked repository will be merged into `master` of parent repository).
5. Change title (ex. `[feature5] New feature 5 was implemented`).
6. Add description (ex. `I have created a new folder `feature5` with two files`).
7. Click `Preview`.
8. There is a checkbox with a check by default that allows maintainers of parent repository to edit the PR. Leave a check in the checkbox.
9. Click `Create pull request`.

## Approving And Merging PR From The Forked Repository
PRs with protected branch can only be approved by reviewers with write access to the remote repository.

PRs that are approved can also only be merged by people who have write access.

When creating a PR to merge a feature branch in forked repository to be merged into parent repository, an email will be sent to repository owner of parent repository.

Owner of parent repository can merge PR without approvals because pwner is admin.

After review, testing and giving approval, PR can be merged into master branch of parent repository if there are no conflicts in branch in PR. If there are no conflicts, merging can be done automatically.

After merging, PR will be marked as `Merged`.

Owner can't delete branch because it is a branch in forked repository.

Feature branch in forked repository is also not created in parent repository.

Email notification will be sent when PR is approved and when PR is merged into master branch of parent repository.

Feature branch can be deleted.

## Git Tags Overview
A Git tag is a static text pointer to a specific commit.

A branch is a dynamic pointer to a commit since branch moves to the newest commit.

You can create tags anywhere in your project at any time.

While developing branches, tags don't move and they still point to a commit.

We can checkout a tag which will make us checkout a commit.

Checking out a commit will mean detached HEAD state.

New commits created while in detached HEAD state will be garbage collected by Git.

Tags are mostly used to add release version for your project.

When any features or main features is merged into master branch, a specific tag can be added (ex. `v1.1.0`).

Staging and production version of any software.

Software is developed usually according to CI/CD principles.

It means the software is being developed continuously.

Continuous integration / Continuous development:

There are two environments (staging environment and production environment for staging version and production version).

Set both branches as protecthed.

Staging (release branch)
- primarily for testing
- usually for internal use
- merging is performed frequently
- different feature branches are merged into release branch
- multiple people may have merge rights

Production (master branch)
- for stable production service
- for customers
- merging happens every 2 weeks or 1 month
- usually only release branch is merged into master branch
- only few people have merge rights

Many people have rights for merging in staging.
Sometimes staging can be accessed by customers for feedback.
Everything goes into staging first.
Whoever can merge into staging can also not have rights to merge into production.
When a feature is ready (feature branch is tested), a PR is opened and target is release branch.

Features in production may be implemented carefully after proper testing only.

There are exceptions when only release branch is merged into master branch. It is when applying some hotfix. It can be merged directly into master branch.

A separate branch can be created for hotfix and merge it into master branch.

It is not recommended to merge anything without proper testing on staging.

Production service must be always up and running so it is critical to merge only features that were properly tested. Merging may be done only by selected people with corresponding rights.

Usually specific tests are set up for every merge.

Before merging to release or master, you can run different tests and you can set them up in GitHub.

## Semantic Versioning
An example of a software version is v5.1.3 or 5.1.3 (Major: 5, Minor: 1 and Patch: 3).

It is common to number every version of software.

Every time software is updated, version is incremented.

Major - If you implement a new feature and make next version incompatible with previous version (major changes introduced from 5.1.3 to 6.0.0).

Minor - Small feature that adds some functionality to software but doesn't break anything in the previous version. Any package that may be dependent on your package will continue working after minor update (from 5.1.3 to 5.2.0).

Patch - Small bug fix or small feature adjustment or an existing feature is modified (from 5.2.3 to 5.2.4).

NPM contains public packages that can be added on projects.

It is ok to automatically install updates if it is minor updates.

It is highly not recommended to automatically install major updates of the packages your software depends on.

Pre-release software version (like 5.2.4-alpha or 5.2.4-beta or 5.2.4-1.3 where 5.2.4-1.3 is pre-release for 5.2.4) is used when a feature is being developed and it is in staging environment where testing new featues is being done (version can be incremented like in 5.2.4-1.3 to 5.2.4-1.4).

5.2.4 is higher than 5.2.4-1.3.

5.2.3 may be stable version and when working on a new feature, minor or patch can be incremented like in 5.3.0 then pre-release version can be added next like in 5.3.0-0.1.

2.0.0 is higher than 2.0.0-rc.1 (rc means release candidate).

## Git Tags
Tags can be placed on merge commit after merging.

Tags are stored like branches. A tag only contains hash on a commit.

Lightweight Tag
- Stored in `.git/refs/tags`.

Annotated Tag
- Stored in `.git/refs/tags`.
- Also stored in `.git/objects`.
- Stores tag messages.
- Stores tag author and date (tag author is same with commit author).

Create a lightweight tag (ex. `git tag v1.0.0`).
```bash
git tag <name>
```

Create an annotated tag (ex. `git tag -a v1.0.0 -m "New tag"`). Description is optional.
```bash
git tag -a <name> -m "<description>"
```

Lightweight tag don't have date of creation.

Always use annotated tags.

Create tags with different names. Tag names should be unique in the repository.

## Create A Lightweight Tag
Show list of current tags.
```bash
git tag
```

Create a lightweight tag on current commit (ex. `git tag v1.0.0`).
```bash
git tag <name>
```

We can see information on a tag and see a commit.
```bash
git show <name>
```

Use `ls .git/refs/tags`. We will see a file with the same name as tag.
Use `cat .git/refs/tags/v1.0.0`. We will see hash of commit.

Show information about tag (ex. `git tag -v v1.0.0`). We can use `-v` for verbose. This doesn't work on lightweight tags.
```bash
git tag -v <name>
```

Creating a tag with the same name will be an error.

Go to `releases`.
Go to `Tags` to see tags in remote repository.

Lightweight tags are not pushed when using `git push` by default. It will be bad if developers can push tags by default automatically since they can make name conflicts.

## Create An Annotated Tag
Create an annotated tag on the current commit (ex. `git tag -a v1.0.0 -m "Initial tag"`).
```bash
git tag -a <name> -m "<description>"
```

See tag details (ex. `git tag -v v1.0.0`). We will see hash of commit.
```bash
git tag -v <name>
```

Use `ls .git/refs/tags`.
Use `cat .git/refs/tags/v1.0.0`. We will see hash of tag object.

## Exploring Git Tag Object
Use `ls .git/objects`.
Use `git cat-file -t <hash>` (we need hash of git tag object). We will get `tag` type.
Use `git cat-file -p <hash>` (hash of tag).

## Pushing Tags To Remote
Push locally created tags to remote repository.

1. Use `git log`.
2. Use `git push -v`.
3. Use `git push -v --tags`. We will see new tag is created.
4. Click `release`.
5. Click `Tags`.
6. Click `...` to see description.
7. Click hash to see commit.

Use `--tags` option to push tags.
```bash
git push --tags
```

1. Use `git tag -a <name> -m "<description>"` (ex. `git tag -a v1.0.1 -m "Patch for v1.0.0"`).
2. Use `git tag -v <name>` (ex. `git tag -v v1.0.1`).

Only push to remote only one tag.
1. Use `git push -v <server> <tag>` to push tags but commits or changes won't be pushed (ex. `git push -v origin v1.0.1`).
2. New tag will be pushed to remote repository.

When pushing tags, commits won't be pushed to remote repository.
Use `git push` to push changes or commits to remote repository.

Use `git push -v`.

You can create new releases and tags in GitHub.

1. Make changes and commit them in GitHub.
2. Click `Releases` -> `Draft a new release`.
3. Add tag name or tag version (ex. `v1.1.0`) and tag name can be new tag name or choose an existing tag.
4. Add release title (ex. `New minor version was just released`).
5. Add description (add all details that were made in update of software ex. `Another-file.txt was modified. It is a minor update`).
6. Click `Publish release`.
7. A new tag will be created if new tag name is used.

1. Use `git pull -v`. Local branch will be updated. New tag `v1.0.1` will be created.
2. Use `git tag`. We will see new tag.

## Rebasing Introduction
When working on a local branch, it will need updating by merging remote release or master branch into current local feature branch.

If we merge normally, it can create a new merge commit.

Rebasing can be used here instead.

Never use rebasing on public branches like master or release branch.

Rebasing is a destructive operation and it changes history.

Rebasing can be used locally on your private branches.

Rebasing process:
1. Rebasing of feature branch on top of the master or release branch that is public branch.
2. Merging of feature branch into master or release branch.

Fast forward merge will be used and no merge commits will be created.

Rebasing creates branch new commits.

Commits that were created in a branch that was rebased will be automatically deleted by Git.

Use rebasing with care.

## Introduction To Rebasing Of Branches
Rebasing is an alternative way to merge two different branches or more together.

Rebasing:

- Advantages:
  - History becomes linear.

- Disadvantages:
  - Rewrites history.
  - Doesn't keep entire commits history.

Merging means commits will have multiple parents.

Every commit will have one parent when you only rebase branches and don't merge them.

Some commits are lost during rebasing.

You won't be able to travel back in history and find the commits that were made in specific branches that were rebased.

## Merging Vs. Rebasing
If we want to merge feature branch into master branch or release branch, fast forward merge doesn't usually happen since there usually are commits in master branch or release branch and there are also commits in feature branch.

A new merge commit will be created with two parents if one branch is merged. Multiple parents if more than one branch is merged into master or release branch.

Merging preserves the entire history of commits.

In rebasing, information about feature branches are lost since history of commits become linear.

In rebasing, how is it possible merge two different branches but without keeping history of all commits made in specific feature branch.

Rebasing is a two step process: first you need to rebase branch and then merge it.

## How To Perform Rebasing
Rebasing of two branches:

Merging of the feature branch (`feature1`) into base branch (`master`) using rebasing is a two step process.

1. Checkout feature branch (ex. `git checkout feature1`).
2. Rebase feature branch on top of the base branch with `git rebase <branch>` (`branch` is where we want commits from current branch to be on top to ex. `git rebase master`).
3. Checkout base branch (ex. `git checkout master`).
4. Merge feature branch into the base branch (ex. `git merge feature1`).

Fast forward merge will be used.

## Rebasing Step 1
Merge a feature branch into master branch.
1. Checkout feature branch.
2. Use `git rebase <branch>` (ex. `git rebase master`).

Git creates duplicate commits on top of master branch.

The duplicate commits are copied in old commits of feature branch.

Feature branch will move to the newest commit in the duplicate commits.

It will look like there are no commits that are only in master branch so merging will mean fast forward merge will be used.

The old commits will be garbage collected because there are no pointer.

They will become unreachable unless you know the hash.

New Git commit objects will be created because they have new parents.

## Rebasing Step 2
Merge feature branch (`feature1`) into master branch.

1. Checkout master branch.
2. Merge feature branch into master branch (ex. `git merge feature1`).

Fast forward merge will be used.

History of commits is now linear.

There is also no merge commit with more than one parent.

You can now safely delete feature branch.

Old commits will soon be garbage collected by Git.

## Create New Repository
Create a new remote repository for rebasing.
Clone it.

## Create Feature Branch And Making Changes
Create commits and a feature branch where if we try to merge a feature branch into master branch, a merge commit will be created.

## Rebasing Feature Branch On Top Of Master Branch
1. Checkout feature branch.
2. Rebase feature branch on top of master branch.

## Completing Rebasing By Performing Merging
1. Checkout master branch.
2. Merge feature branch into master branch (`git merge -v feature1`).

Show commits history with graphical representation of entire tree.
```bash
git log --graph
```

## Exploring Graph And Commits In SourceTree
There may be differences in timestamps of commits after rebasing.

In a repository where normal merging is used, merge commit will have a latest date than previous commits in branches.

In a repository where rebasing is used, latest commit may look to be created first before the previous commits.

Use `git cat-file -p <hash>` on a commit to see timestamp of when the commit is made in the feature branch and timestamp of when the commit was compied during rebasing.

`git log` will show initial timestamps.

In Sourcetree, we will see time of commit or time of when the commit was copied during rebasing.

## Deleting Feature Branch And Pushing To Remote
1. Delete feature branch (`git branch -d feature1`).
2. Use `git branch`.
3. Use `git push -v`.
4. Use `git log`.

## Ignore Files In Git
If you don't want to stage and commit files, you can ignore them.

Git ignore patterns.
Create .gitignore file.
How actually .gitignore works.

You don't commit system files, build files or temporal or temporary files.

There are templates for .gitignore file for different programming languages.

## Introduction To Git Ignore
Git Ignore:
- Explicitly tells Git which files and folders to ignore.
- Changes in ignored files and folders are ignored.
- Rules are defined in the separate file .gitignore.
- .gitignore file itself must be committed.

By default, Git ignore is not configured.

.gitignore file can be placed in any folder in the project but it is usually placed in root of the repository.

.gitignore file is usually created at the beginning of the project.

## File Status
Before we have untracked, modified, staged and unmodified.

We can also say deleted and conflict are another type of file status.

Untracked - New file added in project. Stage it to track it. Untrack an unmodified file to change its file status to untracked.
Staged - File in staging area.
Unmodified - Commit a file and it becomes unmodified.
Modified - Edit an unmodified file and it becomes modified. Stage modified file and commit it.

- Untracked
- Tracked
  - Modified
  - Staged
  - Unmodified
- Ignored

## Add .gitignore File
Create rules and patterns in the .gitignore file.

`*` is a wildcard mask. `*` can match zero or more any characters.

1. Create `.gitignore` file (ex. `touch .gitignore`).
2. Stage and commit `.gitignore` file.
3. Use VS Code to open repository and edit `.gitignore` file.
4. Write the string `new-file.txt` in `.gitignore` file as its content.
5. Stage and commit `.gitignore` file.
6. Create `new-file.txt` in the project folder.
7. Git will ignore `new-file.txt` (pushing to remote repository means `new-file.txt` will not be included).
8. Change the name of `new-file.txt` into `new-file2.txt`.
9. Git will detect change (a new file is untracked) and will ask us to commit changes.
10. Add a new line and then another line for `bin/` to ignore `bin` folder.
11. Stage and commit `.gitignore` file.
12. Create a `bin` folder in the project folder and add files inside the `bin` folder.
13. Git will ignore all files in `bin` folder.
14. Add a comment inside `.gitignore` file by using `#` and then the comment (ex. `# Ignore single file`).
15. Ignore temporal or `.tmp` files by adding `*.tmp` in a new line in `.gitignore` file (any files with `.tmp` file extension will be ignored).
16. Stage and commit `.gitignore` file.
17. Any file with `.tmp` file extension will be ignored regardless of their location in the project folder.

## Pushing Local Repository With .gitignore File To Remote Repository
1. Create a new remote repository in GitHub
2. Don't initialize the repository with a README file because we want to import an existing repository.
3. Click `Create repository.
4. Add a remote server with `git remote add <server> <url>` (ex. `git remote add origin https://github.com/millenniumdisk/repository1.git`).
5. Use `git remote`.
6. Set the upstream branch for local master branch (and also push local master branch to remote master branch) with `git push -u <server> <branch>` (ex. `git push -u origin master`).
7. Remote master branch will be created.
8. Local master branch will become a tracking branch.

## How To Track A File That Was Previously Ignored
If `new-file.txt` is in `.gitignore` file, `new-file.txt` file will be ignored.

1. Changing `new-file.txt` in `.gitignore` file into `another-file.txt` will make `new-file.txt file possible to track.
2. We can stage and commit `new-file.txt` file.
3. We can then push changes to remote repository.
4. `new-file.txt` will be in remote repository.
5. File is no longer ignored and is now tracked by Git.

## Ignore Previously Committed File
Option 1:
1. Add ignore rule in `.gitignore` file.
2. Delete file in working directory.
3. Commit changes.
4. Add the previously deleted file.

1. Change `another-file.txt` line in `.gitignore` into `new-file.txt`.
2. Delete `new-file.txt`.
3. Stage and commit changes.
4. Push to remote repository.
5. Add file again.

We won't need to delete the file.

Option 2:
1. Add ignore rule in `.gitignore` file.
2. Delete file only from repository keeping it in the working directory using command `git rm --cached <filename>` (remove file in staging area but not remove it in working directory).
3. Commit changes.
4. Push changes to remote repository.
5. File won't be in remote repository because it is ignored.

## Git Ignore Common Practices And Templates
Templates for different programming languages and frameworks.

Ignore:
- Build folders like `bin/`.
- Dependency folders like `node_modules/`.
- Compiled and log files like `*.pyc`, `*.log`.
- Hidden OS files like `Thumbs.db` or `DS_Store`.

Builds are usually created on production systems.

Anyone who pulls your repository can create bin locally from repository files.

Ignore dependency folders like modules and packages.

Ignore compiled files for python.

Log files are present in almost all programming languages.

Ready to use templates.

Go to `gitignore.io`.

Type the OS, IDE or programming language (ex. `python` or `node`).

Copy and put in `.gitignore` file.

Another is `github.com/github/gitignore` website to get templates.

## Detached HEAD State
When in detached HEAD state, we can create new commits.

Those commits are experimental commits.

If we checkout master branch or other branch after making experimental commits, Git will soon garbage collect experimental commits.

It is because there is no branch as bookmark to the experimental commit.

We can create a new branch while in detached HEAD state and after creating experimental commits.

We will also not be in detached HEAD state.

## Make Experimental Commits In Detached HEAD
1. Create a new remote repository.
2. Initialize with README.
3. Clone it.
4. Go to local repository.
5. Create three commits.
6. Use `cat .git/HEAD`. We will see pointer to master branch. When new commits are added, branch moves to latest commit and head always points to branch.
7. Use `git log`.
8. Checkout any of the previous commit. We can create experimental commits and then discard experimental commits by checking out other branch. We can retain experimental commits by creating a branch with `git checkout -b <branch>`. We can go back to master right away by checking it out.
9. When using GitHub Desktop, we can see we are in detached HEAD and the hash of commit.
10. Create a file.
11. Stage and commit the file.
12. HEAD pointer will move to new commit.
13. Use `git log`. If you checkout another branch, experimental commits will soon be garbage collected. If you remember the hash, you will be able to access the commits for a short period of time.
14. Go to master branch (we can save experimental commits that were left with `git branch <branch> <hash>` where `branch` is branch name and `hash` is hash of latest experimental commit)
15. By default, unreachable Git objects are garbage collected after 30 days.
16. Go to latest experimental commit with `git commit <hash>`.
17. Go to master branch.

## Retaining Changes Made In Detached HEAD State
If you make a branch while in detached HEAD state and after creating experimental commits, HEAD will point to the new branch and new branch will point to latest experimental commits.

1. Use `git log`.
2. Go to a previous commit to go into detached HEAD state.
3. Create a file.
4. Stage it and commit it.
5. Create a new branch and check it out with `git checkout -b <branch>` (ex. `git checkout -b experimental`).
6. HEAD now points to new branch.
7. Use `cat .git/HEAD`. We will see reference to new branch.
8. Checkout a previous commit to enter detached HEAD state.
9. Use `cat .git/HEAD`. We will see hash of a commit.
10. Use `git branch`.
11. Go to new branch.
12. We can create new commits in master branch and then merge new branch into master branch for a three way merge.
13. We can then safely delete new branch.

It is up to us whether we keep or not the changes made in detached HEAD state.

If you just want to experiment then make experimental commits then just check out a different branch.

## Advanced Git Introduction
Advanced Git features are not used very often.

Can be really useful in some cases.

Some of these features are destructive (they change history).

- Revert commits.
- Reset commits.
- Amend commits.
- Cherry pick commits.
- Rebasing with squashing (collapse multiple commits into one commit then perform rebasing).

Advanced filtering options with `git log`.

## Clone A Public Repository
Clone public repository like `vue` repository.

Default branch may be `dev`.

Default branch in GitHub was changed to `dev`.

## Create An Alias
Create an alias for `git lg` if it is not yet created.
```bash
git config --global alias.lg "log --color --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr)%C(bold blue)<%an>%Creset' --abbrev-commit"
```

## Git Log Options
`git log` will show all commits, pointers for local HEAD, `dev` branch and remote `dev` branch and remote HEAD.

Show only one line in `git log`.
```bash
git log --oneline
```

Show short hash and commit description.

`git lg` is an alias command. It will also show date and username.
```bash
git lg
```

Show graph or connection of commits. It will show parents.
```bash
git log --graph
```

We can combine `oneline` and `graph` (`git log --graph --oneline`).

Additional information for every commit will show in `git log` (quantity of change in every commit).
```bash
git log --stat
```

See actual changes in every file in `git log` (this is inconvenient so use Sourcetree or VS Code instead).
```bash
git log -p
```

See a limited amount of commits in `git log` (ex. `git log -4`).
```bash
git log -<number>
```

We can combine it with `oneline` like `git log -4 --oneline`.

## Another Advanced Command
Another `git log` command is `git shortlog`.

Show summary of all commits in repository.
```bash
git shortlog
```

You can see authors who made more commits.

You can sort output in descending order.

Default sort is by author name.

You will see number of commits in parenthesis.

You will see commit descriptions for every commit.

Sort by quantity of commits with `-n`.
```bash
git shortlog -n
```

`-s` is to suppress all commit description (`s` is summary).
```bash
git shortlog -n -s
```

`-e` to see emails in every author.
```bash
git shortlog -n -s -e
```

## Filtering Commits By Author Or Keyword
Show commits made by author in `git log` (ex. `git log --author="AchillesJ"`).
```bash
git log --author="<name>"
```

Filter is a regular expression filter so we can enter parts of the name (ex. `git log --author="Achil"`).

`oneline` can be added.
```bash
git log --author="<name>" --oneline
```

Filter by word or sentence or something else (find all commits with `3.12.1` in commit description ex. `git log --grep="3.12.1"`).
```bash
git log --grep="<query>"
```

Can be combined with `oneline` (`git log --grep="dev" --oneline`).
```bash
git log --grep="<query>" --oneline
```

## Pretty Formatting Of Git Log
Set custom formatting of the output for `git log`.

See complete hash of all commits with `%H` variable in `git log`.
`git log --pretty=format:"%H"`

`%cn` is name of committer.
`git log --pretty=format:"%cn %H"`

Look at pretty formatting variables at `https://devhints.io/git-log-format`.

`%h` is short hash.
`git log --pretty=format:"%cn %h"`

We can put strings to output.
`git log --pretty=format:"Author of commit: %cn Commit SHA1 hash: %h"`

Commit date is `%cd`.
`git log --pretty=format:"Author of commit: %cn Commit SHA1 hash: %h Date: %cd"`

## Filter Out Merge Commits In Git Log
Merge commits are automatically created by Git so we sometimes want to only see commits made by humans.

We can filter out merge commits.

We can also set filter to only see merge commits.

Use `--merges` to only see merge commits.
```bash
git log --merges --oneline
```

In some cases, people don't merge branches in a traditional way and use rebasing with squashing instead.

Use `--no-merges` to filter out merge commits.

Show commits made by people or commits made during merging using other techniques.
```bash
git log --no-merges --oneline
```

There are other options for `git log` but these are the most useful ones.

## Change History With `git reset`
`git reset` modify Git history (destructive command) so use it with caution.

Avoid using destructive commands on any public branches (recommended).

Public branch is usually master branch or release branch or dev branch.

Those branches are usually checked out by different people.

When you modify history in those branches, it will lead to unexpected behavior on those branches on other computers.

You can safely use those commands on private branches and branches you are only currently working on like any feature branch (no other collaborators).

`git reset` allows you to discard some committed changes.

Let's say you made any commit and you are not happy with those changes and you want to discard that commit or several commits (you want to go back to previous state of your repository).

It is possible with `git reset`.

There are three options in `git reset` command (`--hard`, `--mixed` [default] and `--soft`).

1. Use `git pull`.
2. Use `git log`.
3. Remember hash of latest commit and previous commit.
4. We want to reset the state of repository to the previous commit so latest commit will be lost or discarded.
5. Copy the hash of the commit near the last commit and use `git reset <hash>` (`hash` is hash of a commit ex. `git reset 2c6a827`).
6. We will see there are unstaged changes and one commit is discarded in Git repository.
7. `git reset` is performed only in local repository.
8. Use `git status`.
9. HEAD points to `dev` branch and `dev` branch points to the new last commit.
10. We can stage those changes and commit them again.
11. Use `git add .`.
12. Create a commit.
13. A new commit will be created.
14. Use `git log`.
15. Copy hash of third to the last commit.
16. Use `git reset --soft <hash>`.
17. Create a new commit.
18. Copy hash of third to the last commit.
19. Use `git reset --hard <hash>`.
20. Use `git log`.
21. We don't see the other commits we saw before.
22. Use `git pull`.
23. We will get back all commits that were discarded.
24. Use `git log`.
25. Use `git reset HEAD~5` to reset the last five commits.
26. Use `git status`. Files are still in working directory so it is ok to stage and commit them again.
27. Use `git log` and copy second to the last commit.
28. Use hard reset with `git reset --hard <hash>` to delete files in Git repository, staging area and working directory.
29. Use `git pull` and since we used hard reset, working directory files in the commits were discarded so our local repository is in sync with remote repository again.

By default, Git discards commit or commits and also unstages files but changes were kept in working directory and it is a safe operation (if you want to continue working on your changes, you can do that from this point on).

With `git reset` command, you can reset to any commits in history and changes made will be preserved in working directory.

The default is `mixed` mode operation in `git reset`.

Mixed mode will:
- Discard commit.
- Discard changes in staging area.
- Keep changes in working directory.

Go to a commit and discard the skipped commits (`hash` should be hash of second to the last commit to remove the last commit).
```bash
git reset --mixed <hash>
```

Soft reset:
- Discards commit or commits.
- Keep changes in staging area.
- Keep changes in working directory.

Discard changes or commits in Git repository only.
```bash
git reset --soft <hash>
```

Hard reset:
- Discards commit or commits.
- Discard changes in staging area.
- Discard changes in working directory.

Discard changes or commits in Git repository, staging area and working directory.
```bash
git reset --hard <hash>
```

Hard reset is the most destructive option than the other two.

Use hard reset with caution.

We used `git reset` on a public branch (`dev`, `master` or `release` branch) but we didn't push to remote repository.

Destructive changes made locally won't be applied to public branch.

You can use `git reset` safely on any private branches and you are working on the branch alone and locally you can use `git reset`.

Reset the last n commits (ex. `git reset HEAD~3` to reset the last three commits).

Reset in mixed mode.
```bash
git reset HEAD~<number>
```

## `git revert`
`git revert` is the opposite of `git reset`.

`git revert` is not a destructive operation and it doesn't modify history and it can be safely used on any public branches like master, release or dev.

`git revert` revert a specific commit (just a single commit) and you only need the hash of the commit.

`git revert` will take the specified commit and inverses the changes made in that commit and then creates a branch new commit.

1. Use `git log`.
2. Remember the hash of the last commit.
3. Use `git revert HEAD`. Git will ask us if we want to edit commit description.
4. HEAD points to last commit in history so we don't need to remember the last commit's hash to use `git revert`.
5. A new commit will be created and we can even push it to public branch in remote repository if we have write access.
6. Use `git log -p`.
7. Use `git log`.
8. Copy the hash of a previous commit.
9. Use `git show <hash>` (`hash` is hash of commit ex. `git show f796ab498`).
10. Use `git revert <hash>` (`hash` is hash of commit ex. `git revert f796ab498`).
11. Conflicts will appear and we can't revert.
12. Use `git status` (there are unmerged paths and we need to resolve conflicts first then use `git revert --continue`).
13. Use `code .` to open in VS Code.
14. Go to `Source Control` to see files with conflicts.
15. Find the part with conflicts in the file then select that to keep (ex. `Accept Current Change`).
16. Do the same with the other files if there are multiple files with conflicts.
17. Save the files.
18. Use `git revert --continue` (error since we need to stage files first).
19. Use `git add .`.
20. Use `git revert --continue`. Git will ask us for commit description. Type `:wq`. Commit is created.
21. Use `git log`.
22. Copy hash of last commit.
23. Use `git show <hash>`.
24. We can push to origin or public branch in remote repository.

We can use `git revert` when we have pushed changes to a public branch in remote repository and other developers have pulled those changes.

If you want to revert changes, you don't have any other option except `git revert`.

You can only revert a single commit.

`git revert` will add an additional commit.

## Modifying Last Commit Using Amend Option
The amend option in `git commit` command is useful when you made a typo in the last commit.

You can adjust information in the last commit with amend option.

Git will create a new commit and old commit will be garbage collected.

This is a destructive operation so use it with caution and should be done on private branches.

New commit will have a new hash since it will have different content.

1. Use `git log`.
2. Use `git commit --amend -m "<description>"`.
3. Use `git log`.

Using `!` in commit description should be escaped like in `\!` or use single quotes in the string because `!` is used in history expansion for bash (ex. Use `git commit --amend -m "New message for the last commit\!"`).

To change author:
1. Use `git log`.
2. Use `git commit --amend --author="<details>"` (ex. `git commit --amend --author="Mike Githubber <mikegithubber@gmail.com>"`).
3. Git will ask us to edit commit description. Type `:wq` to use default description. Commit is created.
4. Use `git log`.

This command can't be used in older commits.

## Cherry-picking Commits
Cherry-picking allows you to take commit and insert it into currently checked out branch as last commit.

When we are in a feature branch and we have made multiple commits.

We just want to take one commit from feature branch and insert the commit into master or release branch as a bug fix or something.

We can use cherry-pick operation.

When we are in detached HEAD state and we have one or two commits there.

If we don't want to create a new feature branch and then merge it into release or master branch.

We just want to take one or both experimental commits then insert then into master or release branch.

We can use cherry-pick operation.

Try chery-pick:
1. Create a new branch.
2. Create new commits in new branch.
3. Go back to master or dev branch.
4. Cherry-pick commits made in dev branch.

1. Use `git checkout -b "temp"`.
2. Make changes.
3. Stage and commit changes.
4. Use `git log`.
5. Copy hash of latest commit.
6. If we don't want to merge `temp` branch into master or dev branch, we can cherry-pick the new commit.
7. Use `git checkout dev`.
8. Use `git cherry-pick <hash>` (`hash` is hash of commit ex. `git cherry-pick ddd8724`). New commit will be created in current branch which is dev branch.
9. Use `git log`.
10. Use `git checkout temp`.
11. Make changes.
12. Stage and commit changes.
13. Use `git log`.
14. Copy hash of latest commit.
15. Use `git checkout dev`.
16. Use `git cherry-pick --no-commit <hash>` (`hash` is hash of commit ex. `git cherry-pick --no-commit c908b3f0`). We will have changes that have not yet been committed in current branch. Changes are already staged.
17. Use `git status`.
18. Use `git status -v` to see changes in file (`-v` is verbose option).
19. Commit changes.
20. Use `git log`.
21. Copy lastest commit.
22. Use `git show <hash>`.

New commit created will have a new hash.

Cherry-pick operation is not a destructive operation.

We can apply changes quickly and easily with cherry-pick.

Creates a copy of commit from another branch into current branch (ex. `git cherry-pick ddd8724`).
```bash
git cherry-pick <hash>
```

Changes will be added and staged but no commit will be created (ex. `git cherry-pick --no-commit c908b3f0`).
```bash
git cherry-pick --no-commit <hash>
```

## Reflog Log Of All Git Operations
This is a very useful command.

Show entire history of all operations made in repository.
```bash
git reflog
```

This command only output changes made in your computer on your local repository.

Shows log of all operations.

By using the output of this command, you can revert back to the state that was in repository before performing reset operation.

Let's say you used reset on five commits back and you want to revert this operation. You will get five commits. This is possible with `reflog`.

The output we will see is hash of commit, refs like `HEAD` and `dev` which means they point to the commit they are in and then the counter for a specific reference like `HEAD@{0}`. The first line is always `HEAD@{0}` which means it is the most recent operation performed.

We will see all references of HEAD. All operations on HEAD.

Show the operations done on a branch (ex. `git reflog show temp`).
```bash
git reflog show <branch>
```

We can even use it on any branch like `dev` branch like `git reflog show dev`.

We will see actions performed on `dev` branch.

Since `git reflog` shows us the hash of commits, we can checkout a commit.

1. Use `git reflog`.
2. Remember the first line with `HEAD@{0}` and copy a hash of a commit.
3. Checkout the commit.
4. Use `git reflog`. Output will change.
5. We can also use `HEAD@{<number>}` with `git checkout` instead of hash.
6. Use `git checkout HEAD@{6}`. We will be in detached HEAD state six operations back.
7. Use `git checkout HEAD@{1}`. This will make us go to previous state or one operation back.
8. Use `git checkout dev`.
9. Use `git reflog`.
10. Use `git log`.
11. Copy hash of a previous commit.
12. Use `git reset --hard <hash>`.
13. Use `git log`.
14. Use `git reflog`.
15. We will see the latest operation is the `git reset` in the first line. If we are not happy we copy hash of commit in second line and use it with git reset.
16. Use `git reset --hard <hash>`.

We can use reflog when a destructive operation was used and we want to go to a specific state of the repository before the destructive operation was used.

Operations are stored in `reflog` for 90 days by default.

## Stashing
We can save uncommitted changes (temporary save) and we can later on retrieve those changes from the stash and apply changes to working directory.

Let's say you are working on a feature branch `temp`.

You have created files, modified files and staged changes.

Changes are not yet committed.

You then want to checkout other feature branch like `temp2`.

But you want to keep changes from `temp` branch. We can use stashing.

Stashing allows us to save uncommitted work.

After, we can go back to `temp` branch and retrieve changes from stash and continue work on them.

1. Create `temp` branch.
2. Checkout `temp` branch.
3. Make changes.
4. Use `git status`.
5. Stage files.
6. Let's say we want to go to `dev` branch and do some work there.
7. Use `git stash`. Changes in working directory and staging area in `temp` branch will be saved in the stash. COmmand will create temporary commit that will be stored in Git repository.
8. Checkout `dev` branch.
9. Let's say we made some work in `dev` branch and we want to continue working on changes in `temp`.
10. Checkout `temp`.
11. Use `git stash pop`. We will retrieve changes from stash. Stash file will not exist. It will be deleted. We have applied stash to branch.

Stash can be found with `ls .git/refs/stash` and `cat .git/refs/stash`. Copy hash of Git object. `git cat-file -p <hash>`. We will see commit object. Use `-t` instead of `-p` option in `git cat-file`.

## Stash With GitHub Desktop
1. Create `temp` branch.
2. Make changes.
3. Stage changes.
4. Let's say we want to checkout a PR which is checking out another branch. Each PR is bound to a branch. Click a PR.
5. Click `Leave my changes on temp` to use stashing. Work will be stashed on temp branch.
6. Click `Switch Branch`.
7. We will be in another branch.
8. Go to `temp` branch.
9. GitHub Desktop will show us we have stashed changes.
10. Click `View stash`.
11. Click `Restore`.
12. We will get the changes that were stashed and the will be applied to `temp` branch.

## Garbage Collection
Garbage collection is an automatic operation that Git performs from time to time to clean the repository.

Garbage collection will not only delete obsolete records, it will pack Git objects in a pack file.

A pack file is an archive of Git objects that allows you to make Git repository to be mush more smaller in size.

If you clone any repository, you download packed objects in a pack file and afterwards on demand, Git unpacks some of the objects that you are using.

We can undo changes (that were not yet committed) made in VS Code when we go to `Source Control` and click on a file's back arrow with the label `Discard Changes`. We can do the same thing in GitHub Desktop by going to `Changes` then right clicking on a file then choose `Discard Changes`.

We use `ls .git/objects`. We will see many folders.

Use `ls .git/objects/pack`. We see contents of `pack` folder.

We will see an `.idx` and a `.pack` file.

If we use garbage collection now, Git will leave some files in those folders and move some files into the pack file.

Git will decide on where to put files depending on how long we didn't used the files.

Git deletes unreachable objects or old references in `git reflog` by running garbage collection.
```bash
git gc
```

Use `ls .git/objects`.

There will be lesser folders.

Files were compressed into updated pack file.

Use `ls .git/objects/pack`.

We will see a different pack file name. Git will create new pack file and new index file.

## Squashing Of Commits At GitHub
In many public and large repositories with many collaborators and many PRs and many feature branches, the technique of rebasing with squashing is applied when merging a PR into main branch, release branch or master branch.

A commit may have three commit description. It is because a single commit can be constructed from three different other commits created in feature branch.

Instead of three commits, only one commit will be added after merging of a feature branch into `dev` branch.

The repository can have a small amount of merge commits.

It is because those guys don't use three way merge.

They use rebasing with squashing instead.

It is when every feature collapses into a single commit that is added to to main `dev` branch.

This is useful when you want to keep your history line of public branches pretty clean.

There are not many commits with multiple parents.

Such approach is broadly used in many different public repositories with many collaborators.

1. Create a new remote repository.
2. Clone it.
3. Create a new branch with the name `feature1`.
4. Checkout `feature1`.
5. Make multiple commits.
6. Push changes to remote repository.
7. Use `git push -u origin feature1`. This will create upstream branch for `feature1` branch.
8. Go to remote repository.
9. Create PR from `feature1` branch.
10. Click `Compare and pull request`. Then create the PR.
11. We will see three commits in the PR.
12. In `Conversation`, click drop down arrow near `Merge pull request` to select `Squash and merge` (the other options are `Create a merge commit` and `Rebase and merge`).
13. Click `Squash and merge`.
14. New commit will be created. We can edit the description of new commit. It will have three description from the three commits.
15. Click `Confirm squash and merge`.
16. Merge will happen and going to `Code`, we will only see one commit is added.
17. What heppened is rebasing with squashing because we won't see a merge commit.
18. Got to `commits`.
19. Click the new commit.
20. Go to local repository.
21. Checkout master branch.
22. Use `git pull`.
23. Use `git log`.

We will do the same action locally in terminal and we need to perform interactive rebasing. It is a bit complicated.

We can delete `feature1` branch since we have completed rebasing with squashing merge.

## Interactive Rebasing With Squashing In The Local Repository
We need interactive option or `-i` option.

1. Create a new branch `feature2` branch.
2. Checkout `feature2` branch.
3. Make multiple commits (three commits) with different descriptions.
4. Use `git log`. Copy the hash of the fourth to the last commit. It is because we have three commits we want to include in the rebase.
5. We will use interactive rebasing with squashing on the three commits.
6. Use `git rebase -i <hash>` (`hash` is the copied hash of the commit and the commit we need is the hash of the last commit before the creation of `feature2` branch).
7. Git will show us a strange output. We need to edit the file to squash all commits into one commit. It is the file that contains all three commits.
8. We will see all three descriptions of the three commits.
9. First commit is the first commit created in the `feature2` branch which is then followed by second and third commit.
10. If we want to include all three commits, we need to change the word `pick` in each line of a commit with the word `squash` (the output we want is where the first line is `pick` while the second and third line have `s` instead of `pick`).
11. We can use `s` instead of the word `squash`.
12. If editor in terminal is vim, we press `i` key to be in insert mode. Put `s` to the second and third line. Pres `esc` then type `:wq`.
13. We will see commit description. The description will be about the commit will be a combination of three commits. We will see description from three commits all combined in one description. If we are happy with the description, type `:wq`. Press enter.
14. Rebasing will be successful. Git will create one commit instead of three commits.
15. Use `git log`. We applied all changes from three commits and all changes are in one commit.
16. We can safely merge `feature2` branch into main `master` branch.
17. Checkout `master`.
18. Use `git merge -v feature2`.
19. Use `git log`.

We need to specify quantity of commits we want to rebase when using `-i` or interactive rebasing like `HEAD~3`.

## Git Development Workflow
This is about the usual development workflow when working on specific features in feature branches.

There are public and private branches.

Public branches are master branch, release branch or dev branch.

They are usually set as protected branches.

Only owners can merge PRs or other branches into the protected branches.

When a specific feature is completed, owner of repository merges PR for the feature branch into the public branch.

What sometimes happens is you are still developing your own feature while other features are being merged into public branch and very often you want to be up to date with other changes or other features.

In such case, you need to merge public branches into your current feature branch you are currently working on (to be up to date with all changes already applied to public branches).

In GitHub Desktop:
1. In `dev` branch.
2. If we have commits locally that were not yet pushed to remote repository and we want to be in the same state as remote repository, we will reset those commits.
3. GitHub Desktop don't have the feature of resetting commits to a specific commit in the current branch (if we right click a previous commit, we can only revert the commit so we will use the terminal).
4. Go to terminal.
5. Use `git log`.
6. Copy hash of the commit to where the remote HEAD and remote `dev` branch points to.
7. Use `git reset --hard <hash>`.
8. We will not see offer to push to remote in GitHub Desktop because local `dev` branch is in the same state as with the remote branch.
9. Create a new branch `feature1`.
10. Make changes.
11. Stage and commit the changes.
12. Checkout `dev` branch.
13. Merge another branch (a PR) into `dev` branch.
14. Go to `feature1` branch.
15. `feature1` branch doesn't have the changes that was just incorporated into `dev` branch.
16. We need to merge changes those changes from `dev` branch into the currently being developed `feature1` branch.
17. Merge `dev` branch into `feature1` branch (we want to be up to date with changes in main public branch).
18. Three way merge will be applied and a merge commit will be created.
19. To avoid creation of merge commits, you could perform `rebasing` instead and rebase `feature1` on top of master branch or release branch or `dev` branch.
20. There will be no merge conflicts.
21. It is not always the case, very often, if you are working on a specific feature for a long time and you didn't perform merge of public branch into feature branch for a long time as well and then try to do that, you might get in a situation with many many merge conflicts. In such case, you need to reseolve merge conflicts first and then complete merge.
22. Merge public branches like `dev` branch, release branch or master branch into your current feature branch very often to avoid the creation of merge conflicts (recommended).