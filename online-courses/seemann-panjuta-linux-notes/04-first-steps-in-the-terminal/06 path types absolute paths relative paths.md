Date: August 29, 2026
Status: Completed

absolute paths complete paths that works regardless of working directory

`cd /home/millenniumdisk/Desktop` and `cd ~/Desktop` are both absolute paths

bash converts ~ under the hood to a complete path

relative paths are being resolved according to our current working directory

relative paths start with the current directory

`./Desktop` (. is current directory) is the same relative path as `Desktop`

`../Desktop` is go up one level then go to Desktop but it is a relative path

when in Desktop, we can go to Documents folder
`cd ../Documents`