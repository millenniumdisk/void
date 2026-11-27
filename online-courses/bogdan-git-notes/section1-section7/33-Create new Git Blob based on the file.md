`echo "Hello, Git" | git hash-object --stdin -w` - no need for filename as file where contents will come from

`git hash-object <filename> -w` - create git object based on existing file (we don't need to use echo and stdin but we need to create a file first with contents)

We will create file in desktop then create new git object.
Command + t - new tab in terminal

When creating new file, we can use touch command or nano or by writing contents to the file using >.
Go back to first project folder and create new git object based on the file.
We need path of the created file.
.. is Desktop or parent of current directory.
We will get hash of new file and -w will write new object to repository. New folder and object will be created in git folder. Let's read contents of new git object. Copy hash of new object and clear terminal. We don't need the old file so we'll delete it. Go to another tab and go to Desktop. Use rm command. Git object is still in git repository. Git repository stores files independently in its own file system in the objects directory. It is a separate database with separate files.

Git blobs don't have filenames.

```bash
clear
command t
cd Desktop
echo "Second file in Git repository" > new-file.txt
ls -la
cat new-file.txt
pwd
git hash-object ../new-file.txt
git hash-object ../new-file.txt -w
clear
git cat-file -p <hash>
git cat-file -t <hash>
git cat-file -s <hash>
rm new-file.txt
ls -la
```