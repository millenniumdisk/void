# Head

HEAD is a reference that points to the current branch or commit.
- The working directory can only be in one version of project at a time.
- HEAD points to the current project version so it automatically moves when pointing on a branch.
- HEAD is locally significant.
- File location is at `.git/HEAD`.
- Default pointer is `ref: refs/heads/master`.
- There is only one HEAD.

In `.git`, we can check contents of HEAD file with `cat HEAD`. We will see `ref: refs/heads/master` and when we use `cat ref: refs/heads/master`, we get hash of commit that the current branch points to.