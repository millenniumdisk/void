There is no other tree that points to the previously created tree so it means that the previously created tree represents root directory. If we want to create a folder with name, we can create a tree with the two blobs and it is between the tree and two blobs but we will not create another tree.

Command + shift + . - hide the hidden folders in the project directory (hides .git folder)

We can examine all files currently located in staging area or index:

`git ls-files -s` - list files in the staging area

 In the command above, the -s or --stage option is used to display the staged contents' object name, mode bits, and stage number.
 
Staging area or index is empty.

```bash
clear
git ls-files
```