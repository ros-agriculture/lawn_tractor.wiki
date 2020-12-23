## Install Turtlebot for simulation

This is an optional step.  This gives you a chance to see how another robot moves in a simulated world.

    $ sudo apt-get install ros-kinetic-turtlebot*     

I had errors regarding realsense camera, but forging ahead.  See note below about if I did this again.

Based on the error above and searching for a solution I am installing the Intel RealSense software.  If I had to do it again I would do this first before trying to install Turtlebot: https://github.com/IntelRealSense/librealsense/blob/master/doc/distribution_linux.md


    $ sudo apt-key adv --keyserver keys.gnupg.net --recv-key F6E65AC044F831AC80A06380C8B3A55A6F3EFCDE || sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-key F6E65AC044F831AC80A06380C8B3A55A6F3EFCDE

    $ sudo add-apt-repository "deb http://realsense-hw-public.s3.amazonaws.com/Debian/apt-repo xenial main" -u

    $ sudo apt update && sudo apt upgrade

    $ sudo apt-get install librealsense2-dkms

    $ sudo apt-get install librealsense2-utils

    $ sudo apt install ros-kinetic-joint-state-publisher-gui

    $ source ~/catkin_ws/devel/setup.bash
Set the turtlebot model.  Reference link

    $ export TURTLEBOT3_MODEL=burger

Launch the simulator:

    $ roslaunch turtlebot_stage turtlebot_in_stage.launch

I did receive the following warning, but RVIS and Stage loaded with the robot on the map.  Since I installed joint-state-publisher I am continuing.
[WARN] [1596986402.774101, 0.200000]: The 'use_gui' parameter was specified, which is deprecated.  We'll attempt to find and run the GUI, but if this fails you should install the 'joint_state_publisher_gui' package instead and run that.  This backwards compatibility option will be removed in Noetic.





At this point Turtlebot is loaded and ready for testing.  An easy way to steer it is to use the teleop command:

    $ roslaunch turtlebot_teleop keyboard_teleop.launch

Drive the robot; Use

    $ rostopic echo command to see topics and how they change.

Notes:
The launch file contains the command:  <remap from="turtlebot_teleop_keyboard/cmd_vel" to="cmd_vel_mux/input/teleop"/> Therefore the turtlebot is listening on: cmd_vel_mux/input/teleop Which means any special teleop function has to output on: cmd_vel_mux/input/teleop
Optional - If you have previously modified the ROS_MASTER_URI in your /home/{user}/.bashrc file to have a separate controller tractor you will need to update .bashrc so the ROS_MASTER_URI is set to your laptop performing the simulation.  ( Use $ nano ~/.bashrc) or find .bashrc in /home/{user} directory and open with Sublime or another editor.


Comment out tractor_aj
Add ROSMASTER for local
Save and $ source ~/.bashrc


If you launch and the MASTER appears as the tractor, that is a problem





Reference:
The guys who built it: http://en.robotis.com/model/page.php?co_id=prd_turtlebot3
There is a history on getting Turtlebot to work with Kinectic.  See: https://answers.ros.org/question/246015/installing-turtlebot-on-ros-kinetic/
The Construct Video link Have a Turtlebot 3 simulation running in 5 minutes with RDS v2.0
