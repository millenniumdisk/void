## Detached HEAD State

Normally, HEAD points to a branch. Detached HEAD state is when HEAD points to a commit.
- Checking out old commits won't show new commits in commits history.
- Checking out commits instead of branches is not the preferrable way to change the project version.
- It is not reccommended to create new commits while in detached HEAD state. After creating a commit while in detached HEAD state and then checking out a branch, the commits created while in detached HEAD state will be lost and deleted automatically by Git and you won't be able to return to those commits.