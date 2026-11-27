# Show Remote Server

By default, when cloning, Git automatically creates a binding between remote repository and local repository. Git will create default remote repository for your local repository.

Default name of remote repository is `origin`.

You can connect your local repository to multiple remote repositories (every remote repositories will have different name).

When pushing, pulling or fetching, you will choose which remote repository you want to interact with.

If `git pull` is used as is, you will pull from `origin` which is the default remote repository.

List all remote servers for your local Git repositories.
```bash
git remote
```

We can see `origin` in the list.

If `git remote` returns nothing, it means there are no remote servers in the local Git repository.

We can use `-v` option to see what URL will be used for fetch and push commands.
```bash
git remote -v
```

We can see the name of remote repository which can be `origin` then URL and then the label of fetch or push.