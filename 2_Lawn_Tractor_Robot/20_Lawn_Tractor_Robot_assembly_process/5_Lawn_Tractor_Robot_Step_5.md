Step 5 - RPi load the Ubiquity robot image and ROS

Download Ubiquity Robot image and flash it on to an SD card

https://downloads.ubiquityrobotics.com/



Assuming you will use a Windows 10 machine for flashing the SD:
While the download is going on get your micro SD card and reader ready.
Download etcher at: https://www.balena.io/etcher/
I have had two approaches work.  One using a USB SD card reader and one where the laptop already had a SD card reader installed.  Using a machine with an SD Card reader installed was easier.  
With SD Card reader installed:
Put the blank SD card in the laptop
Run  ectcher and flash the downloaded image to the micro SD card
If you SD card reader does not work you may have to:
Choose start menu and type "disk management." Open the disk management program and find your SD card in the list.
Choose the control panel option given



Right-click and delete all the partitions on your SD card. When it's empty, right-click on it and format it (it doesn't matter what filesystem you format it to, your computer just needs to recognize it).
Open etcher, find the image and flash the SD card



o   When it finishes, eject the SD card.  For me this took about 10 minutes including the validation step.


First connection and setting up wi-fi
I strongly recommend your first connection be a physical wired connection between your RPi and your router that is connected to the internet.  
Connect the ethernet cable to the RPi
Some useful commands:
$ sudo ifconfig  # shows the Ip addresses
$ sudo iwlist wlan0 scan

Put in your SD card and power up your RPi
Connect the RPi to power; Wait a couple of minutes.  I show a solid red led and a green flashing led every 2-7 seconds
Find the RPi on your network.  I use Advanced IP scanner to scan the network.  Make sure to scan the network IP range similar to the IP address of your laptop.



