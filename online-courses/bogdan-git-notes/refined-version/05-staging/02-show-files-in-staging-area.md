# Show Files In Staging Area

Show all files that are in the staging area. If there is no output, it means that the staging area is empty. Always use this.

Read contents of staging area. We will see filenames of files in the staging area (low level command).
```bash
git ls-files
```

Option `-s` will to make the output be in table format. Permissions, hash, a digit and filename will be listed for each file. The digit can be `0` which means the files in the staging area are the same files in Git repository. It means those files were not modified.
```bash
git ls-files -s
```