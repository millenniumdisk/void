# Move Or Rename Files And Folders

## Rename A File
1. Go to testing area.
2. Create a file.
3. Show contents of `quiz.txt`.
4. Rename `quiz.txt` to `exam.txt`.
5. Show all hidden files and folders.
6. Show contents of `exam.txt`.

```bash
cd C:/Users/millenniumdisk/Desktop/testing_area
echo "What is 46 * 98?" > quiz.txt
cat quiz.txt
mv quiz.txt exam.txt
ls -la
cat exam.txt
```

## Rename A Directory
1. Go to testing area.
2. Create `videos` folder.
3. Rename `videos` folder to `movies` folder if `movies` folder doesn't exist.
4. Show all hidden files and folders.

```bash
cd C:/Users/millenniumdisk/Desktop/testing_area
mkdir videos
mv videos movies
ls -la
```

## Move A File
1. Go to testing area.
2. Create a file.
3. Create a folder.
4. Move file to folder.
5. Go to folder.
6. Show all hidden files and folders.

```bash
cd C:/Users/millenniumdisk/Desktop/testing_area
touch grocery.txt
mkdir docs
mv grocery.txt docs
cd docs
ls -la
```

## Move A Directory
`f2` folder should exist for a successful moving of `f1`.
1. Go to testing area.
2. Create `f1` and `f2` folders.
3. Move `f1` folder into `f2` folder (`f1` won't be moved inside `f2` if another non-empty folder named `f1` is inside `f2`).
4. Go to `f2` folder.
5. Show all hidden files and folders.

```bash
cd C:/Users/millenniumdisk/Desktop/testing_area
mkdir f1 f2
mv f1 f2
cd f2
ls -la
```

## Move Multiple Files
1. Go to testing area.
2. Create multiple files.
3. Create a folder.
4. Move multiples files to folder.
5. Go to folder.
6. Show all hidden files and folders.

```bash
cd C:/Users/millenniumdisk/Desktop/testing_area
touch tuna.txt sardines.txt
mkdir box
mv tuna.txt sardines.txt box
cd box
ls -la
```

## Move Multiple Files With Wildcard

1. Go to testing area.
2. Create multiple files.
3. Create folder.
4. Move all files with `.txt` file extention to folder.
5. Go to folder.
6. Show all hidden files and folders.

```bash
cd C:/Users/millenniumdisk/Desktop/testing_area
touch text1.txt text2.txt program1.py
mkdir shelf
mv *.txt shelf
cd shelf
ls -la
```

## Move And Rename File

1. Go to testing area.
2. Create `cookie.txt`.
3. Create a folder.
4. Move file to folder and change its name to `chocolate.txt`.

Move and then rename file after moving.
```bash
cd C:/Users/millenniumdisk/Desktop/testing_area
touch cookie.txt
mkdir container
mv cookie.txt container/chocolate.txt
```