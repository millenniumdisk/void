# Show Old And New Version Of A File

Use `git diff`. If there are no output, it means there are no changes.

If there are changes and changes are not yet staged and not yet committed, the command will show old and modified versions of every file that was changed.

Show sections of file `a` (old version) and file `b` (modified version).
```bash
git diff
```
The command will show `@@ -<n1>, <n2> +<n3>, <n4> @@` where `-` means old file and `+` means new file (ex. `@@ -3,6 +3,8 @@`).

Old File:
`n1` - Line number start.
`n2` - Total number of lines.
New File:
`n3` - Line number start.
`n4` - Total number of lines.

Comparison can be done with Visual Studio Code since using this command can be inconvenient.