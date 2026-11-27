We see yellow cross sign in command prompt.

`git status` - check status of our git project

There are no commits yet. We are on master branch and there are changes to be committed and those changes are located in a staging area or index.

Another importance of staging area or index: if you want to create a new commit, you must have some changes and those changes must be placed into the staging area or index.

We will see two files located in index and that's why we are able now to commit those changes.

`git commit -m` - create commit. With -m, you are able to add description to your commit.

Yellow cross sign will disappear after git commit command because there are no changes to be committed.

The commit was created on default master branch that is why we see master in the result of git commit command. The commit is our first commit in our project that is why it is called root commit. It doesn't have any parent commits. It will show a hash which is the hash of the newly created commit just like how git objects must each have a hash.

```bash
clear
git status
git ls-files -s
clear
git commit -m "First commit in the project"
```