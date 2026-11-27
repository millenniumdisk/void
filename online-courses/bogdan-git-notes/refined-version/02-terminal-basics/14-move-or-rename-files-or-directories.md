# Move Or Rename Files Or Directories

Move file or directory. Source and destination can be a filename, directory or path of where the file or directory is.

Rename a file (`mv quiz.txt exam.txt`).
```bash
mv <old_name> <new_name>
```

Rename a directory (ex. `mv videos movies`).
```bash
mv <old_name> <new_name>
```

Move a file (ex. `mv grocery.txt docs`).
```bash
mv <source> <destination>
```

Move a directory. Move `dir1` directory to `dir2` directory (ex. `mv f1 f2`).
```bash
mv <dir1> <dir2>
```

Move multiple files (`mv tuna.txt sardines.txt box`).
```bash
mv <file1> <file2> <directory>
```

Move multiple files with wildcard.
```bash
mv *.<file_extension> <destination>
```

Move and then rename file (ex. `mv cookie.txt container/chocolate.txt`).
```bash
mv <source> <destination>
```