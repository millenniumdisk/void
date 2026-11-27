git add command needs an argument. Just using git add without arguments won't work.
`git add .` - change the state of all untracked files and modified files into staged status. You can also stage one specific file. If you want to stage only one file, you should type filename of this file. The new file will appear in staging area.

```bash
git add
git add file3.txt
git ls-files
git ls-files -s
```