Use PuTTy (https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) to SSH into the RPi at the correct IP (e.g. 10.0.0.237; Username “ubuntu”, password: “ubuntu”.

Optional:  If you need to use the RPi Wifi access point, the SSID is ubiquityrobotXXXX where XXXX is part of the MAC address. The wifi password is robotseverywhere.  Once connected, it is possible to log into the RPi with ssh ubuntu@10.42.0.1 with a password of ubuntu.
Connect to the SSID
Open a terminal and $ ssh ubuntu@10.42.0.1
If tightvncserver has been previously installed you can run $ tightvncserver
At this point open VNC Viewer on the laptop and enter the IP address plus “:1” and an image of the RPi desktop should appear.
When finished,  use $ vncserver -kill :1  # to kill the vncserver on the RPi
$ sudo reboot # to restart the RPi


Load vncserver which will allow you to log in to the RPi and run the GUI so you can change the wi-fi using the gui and also install brickv for the IMU via the gui.  (You only need brickv if using the Tinkerforge IMU.  Disregard of using a different IMU.)

$ sudo apt-get update
$ sudo apt-get install tightvncserver
Run $ tightvncserver

I used “ubuntu” as the password and NO for a view only password.
Download and install VNC Viewer on your laptop if that has not been done previously. https://www.realvnc.com/en/connect/download/vnc/windows/
You may need to sign up for an account.  I mistakenly installed the server version.  You only need the viewer






At this point open VNC Viewer on the laptop.
You will be asked to enter the IP address plus “:1”

Based on the image above, use “ubiquityrobot:1”



And then the password, I used “ubuntu” in the example above.
An image of the RPi desktop should appear.

Select Preferences -> Network connections to add wi-fi connection using the GUI.  Click edit connections in the network screen; I added a connection for my home wi-fi and one for my portable wi-fi (Verizon jetpack) The result should be close to this:

Then select Add an entry for your local wi-fi.  
I used WPA & WPA2 Personal as the Security type.  After this I rebooted.  The reason I use the GUI is because when I edited the interfaces file using the command line I seemed to lose the ubiquiti SSID and I also wanted more wi-fi connections (e.g. my Verizon Jetpack for later.)
Return to the PuTTy session
I ran into problems running catkin make later and I think it was because the background ROS nodes that were running.  Therefore to free up  memory during the setup process I will stop all the nodes and processes.  Those steps are:
$ rosnode list    # this shows the nodes currently running













(Edit startup file to disable magni launch)





I used $  rosnode kill { e.g. rosbridge_wss/rosapi}   # to kill each node
rosnode kill controller_spawner (failed)
rosnode kill joint_state_publisher
rosnode kill joy_node
rosnode kill motor_node
rosnode kill robot_state_publisher
rosnode kill rosbridge_ws/rosapi
rosnode kill rosbridge_ws/rosbridge_websocket
rosnode kill rosbridge_wss/rosapi
rosnode kill rosbridge_wss/rosbridge_websocket
rosnode kill rosout (showed that it worked, but the node continues to run)
rosnode kill teleop_twist_joy
rosnode kill tf2_web_republisher

ubuntu@ubiquityrobot:~$ rostopic list
rosnode kill battery_state
rosnode kill cmd_vel
rosnode kill diagnostics
rosnode kill joint_states
rosnode kill joy
rosnode kill left_error
rosnode kill motor_node/parameter_descriptions
rosnode kill motor_node/parameter_updates
rosnode kill odom
rosnode kill right_error
rosnode kill rosbridge_ws/client_count
rosnode kill rosbridge_wss/client_count
rosnode kill rosout
 rosnode killrosout_agg
rosnode kill statistics
rosnode kill tf
/tf2_web_republisher/cancel
/tf2_web_republisher/feedback
/tf2_web_republisher/goal
/tf2_web_republisher/result
/tf2_web_republisher/status
/tf_static
/ubiquity_velocity_controller/parameter_descriptions
/ubiquity_velocity_controller/parameter_updates
ubuntu@ubiquityrobot:~$



Or

rosnode kill controller_spawner joint_state_publisher joy_node motor_node robot_state_publisher rosbridge_ws/rosapi rosbridge_ws/rosbridge_websocket rosbridge_wss/rosapi rosbridge_wss/rosbridge_websocket rosout teleop_twist_joy tf2_web_republisher


Result:


$ killall -9 roscore  (kills everything ROS)

You can also use vncviewer to go to System Tools -> Task Manager
 Right click and Kill processes as needed

I did all this so the cpu could be basically idle before using catkin build on the Novatel GPS driver which will be done later.

So at this point you have an RPi with ROS loaded, that you can connect to your local network either by LAN or wi-fi.  You can use PuTTy to SSH or vncserver to access the GUI.

Other upgrades to consider:
$ pip --version     #  version 10.0.1 is available. Consider upgrading , but don't use $ pip install --upgrade   I tried this and it failed.  I recommend not trying this.


Network setup  (See Step 6 VPN setup if you intend to have a VPN)
Background:
https://github.com/mktk1117/six_wheel_robot/wiki/Communication-between-Raspberry-Pi-and-PC-(ROS)
http://wiki.ros.org/ROS/Tutorials/MultipleMachines
http://wiki.ros.org/ROS/NetworkSetup

Update the env.sh file on RPi:

$ sudo nano /etc/ubiquity/env.sh

From
To
#!/bin/sh
export ROS_HOSTNAME=$(hostname).local
export ROS_MASTER_URI=http://$ROS_HOSTNAME:11311
#!/bin/sh
export ROS_HOSTNAME=tractor_aj
export ROS_MASTER_URI=http://tractor_aj:11311

This assumes the Base computer and the Tractor computer are connected on the same network

Edit /etc/hosts on the Base computer to add the IPs of your Base computer and Tractor computer

Original Design
Current (8/8/2020)
192.168.43.129  tractor
192.168.43.186  base
127.0.0.1	localhost
127.0.1.1	al-ThinkPad-W530
192.168.193.95  tractor_aj
192.168.193.96  controller_aj

# The following lines are desirable for IPv6 capable hosts
::1     ip6-localhost ip6-loopback
fe00::0 ip6-localnet
ff00::0 ip6-mcastprefix
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters





Edit the /etc/hosts file on the Tractor computer:
Add the IPs of your Base computer and Tractor computer
192.168.43.129  tractor
192.168.43.186  base

Use the nano editor to change .bashrc.  Enter $ nano ~/.bashrc
.bashrc setup on Base computer:
source /opt/ros/kinetic/setup.bash
source ~/catkin_ws/devel/setup.bash

export ROS_HOSTNAME=base
export ROS_MASTER_URI=http://tractor:11311/


.bashrc setup on Tractor Computer:
source /opt/ros/kinetic/setup.bash
source ~/catkin_ws/devel/setup.bash

export ROS_HOSTNAME=tractor
export ROS_MASTER_URI=http://tractor:11311/

Note: before changes:




Comment out the magni_base:

$ sudo nano /usr/sbin/magni-base
Comment out line 32 and 33
Then Ctrl+o; enter to write the updated file; Ctrl+x to exit

Before
After





Other notes:
I came across this article about installing “How to Set Up a Headless Raspberry Pi, Without Ever Attaching a Monitor”.  Saving the link here in case there are useful tips: https://www.tomshardware.com/reviews/raspberry-pi-headless-setup-how-to,6028.html
