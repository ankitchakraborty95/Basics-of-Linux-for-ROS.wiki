Welcome to the Basics-of-Linux-for-ROS wiki!


**First Demo**
Bash Scripts : Used to make programs in Linux.
The bash script you are going to execute is expecting an argument. The script, then, will evaluate the argument received and do one thing or another.

**Second Chap**
* `cd` - for navigating
* `pwd` - current path
* `ls` - for seeing the contents of the current directory
* `ls -la` - hidden files (dot "." means that they are hidden which means that they are not visible through the regular ls command, or through a default GUI.
Note the /home/user/ part that appears at the beginning of the path. This is commonly known as the HOME folder of the user (in this case, the user user). The Home folder can be abbreviated using the character ~.
A hidden folder or hidden file is a folder or file that filesystem utilities (like ls) do not display by default when showing a directory listing. They are commonly used for configuration purposes, and are frequently created automatically by other utilities (which means that they are not directly created by the user).
* `ls --help`
* `mkdir folder name`  - used to create new directory
* `touch filename.extension` - used to create a .extension file with name
* `vi filename.extension` - for opening the vi text editor
two modes - command mode(default) and insert mode
press I to go to insert mode and esc to go back to command mode.
In command mode `:w` will save the file and `:q` will quit and `:wq` will save and exit
* `:q!` - for exit without saving
* `mv <file/folder we want to move> <destination>` - used for moving the files
example : mv ~/catkin_ws/src/linux_course_files/my_scripts ~/catkin_ws/src/linux_course_files/move_bb8_pkg
* `cp <file/folder we want to copy> <name of the new file/folder>` used to copy file(cannot copy folder)
to copy folder use ` cp -r my_scripts/ my_scripts_copy/`
* `rm <file to remove>` used to remove file , to remove folder at -r tag like cp command , rm -r <file to remove>
** Unit 3**
*`chmod  <groups to assign the permissions><permissions to assign/remove> <file/folder names>` used for giving permissions , chmod +x python file name for execution permissions
*bash scripts - a bash script is a regular text file that contains a series of commands. These commands are a mixture of commands you would normally type yourself on the command line (such as the ones we have been reviewing, cd, ls, or cp) and also commands we could type on the command line, but generally wouldn't (you'll discover these over the next few pages). series of commands , cd/ls etc . Anything you can run normally on the command line can be put into a script and it will do exactly the same thing. Similarly, anything you can put into a script can also be run normally on the command line and it will do exactly the same thing.
*bash scripts have .sh extension and the script starts with the line `#!/bin/bash`.
*`echo <message>` is used to output anything.
Example : 
`
#!/bin/bash

ARG1=$1

if [ $ARG1 == 'circle' ]; then
    rosrun move_bb8_pkg move_bb8_circle.py

elif [ $ARG1 == 'forward_backward' ]; then
    rosrun move_bb8_pkg move_bb8_forward_backward.py

elif [ $ARG1 == 'square' ]; then
    rosrun move_bb8_pkg move_bb8_square.py
`
`#!/bin/bash

ARG1=$1

if [ $ARG1 == 'forward' ]; then
    rostopic pub /cmd_vel geometry_msgs/Twist "linear:
  x: -0.1
  y: 0.0
  z: 0.0
angular:
  x: 0.0
  y: 0.0
  z: 0.0"

elif [ $ARG1 == 'rotate' ]; then
    rostopic pub /cmd_vel geometry_msgs/Twist "linear:
  x: 0.0
  y: 0.0
  z: 0.0
angular:
  x: 0.0
  y: 0.0
  z: 0.2"

elif [ $ARG1 == 'stop' ]; then
    rostopic pub /cmd_vel geometry_msgs/Twist "linear:
  x: 0.0
  y: 0.0
  z: 0.0
angular:
  x: 0.0
  y: 0.0
  z: 0.0"
`
*bashrc - bash script is run when new shell is started.
`source .bashrc ` used to run the bashrc
`grep query` is used to search for query







