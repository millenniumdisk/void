You can create multiple branches in a single git repository. You can create many different commits in your project. In different branches, you can create different commits.

Your working directory may contain only one single version of your project at any moment of time.

How Git knows which branch is current? Where does Git stores information about current branch?

Every branch is just a pointer to a specific commit. This pointer doesn't change if you don't make any new commits inside of a specific branch. Our current branch master points to second commit.

We may have multiple branches but inside the file opened previously, we don't see anywhere that the branch is current.

How does Git understands that master branch is current branch? That is where head is used.

Head is just a pointer to a specific branch or specific commit. Head can only be one. There may be multiple branches, multiple commiits but head is always just one. It is a pointer to current snapshot of your project.

Head is just a reference to the currently checked-out branch or commit.

- HEAD is locally significant - if you work in distributed project and you host your project on GitHub, you can move head as you want, it will be moved only locally in your project, on your computer. It will not affect in some way remote repository or remote developers.
- pointer is located in the .git/HEAD file - Git stores this pointer in a file called head in the root of the Git folder
- default pointer is `ref: refs/heads/master` - the path is familiar to you, this file stores pointer to last commit inside of master branch. We see just one string in HEAD file. We will see hash in the path inside which is hash of second commit. It just means head at the moment is just a pointer to master branch and master branch points to second commit. We will create one new commit, master branch pointer will move to this new commit and head will move of course, along with master branch because contents of head file will not change, it still points to refs/heads/master file. That's the default contents of the head file.
- change reference to specific branch `git checkout <branch>` - you can easily change position of the head and you can point it either to a specific branch or specific commit. If you want to point head to specific branch, you should use command `git checkout <branch_name>` and `git checkout master` if you want to get back to master branch.
- Change reference to specific commit `git checkout <hash>` - You can also move head to specific commit instead of branch, for that you should use the same command `git checkout <hash_of_commit>`. You can move head to first commit. Head will point to the commit checked out. master will still point to the second commit but head will point to the first commit.

```bash
clear
cd ../..
ls -la
cat HEAD
cat refs/heads/master
```