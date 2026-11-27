

remote repository isn't changed because we don't control the repo

if we want to commit to the repo, we need to open a pull request and author may merge pull request or not

commits made are only local on computer

we are in new-feature branch and it points to last commit

new-feature branch contains file new version

contents in working directory you can see the files in vscode will change because master branch will contain old version

you will not see new commits made in new-feature branch in master branch
```bash
git log
cat .git/refs/heads/new-feature
git log
git checkout master
git log
```