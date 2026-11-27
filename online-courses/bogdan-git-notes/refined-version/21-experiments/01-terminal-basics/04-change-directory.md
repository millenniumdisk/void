# Change Directory

## Go To Root Directory
1. Go to testing area.
2. Go to root directory.
3. Show current directory.

```bash
cd C:/Users/millenniumdisk/Desktop/testing_area
cd
pwd
```

## Go To A Directory
1. Go to testing area.
2. Create a folder.
3. Go to folder.

```bash
cd C:/Users/millenniumdisk/Desktop/testing_area
mkdir backups
cd backups
```

## Go Back One Level
1. Go to testing area.
2. Create a folder.
3. Go in `products` folder.
4. Go back one level.

```bash
cd C:/Users/millenniumdisk/Desktop/testing_area
mkdir products
cd products
cd ..
```

## Go Back One Level And Go To A Different Directory
1. Go to testing area.
2. Create `f1` and `f2` folders.
3. Go to `f1` folder.
4. Go back one level and go to `f2` folder.
5. Show current directory.

```bash
cd C:/Users/millenniumdisk/Desktop/testing_area
mkdir f1 f2
cd f1
cd ../f2
pwd
```

## Use An Absolute Address
1. Go to testing area.

```bash
cd C:/Users/millenniumdisk/Desktop/testing_area
```

## Use A Relative Address
1. Go to testing area.
2. Create a folder.
3. Go to folder.

```bash
cd C:/Users/millenniumdisk/Desktop/testing_area
mkdir logos
cd logos
```

## Go To A Nested Folder
1. Go to testing area.
2. Create `pictures` folder
3. Go to `pictures` folder.
4. Create `nature` folder.
5. Go back one level.
6. Go to `nature` folder.

```bash
cd C:/Users/millenniumdisk/Desktop/testing_area
mkdir pictures
cd pictures
mkdir nature
cd ..
cd pictures/nature
```