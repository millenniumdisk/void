The new file is not untracked anymore and is ready to be committed.

The next command will work if you have not yet committed changes of specific file.

`git rm --cached <filename>` - enter name of file you want to take out of staging area back to untracked state or modififed state if you have not committed your changes but it doesn't remove file from working directory. If you have committed changes and you want to revert them back, you should use other command

The new file should have an untracked status.

```bash
git status
git rm --cached file3.txt
git ls-files -s
git status
ls
clear
git add fil3.txt
git ls-files -s
git status
```