git diff

list_langs.py will be modified

two lines spaced far between each other were modified

file is not yet staged and not yet committed

```bash
git status
git diff
```

git diff will give an output

a/list_langs.py is previous version of file
b/list_langs.py is modified version of file

go to vscode and click modified file and you will see split view of the two files

left is a file and right is b file
left is old file and right is modified file

a is previous version
b is new version

hash of a will be displayed and then hash of b file will be displayed as second hash

b hash is provisional hash

git creates new blobs in git repo only after committing
b object is not created yet

you will see file permissions

--- means old file
+++ means new file

when using git diff or using github desktop
git will not show us entire file and will not show us all changes that were made in the file

file may contain thousands of lines

git only shows changed sections

if there's a number like

@@ -3,6 +3,8 @@

- is old file
3 is start of line in old file
6 is total number of lines in old file
+ is new file
3 is start of line in new file
8 is total lines in new file

@@ -11,7 +13,7 @@
11 is start of old file
7 total lines

13 is start of new file
7 total lines

the code that appears after @@ can be copied to find it in the file

press down arrow key to scroll down in git diff
`-a` in git commit adds changes to staging area

git diff will be empty if no changes were made
```bash
git status
git diff
cd Desktop/hello-world
git cat-file -p <a file hash>
git cat-file -p <b file hash>
git commit -m "Changed list_langs.py" -a
git cat-file -p <b file hash>
```