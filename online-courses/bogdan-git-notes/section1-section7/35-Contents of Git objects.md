Git object consists of four fields:
- Object Type
- Object Length
- Delimiter
- Content

Content + Object Type + Object Length = Hash

Ex. of a blob
- blob - type
- 11 - length
- \0 - delimiter (null character)
- Hello, Git - content

It doesn't matter how object is created, there are always only four fields inside of actual git object in git database. Two ways to to prove that. There are two ways. First is to read contents of git object directly and second is by creating hash of those contents.

Copy hash of the very first object. Don't use git cat-file but just cat command. We will not see anything displayed in terminal because git stores files in compressed binary format so we can't read them directly in such a way. If you want to read contents of git object, install python and use zlib utility in order to uncompress specific git object.

Create new tab in terminal with command + t.
If you see \0, use another command `echo -e "blob11\0Hello, Git"` to interpret escape characters.

Use shasum and the hash will be the same with the very first git object which means the contents used was a combination of type, length, delimiter and content. If you use other shell, not iterm or zsh, you will get a different result. It may be because of a different interpretation of the escape character so add -e to echo command.

Use options of command to see type and size of the newest created git object and them generate a hash using shasum and contents of the newest file with delimiter.
Let's find out how to create file names for the blobs.
Filenames for the blobs are stored in trees and tree is another object type in git.

```bash
clear
cd .git/objects
ls -la
cd 44
ls -la
cat <hash>
echo "blob 11\0Hello, Git"
echo "blob 11\0Hello, Git" | shasum
echo -e "blob11\0Hello, Git" | shasum
clear
echo -e "blob 30\0Second file in Git repository"
echo -e "blob 30\0Second file in Git repository" | shasum
```