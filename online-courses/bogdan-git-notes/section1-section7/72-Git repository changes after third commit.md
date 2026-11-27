Read contents of last commit. We will see pointer to new tree object. commit may have pointers to multiple parents. Get hash of new tree object. Tree object is empty. We deleted all files from working directory. That's why tree don't have links to any blobs or other trees. Staging area is empty now too. Working directory and staging area are now consistent. But there are still files, old files, in git repository. Git didn't delete any of the previously created files or folders in the Git repository. Note that all previous files and folders are still in place. That means that Git stores the entire history, all previous trees and blobs are still in git repository. We can quickly go to previous commits easily and check out previous trees and get access to the files that were actually deleted by last commit.

```bash
git log
cat .git/HEAD
cat .git/refs/heads/master
git cat-file -p <hash>
git cat-file -p <hash>
git cat-file -t <hash>
git ls-files -s
```