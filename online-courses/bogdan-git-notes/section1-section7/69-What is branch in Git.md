Branch is just a text reference to a specific commit, nothing else.
You can switch between different branches. Current branch may be only one and by default this current branch is master branch. Branch name can't have spaces inside of it. Master branch is not pointing to the newest commit in project. We only see one file which is master and contents is one line which is hash of last commit in the branch.
Head is pointer to the master branch.

Branch
- default branch is master
- multiple branches can exist in the same repository
- pointers for all branches are located in .git/refs/heads folder (inside of it you will find pointers for all branches that are created in your project)
- current branch tracks new commits (let's say there are two branches: master and new-branch, current branch is master and you added some commits then you switched to new-branch and also added some commits then switched back to master, you will not see the new commits in master because new ones are only added to the current branch but branches can be merged and rebased)
- branch pointer moves automatically after every new commit (but of course name of branch does not change, branch pointer will always point to the new commit object)
- change branch with `git checkout <branch_name_you_want_to_change_to>`

Examples of branch names: master, new-branch, DEV-1512 (this number may mean number of the ticket that was assigned to a specific developer, this prefix may represent short version of the project name or microservice name that is developed by a group of people)

```bash
clear
cd .git/refs/heads
ls -l
cat master
git log
```