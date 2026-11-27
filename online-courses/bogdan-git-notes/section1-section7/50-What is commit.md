There are no commits in the project yet.

Commit has the same structure as blob entry.
Each git commit has the following info inside: author name and email, commit description and parent and pointer to specific tree object in git database. Parent is optional. Each commit has its own hash.
Commit is a regular git object and every git object must have hash.

Commit contains:
- author name and email
- commit description - always included in every commit
- parent - a pointer that points to parent commit
- pointer that points to specific tree object in git database

Commits allow us to store different versions or snapshots of our projects in git database. We can then move easily and quickly to any version of our project by checking out a specific commit.

We have three objects created in git repository. A commit is another object and it just points to the tree that contains the two objects. So it is like a wrapper for the tree object and contains pointer that points to a specific tree. You will see hash of the tree inside the commit. You may have multiple trees and multiple pointers and multiple commits to different trees in your git repository and you can easily change those commits and check out different versions your project.

Move to different commits - checking out other commits is the same as traveling to different versions of the project

Checkout - taking files from git repository and put them into working directory.

We have checked out files from git repository previously by using git retrieve and git checkout index and after that files appeared in project folder. With git commits and git checkout command, you can do that in one step. Hashes will be different because of different email and name in example and actual usage.

Set name and email in global configuration of git.