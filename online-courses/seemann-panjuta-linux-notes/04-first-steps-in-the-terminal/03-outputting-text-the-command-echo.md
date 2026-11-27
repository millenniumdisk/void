Date: August 29, 2026
Status: Completed

output text in terminal
```bash
echo 'Bash is amazing!'
```

by default echo will output a line break

use option `-n` to disable it

```bash
echo -n 'Bash is amazing!'
```

`-e` enables basckslash escapes

```bash
echo -e 'Line 1\nLine 2'
```

multiple options can be combined
```bash
echo -e -n 'Hello\nworld'
```

combine options and order of combined options doesn't matter
```bash
echo -en 'Hello\nworld'
```

`-ne` can also be used

some command doesn't support combining options