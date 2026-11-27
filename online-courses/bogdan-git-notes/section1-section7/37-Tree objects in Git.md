Blobs don't store filenames of the original files. Tree object type in git is representation of directories and each tree may contain blobs and other trees. The structure of tree type is the same as the structure for the blob buy instead of the blob label inside the git object, it will be tree, size of tree, delimiter and contents. The contents of a tree is a row of strings.

One row consist of four field:

- File permission
- Type of object tree or blob
- Hash of file or tree (another name for hash is link)
- Filename or name of directory

This is where filenames or names of directories are stored that's why there is no need to store filenames inside blobs. Some trees may contain child trees. Some trees don't contain any child trees.