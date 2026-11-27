# Stage A File

Add files from working directory into staging area. New untracked files will become tracked (Git actually puts copies of files to the staging area). Be careful on what you add to the staging area.

Modified, newly added and deleted files will be affected by `git add`.

Stage a file from working directory (ex. `git add file1.txt`).
```bash
git add <filename>
```

Stage all files from working directory (in a new Git repository, this can be used a lot but later on we might end up staging a lot of untracked files we don't want to be staged so use `git add -u` instead).
```bash
git add .
```

Stage modified files that has been tracked before by Git and no new untracked files will be staged (`-u` means update).
```bash
git add -u
```