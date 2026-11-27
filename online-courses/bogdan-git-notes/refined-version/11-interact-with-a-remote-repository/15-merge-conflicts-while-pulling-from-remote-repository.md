# Merge Conflicts While Pulling From Remote Repository

When `git pull -v` is used and there is a message of `Merge conflict`, it means that there is a merge conflict in one or more files and we need to fix them. Any editor can be used to open the file with conflicts.

The changes with the label `HEAD` or `Current Change` are the changes from local branch or receiving branch.

The changes with the hash of last commit and the label `Incoming Change` is from the remote branch. We see hash of last commit because it is the hash in FETCH_HEAD.

In staging area, we can see numbered files 1 to 3. 1 is common, 2 is file from receiving branch and 3 is from remote branch.

Removing the whole section with conflicts is ok to write a new content. The part of the file that doesn't have any conflicts should stay as content though then save the file.

Use `git commit -a` to add all changes to staging area and then commit them. Git will ask us for commit description. Enter `:wq` to use defuault description.
