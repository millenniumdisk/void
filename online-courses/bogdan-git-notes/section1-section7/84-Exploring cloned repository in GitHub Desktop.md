Open GitHub Desktop. Click dropdown in current repository. Add existing repository. It will switch to new repo. Current branch is master.
You will see button `Fetch origin`. This button means that we are able to download all updates, latest changes from remote repository. Click this button now. You will see that changes were fetched just now.
You also see there are no local changes and we can open repo in external editor.
Click history.
You will see bunch of commits that were made in this repo. Each commit has a description like `Merge pull request #502 from <author_of_pull_request>/patch-1` You see hash of commit and you see the changes that were made. You will see the file was changed. You see the dot icon. Red lines were removed, green lines were added. In another commit, a new file was added in the commit because you will see a plus icon.
Let's explore branches. Click branches dropdown. There is only a single master branch. There are no other branches that exist in the remote repo at the moment. We can of course create easily local branches for this repository because now this repository is local on our computer. It is of course connected to remote repo, but we can make any local changes we want.

```bash
clear
cd ..
ls -l
cat README.md
nano README.md

```