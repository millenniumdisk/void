Get hash of new commit and use git cat file on it.
You will see contents of commit. You will see tree and hash and it is the pointer that points to the tree object. Next is author of commit and committer is the person that has committed changes or the one who issued the git commit command and author and committer is usually the same person. You will see timestamp or when the commit was made formatted in Unix time stamps. Current time in seconds since 1 Jan 1970 and time zone. Last is description of commit.

```bash
git cat-file -p <hash>
git cat-file -s <hash>
git cat-file -t <hash>
```