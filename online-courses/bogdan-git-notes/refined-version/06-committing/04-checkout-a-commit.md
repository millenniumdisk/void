# Checkout A Commit

Normally, HEAD will point to a branch.

Change the project version. Checkout a commit by specifying a commit's hash. HEAD will point to the commit (we will go into detached HEAD state). Staging area and working directory contents will change.
```bash
git checkout <hash>
```