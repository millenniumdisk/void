## Delete Local Tracking branch

1. Checkout a different branch.
2. Use `git branch -d <branch>` to delete a local branch that is a tracking branch.

If we delete the new local branch that is a tracking branch, we will get a message that the local branch is not yet merged to HEAD. We can delete local branch since there is a remote branch.