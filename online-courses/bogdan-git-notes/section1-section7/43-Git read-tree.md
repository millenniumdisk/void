To retrieve files from git repository and put them into staging area, we should use git read-tree command.

`git read-tree <hash>` - requires hash as argument (hash of the tree object). git will try to find git object with the hash. If the objet is found, it will take the entire tree under this object and put it into staging area.

Two files should appear in staging area (no tree because it is root tree).

Get hash of the tree. Using find .git/object, we can't see types of git objects stored in those files. At the moment there is no other way to get information about that except git cat file command because at the moment we have files only in git repository. There are no pointers, no commits, nothing. Only three objects in git repository.

Use git cat file command with tree hash and -t to see type.
Use hash of tree in git read tree command. Nothing will happen but we will see yellow cross sign in command prompt. Now we have two files in staging area. We will examine staging area next.

```bash
clear
find .git/objects -type f
git cat-file <hash> -t
git read-tree <hash>
```