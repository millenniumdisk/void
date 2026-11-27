# Create A Remote Repository

We are using GitHub.

Public repository is where anyone can clone or download the remote repository (by default only you can contribute or commit and add branches, etc. to the project but you can choose people who will have write access and make changes).

Private repository is hidden from public but you can choose people who will be able to see the remote repository, clone it and commit to it.

Don't put a README.md file if you are going to import an already existing Git repository.

We will put a README.md file right away since we will not import an already existing Git repository.

Create remote repository:
1. Put a repository name (uppercase letters, lowercase letters and `-` are allowed but not space characters).
2. Add repository description.
3. Choose repository type (choose public for now).
4. Put a check to the checkbox in `Initialize this repository with a README`.
5. Set `Add .gitignore` to `None` for now.
6. Set `Add a license` to `None` for now.
7. Click `Create repository` button.

GitHub will create repository and automatically add a commit for the README.md file.

The remote repository will have the permanent URL of `github.com/<username>/<repository>` where `username` will be the account name while the `repository` is the name of the new repository.

The remote repository will have one branch and have one contributor (you).

It is a convention or good practice to have a README.md file in the root folder of any repository (plus, we may not be able to create a new branch right away if we don't have at least one commit).

Explore remote repository:
1. Click `commit` to see commits.
2. Clicking on `<>`, you can go to an old project version using the commit. We will see `tree` and its hash.
3. Click `tree` (`tree` is not a tree Git object but is just a pointer to branch or commit) with a hash and then choose a branch which can be master or main branch to change current branch.
4. Click `branch` to see the list of branches in the remote repository.
5. Default branch is `master` with a tag of `Default`.
6. Click `Code` to view remote repository at its latest version.
7. The area with files is the working directory.
8. A file can be edited by clicking on the pen icon. After editing a file, we can use default description and we select `Commit directly to the master branch` and click `Commit changes` button.
9. We can go to `commits` and click the hash of a commit to see the details of the commit object then we can click `Split` to see old and new version of a file (`Unified` view will only show changes in one view).
10. We can click `<>` to see `source diff` and the document icon beside it to see `rich diff` to see the code or hide it in the file.
We can also add comments in the commit object.
