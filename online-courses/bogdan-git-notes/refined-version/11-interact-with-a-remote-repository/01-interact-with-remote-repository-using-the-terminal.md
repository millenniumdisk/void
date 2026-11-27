# Interact With Remote Repository Using The Terminal

`git add`, `git commit` and `git checkout` are commands used in local Git repository.

Commands to interact with remote repository:
- `git pull`
- `git push`
- `git fetch`

We usually push changes that were already committed to local Git repository to remote Git repository.

One must have write access in order to push to a remote repository.

It is a good practice to have a preparation phase where testing happens in the local computer and features are verified.

Push after being sure 100% that your changes won't break anything in the project.

After the remote repository is updated, get the updates and apply them to your local Git repository with `git fetch` and `git pull`.

`git fetch` doesn't update local working directory and staging area so we can say it is a non-destructive operation.

The files and folders you see won't be affected by `git fetch`.

`git fetch` only updates the local Git repository.

`git fetch` will download updates from remote repository to your local Git repository.

`git fetch` Example:
Let's say a new branch was created in remote repository.
1. The new branch will not be created automatically in your local Git repository.
2. `.git/refs/heads` is where branches are located.
3. After using `git fetch`, `.git/refs/heads` in your local Git repository will be automatically updated.
4. You will then be able to see new branches that were created in remote repository.

`git pull` will write changes in local working directory (destructive operation).

`git pull` will do some actions under the hood.
1. Perform `git fetch` to update local Git repository.
2. Merge changes into local working directory (if there are any new changes from remote repository).
3. Applies changes to staging area too.

`git pull` Example:
Let's say we want to create a new file in master branch in remote repository.
1. Clone remote repository.
2. Check out master branch in local Git repository.
3. In remote repository, make changes (ex. a new file) and commit them in master branch.
4. In local Git repository, use `git pull`.
5. Remote changes will be fetched and local Git repository will be updated.
6. After fetching, Git will merge remote master branch into local master branch (fast forward or three way merge).
7.  New file will be created in local working directory.
8.  Staging area will also be updated.
