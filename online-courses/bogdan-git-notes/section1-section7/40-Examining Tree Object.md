Delete temporary file in desktop then go to project folder.
The f after -type means file. Enter the hash of the tree when using git cat-file -p too see contents of tree object. Entering 3 instead of hash will be an error. Enter first four characters of hash and it may work.

We will discuss how to retrieve files from git repository and put them into a special area called staging area or index.

```bash
rm temp-tree.txt
ls -la
clear
find .git/objects -type f
git cat-file -p <hash>
git cat-file -s <hash>
git cat-file -t 3
git cat-file -t <hash>
```