We use git add to put files from working directory to staging area and when git commit is used, files are moved from staging area to git repository.

It is possible to move files from working directory to git repository with only one command of git commit without using git add but under the hood, files will be placed to staging area.

When you have more than one commit in the project, you can jump between different versions of your project by jumping between commits by using git checkout command. You can use git checkout command to retrieve specific version of your project from git repository. With this command, git retrieves files and folders from git repository and puts them into the working directory and under the hood this command also replaces files in the staging area. After checking out specific version of the project, you can easily move on and make any changes, add new files to your project, commit those changes and so on.

File states in Git areas:

Working directory:
- Untracked - file only exist in working directory
- Modififed - use git add to put this file to staging area
- Unmodified - remains in all three areas

Staging area:
- Staged - this file is still located in working directory but is only written in staging area for simplicity's sake. If git commit is not used, the file in git repository is an old version of the staged file.
- Unmodified

Git repository:
- Unmodified