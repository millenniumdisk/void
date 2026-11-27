git init
- initialize new empty git repository even when there are other files in the folder
- use while in current folder you want to create a git repository in
- after initializing a git repository, you can add files in the git repository
- will create new folder .git

`-> first-project git:(master)`
The word git will appear in Git bash terminal to indicate directory is under Git control and master is name of default branch. Bash shell in Mac don't show directory is under Git and also doesn't show current branch.

```
git init
```

```
cd Desktop
mkdir first-project
ls -la
cd first-project
git init
ls -la
```