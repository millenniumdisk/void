Date: August 29, 2026
Status: Completed

list files and folders in the current directory
```bash
ls
```

we can add additional options. we can also put a specific path
```bash
ls [option...] [path]
```

options of ls

`-a`
list all entries including hidden files that starts with .

`-r`
reverse order while sorting (from descending to ascending alphabetically)

`-t`
sort by modification time, newest first (`ls -t`)

`ls -r -t`, `ls -r -t` or `ls -tr` output the same thing

`--color`
enables colorful output
enabled by default (in ubuntu, it is set to auto so ls figures out if it is called in terminal then it will enable color)

`color={always, never, auto}`

disable color
```bash
ls --color=never
```

sometimes options with `--` can be accessed with one letter

set color to default value
```bash
ls --color
```

we need a separate - if we want to use - and --
`ls -a --color=never`

we can provide a path
`ls -ta --color ~/Desktop`

list contents of root directory
`ls /`

if we don't provide a path, the current working directory will provide a path