# Merge Conflict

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
