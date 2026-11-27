Let's have a look at real world projects and let's explore real git repos. We will examine commits, commits history, blobs, trees and so on. GitHub is a hosting service for git repositories and many people host their open source projects that are available for use. We will find one of the popular git repos. We will clone it to our computer and explore contents of this git repo.
Go to github.com, click explore, click collections. Click learn to code collection. You will see popular repos. We will see amount of stars, more popular repos = more stars. You will see how many people forked the repo and you will see tags (JavaScript, HTML, Ruby and so on). Every repo is created under specific account (ex. account name is 30-seconds and repo name is 30-seconds-of-code or railsbridge account name and docs repo name).
Find leachim6 account name and repo name hello-world. Click it. You will see many commits. There is one branch. There are 300 contributors. You also see license. MIT license is one of the open source license. You see contents of repo and we can clone or download repo. Current branch is master and there is a single branch in this repo. Click clone or download. You will see clone with https, open in desktop or download zip. Try download zip.
There is no git repository in the downloaded file.
Use terminal and write cd and then drag folder to terminal to paste path address of folder.
No .git folder.
If you choose download zip repo, you will download only contents of the working directory.
Git repository (hidden .git folder) will not be downloaded in such case.
You will not be able to check out different branches and different commits.That's why we should use clone option instead of download zip.
Copy url to clone.
Use git clone command and paste copied url. Url points to github.com with username and name of git repo. We can see amount of objects were received. New folder is created on desktop.
The new folder is under git control and we are located in master branch.
We see .git hidden folder.


```bash
cd <path>
ls -la
cd
cd Desktop
clear
git clone <url>
ls
cd hello-world
ls -la

```