A short hash will be used to represent blobs around 6 characters long.
We will create a tree with pointers that will point to the two objects created previously. We will use the filenames file1.txt and file2.txt. Types will be blob and file permission will be 100644.
We will use another low level git command: git mktree.
Close other tabs except one where we're inside the project folder.

While in project folder:
`find .git/objects -type f` - list all files in the objects folder inside the git folder and f means files (we will see three files)

We will create file with objects information inside the tree and then use those to a pipe and create a tree:
`cat filename.txt | git mktree`

We will create file with tree contents in desktop.
Create new tab and go to desktop. We can use touch or nano to create file.

Add the information inside temp-tree.txt as tree contents. Use previous command to see hash and copy them. Paste hash and remove / in hash. At the end of hash, press tab then type name of file. File permission + blob + hash + name of file.

Go to end of line in nano with ctrl + e.
Ctrl + o to save file. Press enter. Ctrl + x to exit.
List files in desktop. Go to project folder.
We will see hash of new object after using git mktree.

```bash
ls -la
find .git/objects -type f
clear
git mktree --help
cd Desktop
nano temp-tree.txt
find .git/objects -type f
ls -la
cat temp-tree.txt
clear
cat ../temp-tree.txt
cat ../temp-tree.txt | git mktree
```