# Branch

A branch is just a pointer to a specific commit.
- The default branch is `master` branch or `main` branch.
- Sometimes the name of `master` is `release`.
- A Git repository can have many branches.
- Branch names can't have spaces.
- We use branches so that when we make changes in one, the other branches won't be affected.
- A branch is a reference. We can think of branches as bookmarks. 
- When creating commits in a branch, the branch will always point to the newest commit (this makes branches dynamic unlike tags which will always point to a commit).
- Used for collaborating with other people.
- Pointers for branches are in `.git/refs/heads` folder.
- Always create a new branch after initializing a repository and creating a commit.

Going inside `.git` folder with `cd .git/refs/heads`, we can see one file named `master`. Using `cat master` will show the hash of a commit. It means master branch points to a commit.
