There are four commits while inside BR-1 branch. We see entire history and head is pointing to BR-1 branch. Get hash of lastest commit. Parent of latest commit is third commit. We have created BR-1 branch from master branch at the time when we made third commit. Copy hash of parent.
Go to GitHub Desktop. We are in BR-1 branch. In dropdown, we see master branch. Clicking the master branch switches branch easily. Go to history of BR-1 branch and we see four commits.
Head now points to BR-1 because we checked it out. Master branch still points to third commit. We see hash of third commit. BR-1 branch points to latest commit. BR-1 branch is a wrapper for the new commit object and head moved with BR-1 branch. Head is reference to BR-1 branch and current branch tracks all commits and pointer moves automatically.

```bash
git log
git cat-file -p <hash>
git cat-file -p <hash>
cat .git/HEAD
cat .git/refs/heads/master
```