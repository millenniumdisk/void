Get hash of tree object in newest commit in BR-1 branch. We will see first commit's hash.
Get hash of the output we see in command prompt and check its contents. It is type blob.
We look at contents and we see "Hello, Git".
It means Git has reused an existing blob. file1.txt and file4.txt have the same contents: "Hello, Git".
Git has reused existing blobg for file with another name. Filenames are stored in the trees. There is no need to create new blobs with the same contents.Every file that is created in objects folder has filename that is based on hash of the contents of the blob. If contents are the same, hash will be the same as well.
Get hash of first commit.
Look at contents of commit by using its hash. Get tree hash inside first commit contents. You will see file1.txt got the same hash as file4.txt. Git has simply added pointer to existing blob (tree points to blob).
Next is about how to clone remote repositories and how to explore real world projects created by other people.

```bash
git cat-file -p <hash>
git cat-file -t <hash>
git cat-file -p <hash>
git log
git checkout <hash>
ls
cat file1.txt
git cat-file -p <hash>
git cat-file -p <hash>
git checkout BR-1
ls
git checkout master
ls
```