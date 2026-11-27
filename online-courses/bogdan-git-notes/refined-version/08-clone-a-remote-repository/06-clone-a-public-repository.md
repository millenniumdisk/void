# Clone A Public Repository

We can clone our own private remote repository or a public remote repository owned by others.
1. We want to clone a public repository so in GitHub's website go to Developers -> Explore -> Trending repos -> Collections -> Learn to Code -> `leachim6 / hello-world` to find a Git repository with different programming languages inside it.
2. Click the green `Code` button. Copy the URL (`Download Zip` won't include `.git` folder so we don't want it).
3. The URL can be: `https://github.com/leachim6/hello-world.git`
4. Go to `Desktop`.
5. Use `git clone <url>` (can be `git clone https://github.com/leachim6/hello-world.git`).

Clone a remote repository. A new folder will be created. Local repository will be connected to remote repository. One branch will be created and it is the default branch in remote repository.
```bash
git clone <url>
```