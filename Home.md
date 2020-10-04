Welcome to the Basics-of-Linux-for-ROS wiki!


**First Demo**
Bash Scripts : Used to make programs in Linux.
The bash script you are going to execute is expecting an argument. The script, then, will evaluate the argument received and do one thing or another.

**Second Chap**
``cd`` - for navigating
``pwd`` - current path
``ls`` - for seeing the contents of the current directory
``ls -la`` - hidden files (dot "." means that they are hidden which means that they are not visible through the regular ls command, or through a default GUI.
Note the /home/user/ part that appears at the beginning of the path. This is commonly known as the HOME folder of the user (in this case, the user user). The Home folder can be abbreviated using the character ~.
* A hidden folder or hidden file is a folder or file that filesystem utilities (like ls) do not display by default when showing a directory listing. They are commonly used for configuration purposes, and are frequently created automatically by other utilities (which means that they are not directly created by the user).
``ls --help``
``mkdir folder name``  - used to create new directory
``touch filename.extension - used to create a .extension file with name
``vi filename.extension`` - for opening the vi text editor
two modes - command mode(default) and insert mode
press I to go to insert mode and esc to go back to command mode.
In command mode ``:w`` will save the file and ``:q`` will quit and ``:wq`` will save and exit
``:q!`` - for exit without saving
``mv <file/folder we want to move> <destination>`` - used for moving the files
example : mv ~/catkin_ws/src/linux_course_files/my_scripts ~/catkin_ws/src/linux_course_files/move_bb8_pkg
``cp <file/folder we want to copy> <name of the new file/folder>`` used to copy file(cannot copy folder)
to copy folder use `` cp -r my_scripts/ my_scripts_copy/``
``rm <file to remove>`` used to remove file , to remove folder at -r tag like cp command , rm -r <file to remove>
** Unit 3**




