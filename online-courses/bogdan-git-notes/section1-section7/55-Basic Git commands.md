`git status` - you will get current state of your git repository. This will show you current branch and if there are some changes ready to be committed. If you change some files or add new files into the working directory, this command will show you those changes

`git add` - helps you add files to staging area, but of course those files must be already located in working directory. This command takes files from working directory and places them into the staging area.

`git commit` - this command writes changes to git repository. This command creates new commit object in git repository and it also creates new blobs and trees if it is needed. For ex., if you create new file in working directory, then place it into staging area using git add command and after committing changes then git will create new blob in git repository.

`git log` - show history of the changes that were made in your repository. It shows you history of commits and you can read information about all commits that were made easily.

`git checkout` - you can check out any commit or branch and checking out means that files are taken from git repository and placed into working directory. Using git checkout command, you can travel between different versions of your project or different commits or branches. This command will completely override contents of your working directory.

Other basic Git commands that are used for interaction with remote Git repository:
- `git pull`
- `git push`
- `git fetch`
- `git clone`