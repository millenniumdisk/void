# Staging Area

The staging area is in the middle of the working directory and Git repository.

Files will always pass through the staging area in storing and retrieving operations.

When creating a commit, it is made up of many steps:
1. Make changes in working directory.
2. Add the files to the staging area (Git will only put copies of the files in the staging area in the background).
3. Create a commmit in the Git repository.

When checking out a different branch or commit, it is also made up of many steps:
1. Checkout a different project version by specifying a branch or commit (Git will access the Git repository and get the files).
2. Git will automatically put the files in the staging area (Git will only put copies in the staging area and this action will happen in the background).
3. Git will put the files in the staging area into the working directory. This will change the contents of the working directory (Git will only put copies in the working directory).

