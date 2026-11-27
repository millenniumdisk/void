# Two Remote Servers With Git

1. Create a public repository in Bitbucket.
   1. Create a public project (ex. `White Tail`).
   2. Create a public repository (ex. `notebook`).
   3. Private repository checkbox should be empty.
   4. Include a README (with a template).
   5. Set default branch name to main
   6. Include a `.gitignore` file.
   7. Click `Advanced settings` and add a description.
   8. Click `Create repository`.
2. Click `Clone` and copy the command with the repository URL.
3. Go to the folder where you want to create the local repository.
4. Clone the remote repository (ex. `git clone https://millenniumdisk-admin@bitbucket.org/millenniumdisk/notebook.git`).
5. Create a branch (ex. `br1`).
6. Checkout `br1` and set it as tracking branch with `git push -u origin br1`.
7. Checkout `main` branch.
8. Create a public repository in GitHub.
   1.  Add repository name (ex. `notebook`).
   2.  Add a description.
   3.  Set to `Public`.
   4.  Set to `No template`.
   5.  Don't add a README.
   6.  Don't add a `.gitignore` file.
   7.  Click `Create repository`
   8.  Copy the repository URL.
9.  Use `git remote`.
10. Use `git remote -v`
11. Use `git branch -vv`.
12. Use `git remote add github https://github.com/millenniumdisk/notebook.git`.
13. Use `git push github main`.
14. Go to `br1` branch.
15. Use `git push github br1`.
