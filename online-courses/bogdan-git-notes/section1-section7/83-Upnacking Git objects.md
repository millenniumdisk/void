In the clone repo, Git stores all objects in the objects folder in a pack file. It is an archive that saves space. There is also an index file with extension .idx.

Let's try to unpack the pack file.

1. Move .pack file out of the pack folder
2. Use `git unpack-objects` command

Drag pack file to .git folder.
Git should unpack objects in pack file into the objects folder in the .git folder. 4000 files are unpacked. Let's look in the objects folder.
In order to keep .git folder clean, let's remove the pack file because we don't need it anymore.
File is still here. It is probably due to permissions.
```bash
cd .git
cat `name_of_pack_file_with_dot_pack_extension` | git unpack-objects
rm <name_of_pack_file_with_dot_pack_extension>
ls
rm -f <pack_file>
ls
```