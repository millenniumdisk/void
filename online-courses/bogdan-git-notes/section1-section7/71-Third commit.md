We see that head points to master. Changes are not yet staged which means that before committing, we should stage those changes first. Deleted state is another state of file. Deleted state is similar to modified state. Those files are deleted only in working directory.  Add files to staging area. Dot means all deleted, modififed or untracked files will be added to staging area. We will see changes are ready to be committed. Highlights to files are now green. In GitHub desktop, we see files are marked for deletion. In history, there's only two commits. Go back to terminal. If you don't specify commit message using -m option, you will be asked to enter it in the text file that will be opened in default text editor. Vim is default editor in unix-like systems.

Vim has two different modes of operation: insert mode and command mode. Default mode is command mode. To make changes inside the file, enter insert mode by pressing I key. You will see insert mode. Type Third commit. Exit insert mode by pressing escape. In command mode, type `:wq` to save changes and exit editor. w is for write and q is for quit. Three files were deleted.

```bash
git log
clear
cd ..
ls -l
rm file1.txt
rm file2.txt
rm file3.txt
git status
git add .
git status
git commit
```
