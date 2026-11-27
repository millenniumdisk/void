SHA1 hash creates 160 bits or 40 hexadecimal characters. In hexadecimal, there are 16 characters. 0 to 9 and A to F. In standard 10 format, there are only 10 characters 0 to 9. Ex. of base 10 numbers are 160 or 545. In base 16, we use 16 characters. In base 2 or Binary, 0 and 1 are used. Uppercase or lowercase can be used for base 16. Ex. C210FD2A1. Even a small change in input data will result to a different hash. Hash with line break are different to hash without line break.

Command + t - open new tab in terminal
shasum - we can generate hash from any text input or from any file
echo "Hello, Git" - there is a line break after displaying to terminal
echo -n "Hello, Git" - add -n to remove line break and show % sign instead to show that there's no line break
echo -n "Hello, Git!" | shasum - will not work so use single quotes

```
man shasum
clear
echo "Hello, Git"
echo -n "Hello, Git"
echo "Hello, Git" | shasum
echo -n "Hello, Git" | shasum
echo -n "Hello, Git!" | shasum
echo -n 'Hello, Git!' | shasum
```