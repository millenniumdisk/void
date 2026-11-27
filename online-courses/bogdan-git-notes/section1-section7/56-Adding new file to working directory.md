We are located on branch master.
There is nothing to commit. Yellow cross sign has disappeared after committing changes. If there is nothing to commit, you will see nothing in the command prompt. As soon as you make any changes and until you commit them, you will see a yellow cross sign. In some cases in some command prompts, you may see green check sign if there is nothing to commit.
With git log command, we will see the history of changes. We only see a single commit at the moment. We see its hash, author or username, user email, date of commit, time zone and description of commit. You will see HEAD and arrow and master. Ctrl + z to exit. Create a new file and write some contents in it. "This is third file in our Git repository". Ctrl + x to exit. Press y to save modified buffer. We will see yellow cross sign. There are now three files in working directory and two files in staging area and two in git repository.
We are still in master branch but there are untracked file and we will see its filename.
You will see that there is nothing added to commit but untracked files are present. A tip use git add command to start tracking files is also written.
The file3.txt is untracked but we can change its status to tracked by entering git add command.

In Git there are four different tracking statuses of each file and every file may change its status multiple times while we are working with your project.

Every file in Git may have one of four tracking statuses:
- Untracked
- Modified
- Staged
- Unmodified

```bash
clear
git status
git log
ls
clear
nano file3.txt
ls -l
git ls-files -s
git status
```