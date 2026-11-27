We see nothing when we list files because we deleted all three files in our repository.
Create commit while in new branch. Current branch tracks new commits.
After commit, you will see branch and hash of new commit. We see we are in BR-1 branch. Nothing to commit.Working tree is clean. There is a single file in working directory and there is a single file in staging area. It means working directory and staging area and git repository are consistent or the same.

```bash
clear
git branch
git checkout -b BR-1
git branch
ls
echo "Hello, Git" > file4.txt
ls
cat file4.txt
git status
git add file4.txt
git status
git commit -m "First commit in the BR-1 branch"
git status
ls
git ls-files -s
```