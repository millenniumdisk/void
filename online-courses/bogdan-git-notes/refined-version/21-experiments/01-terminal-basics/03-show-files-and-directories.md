## Show Files And Directories

Use `ls` command a lot.

Try `ls` command.
1. Go to testing area.
2. Create a file.
3. Show all files and directories.
4. Show all files and directories in table format.
5. Show all hidden files and directories.
6. Show all hidden files and directories in table format.
7. Show all hidden files and directories in table format.

```bash
cd C:/Users/millenniumdisk/Desktop/testing_area
touch style.css
ls
ls -l
ls -a
ls -l -a
ls -la
```

Try `ls` on a file inside a folder.
1. Go to testing area.
2. Create a `hospital` folder.
3. Go in `hospital` folder.
4. Create a text file.
5. Go back one level.
6. Show all hidden files and directories in `hospital` folder.

```bash
cd C:/Users/millenniumdisk/Desktop/testing_area
mkdir hospital
cd hospital
touch patient.txt
cd ..
ls -la hospital
```

Try `ls` on a folder nested inside another folder.
1. Go to testing area.
2. Create `house` folder.
3. Go to `house` folder.
4. Create `kitchen` folder.
5. Go to `kitchen` folder.
6. Create `oven` file.
7. Go back two levels.
8. Show all hidden files and folders inside `kitchen` folder.

```bash
cd C:/Users/millenniumdisk/Desktop/testing_area
mkdir house
cd house
mkdir kitchen
cd kitchen
touch oven.txt
cd ../..
ls -la house/kitchen
```