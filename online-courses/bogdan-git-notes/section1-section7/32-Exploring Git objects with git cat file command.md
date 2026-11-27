git cat-file - this command got options and it requires hash of object that exist in git repository

Copy the hash of created object with the command git hash-object. Blobs are used to store raw files in git. If the hash is wrong, it will not display anything in terminal because object doesn't exist.

`git cat-file -p <hash>` - contents of the object will be printed to terminal
`git cat-file -s <hash>` - size of the object will be printed to terminal
`git cat-file -t <hash>` - git type of the object will be printed to terminal

```bash
git cat-file -p <hash>
git cat-file -s <hash>
git cat-file -t <hash>
```