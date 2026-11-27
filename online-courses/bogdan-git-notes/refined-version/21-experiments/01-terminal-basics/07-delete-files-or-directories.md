# Delete Files Or Directories

## Delete A File
1. Go to testing area.
2. Create a file.
3. Delete a file.

```bash
cd C:/Users/millenniumdisk/Desktop/testing_area
touch program1.py
rm program1.py
```

## Delete An Empty Directory
1. Go to testing area.
2. Create a folder.
3. Delete an empty folder.

```bash
cd C:/Users/millenniumdisk/Desktop/testing_area
mkdir images
rm images
```

## Delete Multiple Files
1. Go to testing area.
2. Create multiple files.
3. Delete multiple files.

```bash
cd C:/Users/millenniumdisk/Desktop/testing_area
touch apple.py orange.py
rm apple.py orange.py
```

## Delete Multiple Empty Directories
1. Go to testing area.
2. Create multiple folders.
3. Delete multiple empty folders.

```bash
cd C:/Users/millenniumdisk/Desktop/testing_area
mkdir chemistry biology
rm chemistry biology
```

## Delete A Non-empty Directory
1. Go to testing area.
2. Create a folder.
3. Go to folder.
4. Create a file.
5. Go back one level.
6. Delete a non-empty folder.


```bash
cd C:/Users/millenniumdisk/Desktop/testing_area
mkdir arduino
cd arduino
touch instructions.txt
cd ..
rm -rf arduino
```

## Delete Multiple Non-empty Directories
1. Go to testing area.
2. Create multiple folders.
3. Go to `math` folder.
4. Create a file.
5. Go back one level.
6. Go to `english` folder.
7. Create a file.
8. Go back one level.
9. Delete multiple non-empty folders.

```bash
cd C:/Users/millenniumdisk/Desktop/testing_area
mkdir math english
cd math
touch algebra.txt
cd ..
cd english
touch presentation.txt
cd ..
rm -rf math english
```