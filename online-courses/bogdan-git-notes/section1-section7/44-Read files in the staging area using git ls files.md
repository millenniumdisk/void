We can read contents of staging area or index using git ls files command.

`git ls-files -s` - list files in the staging area. -s means display output in table format. The output displayed will contain permission, hash, 0 and filename. 0 means that the files in staging area are the same with the files in git repository. Those files were not changed.
It is time to take files from staging area and put them into the working directory.

```bash
git ls-files
git ls-files -s
```