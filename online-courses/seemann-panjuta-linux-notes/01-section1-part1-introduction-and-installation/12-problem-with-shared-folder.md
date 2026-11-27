Date: August 28, 2026
Status: Completed

Hint: Problem with shared Folder
If the shared Folder is not directly showing up inside the FileExplorer, you can try to check the location it is mounted at. For that, click into the topbar, type /media and hit Enter:


In case that your shared Folder is not showing up here, try restarting the Virtual Machine and add the Folder again.

Folder shows up, but you can't see your Files? 
you need to add your User to the VirtualBox group, so that it gets the correct Permission to access the Folder. You can do that by opening the Terminal and executing the following command:

sudo adduser $USER vboxsf

After executing the command, you might need to log out and back in or restart the Virtual Machine.


We are taking a closer look at User Permissions and Groups later in this course! 