.git/HEAD points to new branch
modify a file in nano
cross will appear to signify there are changes to add to staging area (files that were not committed yet)
change another file in vscode
delete a file
if you click changes in git tab of vscode, you can see file's two version to compare old and new ver.
in github desktop, there are 3 changes
you can see in gh desktop that current branch is new branch
index and working directory are now consistent or the same
you will see that the cloned repo is connected to remote repo and latest commit in local git repo is ahead of remote repo because origin is not pointing to latest commit
master branch is not also pointing to latest commit
in gh desktop, still in new branch, no changes to commit, history tab
no changes in vscode
```bash
git branch new-feature
git branch
git checkout new-feature
cat .git/HEAD
ls
nano README.md
git status
git add .
git ls-files -s
git status
git commit -m "Modified Readme, adjusted HEX file and removed parse.p file"
git status
git log
```

`git ls-files -s` - list files in staging area
`ctrl o` - write changes in nano
`ctrl x` - exit nano