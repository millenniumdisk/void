Project folder only contains git repository.
Open new tab in terminal then go back to previous tab to use new command then view again in new tab with ls.

We will put files from staging area into working directory:
`git checkout-index -a` - put files in index to working directory and by using -a, we will read all files located in staging area and put them into working directory.

Working directory now has two files.
We have completed entire process of retrieving files from git repository and putting them into working directory which was done manually. We have manually inserted files into git repository, then retrieved them and put into staging area. And then we have read files from staging area and put them into working directory.

```bash
cd Desktop/first-project
ls
git checkout-index -a
ls
ls -l
cat file1.txt
cat file2.txt
```