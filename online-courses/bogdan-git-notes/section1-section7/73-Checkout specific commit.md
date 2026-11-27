To get hash of second commit, we can use GitHub desktop and click history or in terminal see the contents in .git/HEAD and look contents in path, copy and paste what you will see, you will get hash of commit which is third commit which will contain parent which is second commit. git log can also show second commit hash. Use hash of second commit with git checkout command. Head moved to second commit. Instead of master, we will see hash of second commit. We are located in detached head state. Normally head points to the branch and before detached head state, head is pointing to master branch. But now head points to specific commit, not the branch. This state is called detached head. When head points to specific commit, instead of pointing to specific branch.
In detached head state, we can look around, make experimental changes and commit them, and we can discard any commits we make in this state without impacting any branches by performing another checkout. In detached head state, we can also create new branches and retain commits that we create in detached head state with `git checkout -b <new-branch-name-to-create>`.
Head is now pointing to second commit. HEAD file changed its contents to commit hash instead of `ref: refs/heads/master` which is reference to master branch. Now it is just a reference to a single commit. Second commit. 
Let's check what happened to master branch. Contents is still the same. Master branch still points to last commit. It means that git checkout command doesn't do anything with branches. It just moves head pointer, nothing else.
Let's check what happened to working directory and staging area.
We see three files. It means we have moved to another version of our project. By simply moving head pointer, we move to specific version of our project to specific snapshot. We check all the contents of the staging area. We see three files as well. That is git checkout command in action. It has replaced contents of staging area and working directory and now contents of those areas are the same.
Use hash of second commit to go to first commit by copying and paste the parent of second commit hash with git checkout command. In GitHub desktop history, we only see two commits in history. Moving the head pointer between different commits or branches we are like traveling back in time.
If we use git log, we only see two commits and head without pointer to any branch (or head is not pointing to any branch) which means we are located in detached head state. When head points to just a single commit.
Commit hash we see in command prompt changed from second commit to first commit.
We read contents of head file and we see hash of first commit. It means we moved head to first commit. Head is pointing to first commit in our project and this commit is a wrapper of the tree that has two links to two blobs.
Contents of working directory and staging area should be replaced again after using git checkout command. We should just see two files in working directory.
Display contents of index or staging area. Again, staging area and working directory are consistent. We also see hash of first commit in command prompt. We will only see one commit in git log command. Head points now to just the first commit, it doesn't see all further commits (head don't see future commits).
Head now points to master branch and we see all three commits.
Head file now got the same contents as before and this contains pointer to last commit. If we open GitHub desktop, we see all three commits again and we see current branch is master. Next time is about why do we actually need branches, how can we use branches, we will try to create new branch.
```bash
clear
cat .git/HEAD
git cat-file -p <hash>
clear
git checkout <hash>
cat .git/HEAD
cat .git/refs/heads/master
ls -l
git ls-files -s
git cat-file -p <hash>
git log
git checkout <hash>
cat .git/HEAD
ls -l
git ls-files -s
git log
clear
git checkout master
git log
cat .git/HEAD
cat .git/refs/heads/master
```