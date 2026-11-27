Most commonly used commands for Git branches management:
- `git branch` - list all local branches and currently checked out branch will be marked with asterisk
- `git branch <name>` - create a new branch and no spaces allowed in branch name
- `git checkout <name>` - check out a specific branch or commit with hash (detached head state)
- `git branch -d <name>` - delete specific branch. With -d, you can only delete merged branch. If branch was not merged, you will not be able to do that with -d. You should use forced delete with capital D or -D.
- `git branch -m <old_name> <new_name>` - rename a specific branch
- `git checkout -b <branch_name>` - shortcut for creating a branch and checking it out automatically. If you use -b option, this branch that you specify should be absent at this moment and only in this case the branch will be created and automatically checked out.