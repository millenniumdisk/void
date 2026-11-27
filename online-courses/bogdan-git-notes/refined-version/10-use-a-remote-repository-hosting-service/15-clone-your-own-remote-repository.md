# Clone Your Own Remote Repository

After cloning our remote repository to our local computer, we can make changes to the local Git repository locally and then we can update the remote repository by pushing changes.

Go to Desktop so that new folder will be created there.

1. Click `Clone or download` -> Clone with HTTPS -> Copy the URL.
2. Use `git clone <URL>`.

Git will automatically create folder with the same name as remote repository.

Our local Git repository will be connected to remote repository and we can interact with it.

Remote repository also got a working directory, staging area and Git repository.

When we make changes in local Git repository, remote repository won't update automatically. We need to manually `push changes from local Git repository to remote repository` to update the remote repository.

When remote repository is updated, local Git repository won't update automatically. We need to download updates manually from remote repository.

Using Git GUI applications may `fetch updates from the remote repository` in the background but we need to `pull` them manually. We may see which changes were made in remote repository and we can decide to download or not.

We need to grant write access to our remote repository so other collaborators can push changes to remote repository.

When remote repository is public, anyone can read or clone the remote repository. If remote repository is private, only people you select can clone the remote repository.

## Why We Need Remote Repositories
We need remote repositories because we can have a centralized point. When someone make changes in their local Git repository they can `push their changes to the remote repository`. The remote repository can get new files or changes after push. If we don't have a remote repository and there are many collaborators, it will be hard to share files when there a local Git repository is updated. Other collaborators can `pull` the remote repository to update their local Git repositories. A new file or changes will happen to the local Git repository after pull.