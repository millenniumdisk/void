The created commit is root commit.
There are two files in working directory. Those files are still located in git staging area. Those files are in working directory and staging area. Those two files are also in git repository as blobs but for simplicity the git tree and git commit objects are hidden for simplicity but they are in git repository.

Basic Git commands:
- `git status` - current state of git repository
- `git add` - add files to staging area
- `git commit` - write changes to git repository
- `git log` - history of changes (commits)
- `git checkout` - checkout commit or branch

```bash
ls
ls -l
git ls-files
git ls-files -s
find .git/objects -type f
```