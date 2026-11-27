There is author name and email to know who made changes in the commit.

`git config` - with this command, we can set name and email that will be attached to every git commit. You can set username and user email either globally or per project. Usually it is set globally.

You change the settings of your local git setup only on your local computer.
You can set any name and email you want, git don't care. If you have an account at GitHub, it is a good practice to set name and email that will match name and email in your GitHub account settings. Use --global to set username and email globally.

If you are using GitHub to host your repositories, it is recommended (but not required) to set in your local Git config name and email the same as with GitHub account. The information about the author of commits will be consistent even if you will commit changes directly at GitHub.
Let's verify if those changes were applied. You will find username and user email changed.

`git config --global user.name <name>` - set username. Double quotes are required if there is a space in your username.
`git config --global user.email <email>` - set email
`git config --list` - read the configuration of git

```bash
clear
git config --global user.name "Bogdan Stashchuk"
git config --global user.email bstashchuk@gmail.com
git config --list
```