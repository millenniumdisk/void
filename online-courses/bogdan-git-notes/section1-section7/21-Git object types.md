Git object types:
- Blob
- Tree
- Commit
- Annotated Tag

Those four objects allow you to store all needed data required for file tracking (for tracking of changes of files and so on).

Blob - git stores any files with any extensions, either video files, pictures, text files are stored as blobs. A blob represents a single file in a git file system

Tree - with the help of tree object type, git actually stores information about directories. In other file systems, directories may contain files or be empty or be mixed with files and directories. Tree in git may be a set of blobs or set of blobs and other trees. Tree is representation of folder in git. Tree represents a directory.

Commit - with commit object type, we are able to actually store different versions of our project

Annotated Tag - annotated tag is persistent text pointer to a specific commit

For management of blobs and trees, we will use low level git commands like git hash-object and git cat-file

git hash-object - create new object in git structure
git cat-file - read git objects