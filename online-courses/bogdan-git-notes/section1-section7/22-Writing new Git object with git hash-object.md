It is time to create our first object in git repository. We will create a blob. A blob represents a single file in git structure. To create blob, we will use one of low level commands, git hash-object. With the help of this command, you are able to create a new git object and write it into git repository. We will be able to read information about it using git cat-file command. We will use git mktree to create new tree object.

echo "Hello, Git" will display string to terminal.

We want the output of the previous command to be the input of another command.

echo "Hello, Git" | git hash-object --stdin - this command means git hash-object will take its input from standard input. Pipe means the result of the first command operation is input of the second command operation. We will see a string of numbers and letters which is a hash.

echo Hello, Git | git hash-object --stdin - double quotes can be removed.

echo 'Hello, Git' | git hash-object --stdin - single quotes can be used.

In the objects folder, no new file was created.

echo "Hello, Git" | git hash-object --stdin -w - creates an object file.

A new folder with first two characters will be created and file will contain the next characters as its filename from hash string. Git has added the object into its file structure. Folder name + File name = Hash.

Project folder is still empty, object is only added in hidden .git folder.

git hash-object
git cat-file
git mktree

```bash
ls -la
open .
echo "Hello, Git"
echo "Hello, Git" | git hash-object --stdin
echo Hello, Git | git hash-object --stdin
echo 'Hello, Git' | git hash-object --stdin
open .
echo "Hello, Git" | git hash-object --stdin -w
open .
ls -la
```