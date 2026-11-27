You will see a bunch of commits and commits are made almost every day. You will see hash of cimmit and merge line, author, date of commit and time zone. You will see description.
Most commits are merge commits, you will see two hash and that means that someone else has created pull request and author has merged specific pull request into master branch. That is why author of commits is the same person. Head points to master branch.
You will see same as in our project in HEAD. Contents of head file is default which is refs/heads/master.
You will see hash of last commit in history.
Same hash at the top.
Copy hash of last commit.
You will see description of commit object.
You will see tree, parents got two hash instead of one. you will see author, committer and it is GitHub which is different to author. You will see PGP signature and description of commit. Merge pull request `#505` from aesher9o1/master. You will see commit message.
Commit was made by another author.
Mike has just merged those changes into this project. You see commit object and you see pointer to tree object. Copy hash of tree. You will see tree object and it contains bunch of blobs and other trees.
Get hash of `a` tree.
Get hash of `assembler_nasm_macho64.asm`.
We see contents of blob which is a text file.
It contains instructions on how to print hello world in a specific programming language.
Get hash of `awful.yuk`. In awful language.
It is much shorter and just two lines of code.
It is executable python file.
Go to .git folder.
Go to objects folder.
We see only two folders: info and pack.
We don't see other folders that we have seen in our project. It is because Git has optimized this repo and all git objects are located in a pack file in pack folder. Pack file is 2.5 MB and there is a file with extension .idx contains index of for the git objects and that is internal optimization for space saving purposes. We can actually unpack this pack file and after unpacking, we will see a bunch of folders inside of the objects folder.

```bash
git log
cat .git/HEAD
cat .git/refs/heads/master
git log
git cat-file -p <hash>
git cat-file -p <hash>
git cat-file -p <hash>
git cat-file -p <hash>
git cat-file -p <hash>
ls
cat LICENSE
cat list_langs.py
open .
```