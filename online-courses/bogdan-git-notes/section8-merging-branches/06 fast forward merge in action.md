go to first-project folder
checkout master or main branch

current main branch points to third commit while BR-1 points to a new commit and BR-1 is one commit ahead than main branch

BR-1 ponts to one commit and it is its first commit

we will merge BR-1 branch to main branch

fast forward merge is possible because there are no other commits made in main branch

```bash
ls -l
git branch
git checkout BR-1
ls -l
git log
```

we see all commits because head now points to the first commit in BR-1 branch

checkout out main branch means we will only see three commits because main doesn't see commits in other branches

we can see fast forward merge was applied
we created 1 file

list files in working directory with `ls -l`

main branch points to last commit in BR-1 branch
we see two hash
main branch points to first hash
after merging main branch points to second hash

we see all 4 commits

we see same hash of last commit when using cat command 

pointer is moved from first hash to second hash

main branch now points to same commit as BR-1 branch

delete BR-1 branch
you will see hash BR-1 is pointing to when BR-1 is deleted

main branch looks linear now

```bash
ls -l
git branch
git checkout BR-1
ls -l
git log
git checkout master
git log
git merge BR-1
ls -l
git log
cat .git/refs/heads/master
git branch -d BR-1
git branch
```