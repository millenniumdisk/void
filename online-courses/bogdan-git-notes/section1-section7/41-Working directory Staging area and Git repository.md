There are three main areas where files and folders may live in git.

They are:

- Working directory
- Staging area (index) -  sits between workding directory and git repository. It is usually called index and it is actually responsible for preparing files to be inserted into the git repository and in the opposite way, it prepares file taken from git repository to be put into working directory.
- Git repository

Putting files into staging area or index is mandatory step in all operations either when you want to place files from working directory into git repository or when you want to read files from git repository and checkout them into your working directory. Staging area or index always sits in betwee working directory and git repository. Let's examing files in our project folder and their distribution among those three areas: working directory, staging area or index and git repository.