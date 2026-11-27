# Create A Commit

There should be changes and those changes should be placed in the staging area then creating a commit is possible.

We can add description with `-m` option. We will see in what branch the commit is created. `root-commit` means it is the first commit and it doesn't have any parents. We will see its hash and description. Commit will have information about the author (who made changes), committer (who used commit command), time, time zone and description.

Create a commit in Git repository. Git will create objects if those objects are not yet in the `objects` folder.
```bash
git commit -m "<description>"
```