We will see .git folder in initialized project folder.
Command + shift + . - Mac combination in file and folder viewer to see hidden folder.
Never manually change files in .git folder. It can only be managed by Git.
config file is a configuration of your git repository and default settings.
Git has its own file system. In this file system, Git stores objects and all objects are stored in objects folder. There are no objects because we have just initialized our new repository. There are several types of objects Git can store.
```
ls -la
open .
cd .git
cat config
cat description
cat HEAD
```