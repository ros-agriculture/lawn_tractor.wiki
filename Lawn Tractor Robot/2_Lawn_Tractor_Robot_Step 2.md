## Installation Guide - Step 2 - Install turtlesim and drive with gamepad (Optional)

### Step 1 
Confirm ROS version

        $ rosversion -d

Result should be “kinetic”

![image](http://i.imgur.com/aD061yS.png)

Launch terminator 

Window 1: Start ros using 

        $ roscore

Window 2: In another window run

        $ rosrun turtlesim turtlesim_node

You should get this screen:

![Image](http://i.imgur.com/G3Wg3uJ.png)

This is a simulator that gives you a visual of a robot (i.e. the turtle).  The simulator “listens” (i.e. waits for commands to be entered and then will move the turtle on the screen based on the commands it receives.  Now to get it to move we will enter (a.k.a. publish) a command velocity (i.e. cmd_vel) messages called twist commands from another terminal window.

Reference # 2 at: http://wiki.ros.org/rostopic#rostopic_pub


Window 3: To get the turtle to move, open another window and enter 

        $ rostopic pub -r 10 /turtle1/cmd_vel geometry_msgs/Twist  '{linear:  {x: 0.5, y: 0.0, z: 0.0}, angular: {x: 0.0,y: 0.0,z: 0.0}}'

The “0.5” is telling the turtle to move right.  It should stop when it gets to the right side of the screen.  Ctrl +c to stop the command.  Fyi, Window 2 may show an error about the turtle hitting the wall.

Now try 

        $ rostopic pub /turtle1/cmd_vel geometry_msgs/Twist -r 3 -- '[-0.5,0.0,0.0]' '[0.0, 0.0, 0.0]'

This should make it go in reverse.  Ctrl+c to stop the command.
Now instead of manually entering messages  
### Step 2

There is a package designed specifically for the turtlesim that uses the arrow keys on the keyboard to move the turtlesim.  In window 3 launch

        $ rosrun turtlesim turtle_teleop_key

The input keys are: Up (forward), Down(reverse), Left (rotate left) or Right (rotate right) cursor keys.  Test moving the turtlesim bot using the arrow keys.

### Step 3
Now we want to move to using a gamepad to control the turtlesim bot.
Installation Guide - Step 2 - Install turtlesim and drive with gamepad

#### Step 1: 
Confirm ROS version

        $ rosversion -d

Result should be “kinetic”


Window 1: Start ros using $ roscore
Window 2: In another window run $ rosrun turtlesim turtlesim_node

You should get this screen:


This is a simulator that gives you a visual of a robot (i.e. the turtle).  The simulator “listens” (i.e. waits for commands to be entered and then will move the turtle on the screen based on the commands it receives.  Now to get it to move we will enter (a.k.a. publish) a command velocity (i.e. cmd_vel) messages called twist commands from another terminal window.

Reference # 2 at: http://wiki.ros.org/rostopic#rostopic_pub

Window 3: To get the turtle to move, open another window and enter $ rostopic pub -r 10 /turtle1/cmd_vel geometry_msgs/Twist  '{linear:  {x: 0.5, y: 0.0, z: 0.0}, angular: {x: 0.0,y: 0.0,z: 0.0}}'

The “0.5” is telling the turtle to move right.  It should stop when it gets to the right side of the screen.  Ctrl +c to stop the command.  Fyi, Window 2 may show an error about the turtle hitting the wall.

Try $ rostopic pub /turtle1/cmd_vel geometry_msgs/Twist -r 3 -- '[-0.5,0.0,0.0]' '[0.0, 0.0, 0.0]'
This should make it go in reverse.  Ctrl+c to stop the command.
Now instead of manually entering messages using the command line we want to run a package that converts keyboard commands into command velocity messages.  

#### Step 2:
There is a package designed specifically for the turtlesim that uses the arrow keys on the keyboard to move the turtlesim.  In window 3 launch $ rosrun turtlesim turtle_teleop_key

The input keys are: Up (forward), Down(reverse), Left (rotate left) or Right (rotate right) cursor keys.  Test moving the turtlesim bot using the arrow keys.

Step 3:
Now we want to move to using a gamepad to control the turtlesim bot.

$ sudo apt-get install ros-kinetic-joy

Before connecting the gampad run $ ls /dev/input/
Now connect the gamepad and run the same command $ ls /dev/input/

For me the new device is “js1”

Try $ sudo jstest /dev/input/js1
You should get output similar to the following:


When you use the joystick buttons you should see the values change.


Now we have to get output from “js1” to ROS.
Run: $ rosparam set joy_node/dev "/dev/input/js1"
Run: $ rosrun joy joy_node
In another window run $ rostopic list

We can see /joy is available and if we echo the output we will see the gampad providing data.

The turtlesim bot is looking for a messages on /turtle1/cmd_vel

We can use the package Ubiquity Robotics joystick_input to subscribe to the /joy topic and output a twist message on /turtle1/cmd_vel  

To install the Ubiquity Robotics joystick_input.
$ roscd; $ cd ..; $ cd src
You want to be in the directory: ~/catkin_ws/src$ 
$ git clone httInstallation Guide - Step 2 - Install turtlesim and drive Installation Guide - Step 2 - Install turtlesim and drive with gamepad

Step 1: 
Confirm ROS version: $ rosversion -d

Result should be “kinetic”


Window 1: Start ros using $ roscore
Window 2: In another window run $ rosrun turtlesim turtlesim_node

You should get this screen:


This is a simulator that gives you a visual of a robot (i.e. the turtle).  The simulator “listens” (i.e. waits for commands to be entered and then will move the turtle on the screen based on the commands it receives.  Now to get it to move we will enter (a.k.a. publish) a command velocity (i.e. cmd_vel) messages called twist commands from another terminal window.

Reference # 2 at: http://wiki.ros.org/rostopic#rostopic_pub

Window 3: To get the turtle to move, open another window and enter $ rostopic pub -r 10 /turtle1/cmd_vel geometry_msgs/Twist  '{linear:  {x: 0.5, y: 0.0, z: 0.0}, angular: {x: 0.0,y: 0.0,z: 0.0}}'

The “0.5” is telling the turtle to move right.  It should stop when it gets to the right side of the screen.  Ctrl +c to stop the command.  Fyi, Window 2 may show an error about the turtle hitting the wall.

Try $ rostopic pub /turtle1/cmd_vel geometry_msgs/Twist -r 3 -- '[-0.5,0.0,0.0]' '[0.0, 0.0, 0.0]'
This should make it go in reverse.  Ctrl+c to stop the command.
Now instead of manually entering messages using the command line we want to run a package that converts keyboard commands into command velocity messages.  

Step 2:
There is a package designed specifically for the turtlesim that uses the arrow keys on the keyboard to move the turtlesim.  In window 3 launch $ rosrun turtlesim turtle_teleop_key

The input keys are: Up (forward), Down(reverse), Left (rotate left) or Right (rotate right) cursor keys.  Test moving the turtlesim bot using the arrow keys.

Step 3:
Now we want to move to using a gamepad to control the turtlesim bot.

$ sudo apt-get install ros-kinetic-joy

Before connecting the gampad run $ ls /dev/input/
Now connect the gamepad and run the same command $ ls /dev/input/

For me the new device is “js1”

Try $ sudo jstest /dev/input/js1
You should get output similar to the following:


When you use the joystick buttons you should see the values change.


Now we have to get output from “js1” to ROS.
Run: $ rosparam set joy_node/dev "/dev/input/js1"
Run: $ rosrun joy joy_node
In another window run $ rostopic list

We can see /joy is available and if we echo the output we will see the gampad providing data.

The turtlesim bot is looking for a messages on /turtle1/cmd_vel

We can use the package Ubiquity Robotics joystick_input to subscribe to the /joy topic and output a twist message on /turtle1/cmd_vel  

To install the Ubiquity Robotics joystick_input.
$ roscd; $ cd ..; $ cd src
You want to be in the directory: ~/catkin_ws/src$ 
$ git clone https://github.com/UbiquityRobotics/joystick_input.git
$ cd ..
$ catkin_make

I had a number of warnings and notes.  But I am going to forge ahead.


Because turtlesim is expecting input at turtle1/cmd_vel and the joystick package outputs on cmd_vel we have to re-route the messages.  To do that open joystick.launch in an editor.





On line 2, add 
<remap from="cmd_vel" to="turtle1/cmd_vel"/>


This will copy messages being sent to /cmd_vel and publish them on /turtle1/cmd_vel.  Save the updated file.

Now start $ roslaunch joy_input joystick.launch

The package is programmed with a deadman switch which is required to be pressed at the same time the left joystick is being moved.  Without using both simultaneously the messages will not be sent to the turtle.  This is a safety design when operating in the real world.

Now if you hold the deadman button and move the joystick there will be output on /turtle1/cmd_vel"/  and turtlesim should move.

Congratulations.  You have now used ROS and a joystick to drive a robot in a simulated environment.  The tutortials at http://wiki.ros.org/turtlesim/Tutorials would also be useful to review.  

Close all the terminal windows.












Result should be “kinetic”


Window 1: Start ros using $ roscore
Window 2: In another window run $ rosrun turtlesim turtlesim_node

You should get this screen:


This is a simulator that gives you a visual of a robot (i.e. the turtle).  The simulator “listens” (i.e. waits for commands to be entered and then will move the turtle on the screen based on the commands it receives.  Now to get it to move we will enter (a.k.a. publish) a command velocity (i.e. cmd_vel) messages called twist commands from another terminal window.

Reference # 2 at: http://wiki.ros.org/rostopic#rostopic_pub

Window 3: To get the turtle to move, open another window and enter $ rostopic pub -r 10 /turtle1/cmd_vel geometry_msgs/Twist  '{linear:  {x: 0.5, y: 0.0, z: 0.0}, angular: {x: 0.0,y: 0.0,z: 0.0}}'

The “0.5” is telling the turtle to move right.  It should stop when it gets to the right side of the screen.  Ctrl +c to stop the command.  Fyi, Window 2 may show an error about the turtle hitting the wall.

Try $ rostopic pub /turtle1/cmd_vel geometry_msgs/Twist -r 3 -- '[-0.5,0.0,0.0]' '[0.0, 0.0, 0.0]'
This should make it go in reverse.  Ctrl+c to stop the command.
Now instead of manually entering messages using the command line we want to run a package that converts keyboard commands into command velocity messages.  

Step 2:
There is a package designed specifically for the turtlesim that uses the arrow keys on the keyboard to move the turtlesim.  In window 3 launch $ rosrun turtlesim turtle_teleop_key

The input keys are: Up (forward), Down(reverse), Left (rotate left) or Right (rotate right) cursor keys.  Test moving the turtlesim bot using the arrow keys.

Step 3:
Now we want to move to using a gamepad to control the turtlesim bot.

$ sudo apt-get install ros-kinetic-joy

Before connecting the gampad run $ ls /dev/input/
Now connect the gamepad and run the same command $ ls /dev/input/

For me the new device is “js1”

Try $ sudo jstest /dev/input/js1
You should get output similar to the following:


When you use the joystick buttons you should see the values change.


Now we have to get output from “js1” to ROS.
Run: $ rosparam set joy_node/dev "/dev/input/js1"
Run: $ rosrun joy joy_node
In another window run $ rostopic list

We can see /joy is available and if we echo the output we will see the gampad providing data.

The turtlesim bot is looking for a messages on /turtle1/cmd_vel

We can use the package Ubiquity Robotics joystick_input to subscribe to the /joy topic and output a twist message on /turtle1/cmd_vel  

To install the Ubiquity Robotics joystick_input.
$ roscd; $ cd ..; $ cd src
You want to be in the directory: ~/catkin_ws/src$ 
$ git clone https://github.com/UbiquityRobotics/joystick_input.git
$ cd ..
$ catkin_make

I had a number of warnings and notes.  But I am going to forge ahead.


Because turtlesim is expecting input at turtle1/cmd_vel and the joystick package outputs on cmd_vel we have to re-route the messages.  To do that open joystick.launch in an editor.





On line 2, add 
<remap from="cmd_vel" to="turtle1/cmd_vel"/>


This will copy messages being sent to /cmd_vel and publish them on /turtle1/cmd_vel.  Save the updated file.

Now start $ roslaunch joy_input joystick.launch

The package is programmed with a deadman switch which is required to be pressed at the same time the left joystick is being moved.  Without using both simultaneously the messages will not be sent to the turtle.  This is a safety design when operating in the real world.

Now if you hold the deadman button and move the joystick there will be output on /turtle1/cmd_vel"/  and turtlesim should move.

Congratulations.  You have now used ROS and a joystick to drive a robot in a simulated environment.  The tutortials at http://wiki.ros.org/turtlesim/Tutorials would also be useful to review.  

Close all the terminal windows.












I had a number of warnings and notes.  But I am going to forge ahead.

Installation Guide - Step 2 - Install turtlesim and drive with gamepad

Step 1: 
Confirm ROS version: $ rosversion -d

Result should be “kinetic”


Window 1: Start ros using $ roscore
Window 2: In another window run $ rosrun turtlesim turtlesim_node

You should get this screen:


This is a simulator that gives you a visual of a robot (i.e. the turtle).  The simulator “listens” (i.e. waits for commands to be entered and then will move the turtle on the screen based on the commands it receives.  Now to get it to move we will enter (a.k.a. publish) a command velocity (i.e. cmd_vel) messages called twist commands from another terminal window.

Reference # 2 at: http://wiki.ros.org/rostopic#rostopic_pub

Window 3: To get the turtle to move, open another window and enter $ rostopic pub -r 10 /turtle1/cmd_vel geometry_msgs/Twist  '{linear:  {x: 0.5, y: 0.0, z: 0.0}, angular: {x: 0.0,y: 0.0,z: 0.0}}'

The “0.5” is telling the turtle to move right.  It should stop when it gets to the right side of the screen.  Ctrl +c to stop the command.  Fyi, Window 2 may show an error about the turtle hitting the wall.

Try $ rostopic pub /turtle1/cmd_vel geometry_msgs/Twist -r 3 -- '[-0.5,0.0,0.0]' '[0.0, 0.0, 0.0]'
This should make it go in reverse.  Ctrl+c to stop the command.
Now instead of manually entering messages using the command line we want to run a package that converts keyboard commands into command velocity messages.  

Step 2:
There is a package designed specifically for the turtlesim that uses the arrow keys on the keyboard to move the turtlesim.  In window 3 launch $ rosrun turtlesim turtle_teleop_key

The input keys are: Up (forward), Down(reverse), Left (rotate left) or Right (rotate right) cursor keys.  Test moving the turtlesim bot using the arrow keys.

Step 3:
Now we want to move to using a gamepad to control the turtlesim bot.

$ sudo apt-get install ros-kinetic-joy

Before connecting the gampad run $ ls /dev/input/
Now connect the gamepad and run the same command $ ls /dev/input/

For me the new device is “js1”

Try $ sudo jstest /dev/input/js1
You should get output similar to the following:


When you use the joystick buttons you should see the values change.


Now we have to get output from “js1” to ROS.
Run: $ rosparam set joy_node/dev "/dev/input/js1"
Run: $ rosrun joy joy_node
In another window run $ rostopic list

We can see /joy is available and if we echo the output we will see the gampad providing data.

The turtlesim bot is looking for a messages on /turtle1/cmd_vel

We can use the package Ubiquity Robotics joystick_input to subscribe to the /joy topic and output a twist message on /turtle1/cmd_vel  

To install the Ubiquity Robotics joystick_input.
$ roscd; $ cd ..; $ cd src
You want to be in the directory: ~/catkin_ws/src$ 
$ git clone https://github.com/UbiquityRobotics/joystick_input.git
$ cd ..
$ catkin_make

I had a number of warnings and notes.  But I am going to forge ahead.


Because turtlesim is expecting input at turtle1/cmd_vel and the joystick package outputs on cmd_vel we have to re-route the messages.  To do that open joystick.launch in an editor.Installation Guide - Step 2 - Install turtlesim and drive with gamepad

Step 1: 
Confirm ROS version: $ rosversion -d

Result should be “kinetic”


Window 1: Start ros using $ roscore
Window 2: In another window run $ rosrun turtlesim turtlesim_node

You should get this screen:


This is a simulator that gives you a visual of a robot (i.e. the turtle).  The simulator “listens” (i.e. waits for commands to be entered and then will move the turtle on the screen based on the commands it receives.  Now to get it to move we will enter (a.k.a. publish) a command velocity (i.e. cmd_vel) messages called twist commands from another terminal window.

Reference # 2 at: http://wiki.ros.org/rostopic#rostopic_pub

Window 3: To get the turtle to move, open another window and enter $ rostopic pub -r 10 /turtle1/cmd_vel geometry_msgs/Twist  '{linear:  {x: 0.5, y: 0.0, z: 0.0}, angular: {x: 0.0,y: 0.0,z: 0.0}}'

The “0.5” is telling the turtle to move right.  It should stop when it gets to the right side of the screen.  Ctrl +c to stop the command.  Fyi, Window 2 may show an error about the turtle hitting the wall.

Try $ rostopic pub /turtle1/cmd_vel geometry_msgs/Twist -r 3 -- '[-0.5,0.0,0.0]' '[0.0, 0.0, 0.0]'
This should make it go in reverse.  Ctrl+c to stop the command.
Now instead of manually entering messages using the command line we want to run a package that converts keyboard commands into command velocity messages.  

Step 2:
There is a package designed specifically for the turtlesim that uses the arrow keys on the keyboard to move the turtlesim.  In window 3 launch $ rosrun turtlesim turtle_teleop_key

The input keys are: Up (forward), Down(reverse), Left (rotate left) or Right (rotate right) cursor keys.  Test moving the turtlesim bot using the arrow keys.

Step 3:
Now we want to move to using a gamepad to control the turtlesim bot.

$ sudo apt-get install ros-kinetic-joy

Before connecting the gampad run $ ls /dev/input/
Now connect the gamepad and run the same command $ ls /dev/input/

For me the new device is “js1”

Try $ sudo jstest /dev/input/js1
You should get output similar to the following:


When you use the joystick buttons you should see the values change.


Now we have to get output from “js1” to ROS.
Run: $ rosparam set joy_node/dev "/dev/input/js1"
Run: $ rosrun joy joy_node
In another window run $ rostopic list

We can see /joy is available and if we echo the output we will see the gampad providing data.

The turtlesim bot is looking for a messages on /turtle1/cmd_vel

We can use the package Ubiquity Robotics joystick_input to subscribe to the /joy topic and output a twist message on /turtle1/cmd_vel  

To install the Ubiquity Robotics joystick_input.
$ roscd; $ cd ..; $ cd src
You want to be in the directory: ~/catkin_ws/src$ 
$ git clone https://github.com/UbiquityRobotics/joystick_input.git
$ cd ..
$ catkin_make

I had a number of warnings and notes.  But I am going to forge ahead.


Because turtlesim is expecting input at turtle1/cmd_vel and the joystick package outputs on cmd_vel we have to re-route the messages.  To do that open joystick.launch in an editor.





On line 2, add 
<remap from="cmd_vel" to="turtle1/cmd_vel"/>


This will copy messages being sent to /cmd_vel and publish them on /turtle1/cmd_vel.  Save the updated file.

Now start $ roslaunch joy_input joystick.launch

The package is programmed with a deadman switch which is required to be pressed at the same time the left joystick is being moved.  Without using both simultaneously the messages will not be sent to the turtle.  This is a safety design when operating in the real world.

Now if you hold the deadman button and move the joystick there will be output on /turtle1/cmd_vel"/  and turtlesim should move.

Congratulations.  You have now used ROS and a joystick to drive a robot in a simulated environment.  The tutortials at http://wiki.ros.org/turtlesim/Tutorials would also be useful to review.  

Close all the terminal windows.













On line 2, add 
<remap from="cmd_vel" to="turtle1/cmd_vel"/>


This will copy messages being sent to /cmd_vel and publish them on /turtle1/cmd_vel.  Save the updated file.

Now start $ roslaunch joy_input joystick.launch

The package is programmed with a deadman switch which is required to be pressed at the same time the left joystick is being moved.  Without using both simultaneously the messages will not be sent to the turtle.  This is a safety design when operating in the real world.

Now if you hold the deadman button and move the joystick there will be output on /turtle1/cmd_vel"/  and turtlesim should move.

Congratulations.  You have now used ROS and a joystick to drive a robot in a simulated environment.  The tutortials at http://wiki.ros.org/turtlesim/Tutorials would also be useful to review.  

Close all the terminal windows.












Because turtlesim is expecting input at turtle1/cmd_vel and the joystick package outputs on cmd_vel we have to re-route the messages.  To do that open joystick.launch in an editor.





On line 2, add 
<remap from="cmd_vel" to="turtle1/cmd_vel"/>


This will copy messages being sent to /cmd_vel and publish them on /turtle1/cmd_vel.  Save the updated file.

Now start $ roslaunch joy_input joystick.launch

The package is programmed with a deadman switch which is required to be pressed at the same time the left joystick is being moved.  Without using both simultaneously the messages will not be sent to the turtle.  This is a safety design when operating in the real world.

Now if you hold the deadman button and move the joystick there will be output on /turtle1/cmd_vel"/  and turtlesim should move.

Congratulations.  You have now used ROS and a joystick to drive a robot in a simulated environment.  The tutortials at http://wiki.ros.org/turtlesim/Tutorials would also be useful to review.  

Close all the terminal windows.












$ sudo apt-get install ros-kinetic-joy

Before connecting the gampad run $ ls /dev/input/
Now connect the gamepad and run the same command $ ls /dev/input/

For me the new device is “js1”

Try $ sudo jstest /dev/input/js1
You should get output similar to the following:


When you use the joystick buttons you should see the values change.


Now we have to get output from “js1” to ROS.
Run: $ rosparam set joy_node/dev "/dev/input/js1"
Run: $ rosrun joy joy_node
In another window run $ rostopic list

We can see /joy is available and if we echo the output we will see the gampad providing data.

The turtlesim bot is looking for a messages on /turtle1/cmd_vel

We can use the package Ubiquity Robotics joystick_input to subscribe to the /joy topic and output a twist message on /turtle1/cmd_vel  

To install the Ubiquity Robotics joystick_input.
$ roscd; $ cd ..; $ cd src
You want to be in the directory: ~/catkin_ws/src$ 
$ git clone https://github.com/UbiquityRobotics/joystick_input.git
$ cd ..
$ catkin_make

I had a number of warnings and notes.  But I am going to forge ahead.


Because turtlesim is expecting input at turtle1/cmd_vel and the joystick package outputs on cmd_vel we have to re-route the messages.  To do that open joystick.launch in an editor.





On line 2, add 
<remap from="cmd_vel" to="turtle1/cmd_vel"/>


This will copy messages being sent to /cmd_vel and publish them on /turtle1/cmd_vel.  Save the updated file.

Now start $ roslaunch joy_input joystick.launch

The package is programmed with a deadman switch which is required to be pressed at the same time the left joystick is being moved.  Without using both simultaneously the messages will not be sent to the turtle.  This is a safety design when operating in the real world.

Now if you hold the deadman button and move the joystick there will be output on /turtle1/cmd_vel"/  and turtlesim should move.

Congratulations.  You have now used ROS and a joystick to drive a robot in a simulated environment.  The tutortials at http://wiki.ros.org/turtlesim/Tutorials would also be useful to review.  

Close all the terminal windows.











