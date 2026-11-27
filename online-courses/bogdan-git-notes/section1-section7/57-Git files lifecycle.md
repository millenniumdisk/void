When you add any new files into working directory, those files will become automatically untracked and you will decide whether you want to track them or not.

Git files lifecycle

Every file in Git may change its status multiple times. By default, when you create a new file, its status will be untracked. There is no status code for `tracked`, but there are statuses called modified, staged and unmodififed. We can say that a file is tracked when it is either modified, staged or unmodified.

We'll now discuss different commands and actions that allow you to transition a file from one state to another.

Untracked to staged state - use git add command (with this command, you actually start tracking the new file). This file is copied from working directory into staging area. This is relevant only to new files that are untracked.

When file is staged, it is considered as tracked. We can commit this file - use git commit command. Of course, you usually commit multiple files and folders using a single git command because commit is just a wrapper around the tree. Tree may contain links to multiple subtrees or blobs. When you enter git commit command and when there are files or file in staged area, those files after committing will transition to unmodified state. The two previously files are unmodified because they are present in working directory, staging area and git repository. We won't see any information about those files when we enter git status command. It is because those two files are unmodified. They were not changed since the last commit. git commit command transitions the state of the file from staged to unmodififed. In most cases, most files will have unmodified state.

What happens if you change a specific file in working directory? A file that is unmodififed in working directory will change its state to modififed if any changes were done to the contents of the file. You will see those changes with git status command. We will see list of modififed files. When a file is modififed, you can again use git add command and move the file into staging area.

We can untrack files. If a specific file was already committed, you can untrack this file and move it from unmodififed state to untracked state. When do we need to untrack a specific file or files? It is when you have added a certain file or files to your repository by mistake and you have already committed those changes and you could remove those files from your repository and make them untracked again. You can even ignore specific files or even folders and if you ignore them, you will not even see them as untracked files here in the git status output.

Some of those operations when a file changes its state, have an opposite operation. For example, when file is modified and you have moved it to staged state with git add command, you can unstage this file and move it back to modififed state. And the same thing applies to untracked files. When specific file is staged and before it was untracked, you can unstage it and make it untracked again. These are not used so often.

`git add` - file transitions from untracked to staged state or modififed to staged state
`git commit` - file transitions from staged to unmodified


Editing a tracked file in working directory with unmodififed state will make its status change into modififed state.

```bash
git ls-files -s
git status
```