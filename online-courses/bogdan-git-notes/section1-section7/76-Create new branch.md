At the moment there is only one default branch which is master and currently checked out branch is marked with asterisk.
New branch temp is created but we still remain in master branch. We don't automatically check out new branch.
We see two files: master and temp.
Those files actually contain pointers to specific commits. Every branch is simply a wrapper for a commit. It is pointer for master branch. We see hash of third commit. Contents of temp file are the same as master file. Which means newly created temp branch points to the same commit as master branch. It is the third commit. It means that when you create a new branch, it will be based on the last commit on the current branch. We have created new temp branch while we are working on master branch. That's why temp branch was created based on the master branch and that's why pointers match.
We see currently checked out branch is master branch. We see new branch name. Head pointer moved to the newly created branch.
We will see new reference in head file because we checked out the new branch.
But we still see hash of third commit. It is because we have not yet created any new commits in the new branch. It is still the same as before.
We see again the reference is to master branch.
That is how you can change branches easily and quickly, under the hood, Git just replaces contents of the head file.
temp branch is a wrapper to the same commit as master branch, third commit.
Rename branch.
Delete branch. We see branch was actually a wrapper for the commit with its hash we see in the output after deleting.
Git allowed us to delete this branch with -d. In our case, we didn't make any new commits inside of this new-temp branch. That's why Git has successfully deleted the branch. We didn't lose any information or any new commits that were made inside of the new branch.

```bash
git branch
git branch temp
git branch
ls .git/refs/heads
cat .git/refs/heads/master
cat .git/refs/heads/temp
cat .git/HEAD
git checkout temp
cat .git/HEAD
cat .git/refs/heads/temp
git checkout master
cat .git/HEAD
git branch -m temp new-temp
git branch
git checkout new-temp
git checkout master
git branch -d new-temp
git branch
```