Copy the hash of the new commit and use git cat file command to see contents of commit. We will see pointer to parent commit Copy hash of parent commit. Use git cat file to read parent commit. We will see our very first commit which don't have a pointer to parent commit. All next commits in your project will have parent that points to parent commit. In second commit, you see pointer to tree object and this tree object is a brand new object in git repository that is why it got a different hash to the other commit's tree. If we look at git folder, there are new folders in the objects folder. Look the contents of the tree by copying its hash in second commit. The new tree contains three files.
Three new git objects are created after new commit. One for the new file, another for the new commit and last is for the tree of the commit.
```bash
clear
git status
git log
clear
git cat-file -p <hash>
git cat-file -p <hash>
git cat-file -p <hash>
git log
```