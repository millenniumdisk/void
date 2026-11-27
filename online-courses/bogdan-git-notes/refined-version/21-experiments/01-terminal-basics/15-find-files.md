# Find Files

## Find A File
Find a specific file with a filename.

1. Go to testing area.
2. Create folder.
3. Create multiple files.
4. Go back one level.
5. Find `lion.txt` inside `animals` folder.

```bash
cd C:/Users/millenniumdisk/Desktop/testing_area
mkdir animals
touch monkey.txt lion.txt tiger.txt
cd ..
find animals -name lion.txt
```

## Find All Files
1. Go to testing area.
2. Create folder.
3. Create multiple files.
4. Go back one level.
5. Find all files with the `.txt` file extension (`*` is a wildcard).

```bash
cd C:/Users/millenniumdisk/Desktop/testing_area
mkdir hiking
touch essentials.txt schedule.txt random_number_generator.py
cd ..
find hiking -name *.txt
```

## Find Regular Files

1. Go to testing area.
2. Create folder.
3. Create multiple files.
4. Go back one level.
5. Find regular files inside `codes` folder (`f` means files).

`f` in `find codes -type f` means file.
```bash
cd C:/Users/millenniumdisk/Desktop/testing_area
mkdir codes
touch index.html project.txt
cd ..
find codes -type f
```