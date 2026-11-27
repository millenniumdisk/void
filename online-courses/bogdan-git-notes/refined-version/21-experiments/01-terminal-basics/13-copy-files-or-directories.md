# Copy A File

## Copy A File And Create Another File
1. Go to testing area.
2. Create `apple.txt`.
3. Copy `apple.txt` and create `orange.txt`.
4. Show contents of `orange.txt`.

```bash
cd C:/Users/millenniumdisk/Desktop/testing_area
echo "this is apple street" > apple.txt
cp apple.txt orange.txt
cat orange.txt
```

## Copy A File And Overwrite Another File
1. Go to testing area.
2. Create `august.txt`.
3. Create `notes.txt`.
4. Copy `august.txt` and overwrite `notes.txt`.
5. Show contents of `notes.txt`.

```bash
cd C:/Users/millenniumdisk/Desktop/testing_area
echo "mango festival" > august.txt
echo "make tomato sauce" > notes.txt
cp august.txt notes.txt
cat notes.txt
```