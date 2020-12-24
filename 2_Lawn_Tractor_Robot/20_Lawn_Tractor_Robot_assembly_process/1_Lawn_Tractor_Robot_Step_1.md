## Installation Guide - Step 1 - Install ROS on laptop

### Step 1
We are going to assume you have a laptop with a fresh install of Ubuntu 16.04 and have no previously installed ROS components.  Do not use 18.04.  I tried it and the install scripts below did not work.

In case you need to revert to 16.04 here is the URL: http://releases.ubuntu.com/releases/16.04/

Download the .iso file
Format a USB storage device
Use Etcher on Windows machine to flash the iso to the USB drive
Insert the USB drive in the Ubuntu laptop; Start up and select boot from USB
Don’t connect to wi-fi
Leave third party as unchecked
Select Erase Disk and Install Ubuntu
@ changes to disk, click continue
Choose timezone and keyboard
“ubuntu” for name, username and password; log in automatically
After about 15 minutes restart

After loading 16.04 for the first time, wait for software updater to recognize updates need to be run and then select install 

Install Chrony as the Network Time Protocol tool ref

        $ sudo apt install chrony

        $ sudo systemctl enable chrony

        $ sudo systemctl start chrony

        $ sudo systemctl status chrony  # check status


Optional (i.e. personal choice) steps:
Update wi-fi power saver feature:   (I had to do this to improve wi-fi) Run..

        $ sudo nano /etc/NetworkManager/conf.d/default-wifi-powersave-on.conf

Change: wifi.powersave = 3 To: wifi.powersave = 2; Save the file, which should require root password, close the editor and connect to your wi-fi, then reboot.  

Update 16.04 with latest updates: 

        $ sudo apt update

        $ sudo apt upgrade

Connect NAS drive https://blog.whabash.com/posts/mounting_synology_nas_shared_folder_nfs_ubuntu_16_10  # not working :(
Install Chrome.  Go to https://www.google.com/intl/en-US/chrome/browser/  Download and open with software install; Ubuntu software should load automatically in about 60 seconds.  Then click Install.  Launch and lock to Launcher.  If you sign in to Google your URL’s should be on the toolbar. 
Install Sublime as an editor using the ubuntu software GUI
Install Zoom for web conferencing
Install PuTTy $ sudo apt-get install putty
Install VNC viewer to access RPi using the GUI on the RPi.  
Download the file from https://www.realvnc.com/en/connect/download/viewer/
Use file manager and move the file to the Desktop
Open a terminal, go to Desktop, then make file executable with $ chmod +x VNC-Viewer-6.18.625-Linux-x64  # confirm the file name
Install Jupyter for notebooks


First install the latest PIP:


        $ sudo su root

        $ apt-get purge -y python-pip 

        $ wget https://bootstrap.pypa.io/get-pip.py 

        $ python ./get-pip.py 

        $ apt-get install python-pip

(https://www.digitalocean.com/community/tutorials/how-to-set-up-a-jupyter-notebook-to-run-ipython-on-ubuntu-16-04)


        $ sudo apt-get update

        $ sudo apt-get -y install python2.7 python-pip python-dev


        $ sudo apt-get -y install ipython ipython-notebook

        $ sudo -H pip install jupyter

Alternate:

        $ sudo apt install python3-pip

        $ jupyter notebook # to open Jupyter


### Step 2.
Install git and curl software because we will need it later.

        $ sudo apt install git

        $ sudo apt install curl


The people at https://linorobot.org/ have done a very nice job of making it easy to install ROS.  We will clone their installation routine and execute it to install ROS.

        $ git clone https://github.com/linorobot/rosme

        $ cd rosme

        $ ./install
        

Reference URL: https://github.com/linorobot/linorobot/wiki/1.-Getting-Started

If you receive the following message 



you will have to follow the standard installation process from here: http://wiki.ros.org/kinetic/Installation.  See: http://wiki.ros.org/ROS/Installation/TwoLineInstall  there is a simplified installation statement that looks useful..

        $ curl https://raw.githubusercontent.com/oroca/oroca-ros-pkg/master/ros_install.sh | bash -s cws_oroca kinetic

During the installation process I was prompted for the root password once.

If all goes well, after a few minutes (e.g 15 minutes) you will receive the following message:


Note the suggestion to run $ rosdep update
I ran it.  Now go to Step 3.

#### Step 2 - ALTERNATE APPROACH 
Alternate ROS Implementation using the instructions at http://wiki.ros.org/ROS/Installation:

        $ sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'

        $ sudo apt-key adv --keyserver hkp://ha.pool.sks-keyservers.net:80 --recv-key 421C365BD9FF1F717815A3895523BAEEB01FA116

        $ sudo apt-get update

        $ sudo apt-get install ros-kinetic-desktop-full

        $ sudo rosdep init

        $ rosdep update

        $ echo "source /opt/ros/kinetic/setup.bash" >> ~/.bashrc

        $ source ~/.bashrc

        $ sudo apt-get install python-rosinstall python-rosinstall-generator python-wstool build-essential

You have now installed ROS.  If you want to check to see how the variable names are setup you can display them by entering the following command: $ printenv | grep ROS  The output will look similar to this:



### Step 3:
Create a ROS Workspace Using Catkin:

        $ cd

        $ source /opt/ros/kinetic/setup.bash

        $ mkdir -p ~/catkin_ws/src

        $ cd ~/catkin_ws/

        $ catkin_make  # I think you want this to be $ catkin build because you use “build” in step 4 and it is now recommened.

If all goes well you should see this:


### Step 4:

                $ source devel/setup.bash

                $ echo $ROS_PACKAGE_PATH      #This command is to check To make sure your workspace is properly overlayed by the setup script.
                
The output should look like:

                $ roscd     # It should to take you to: ubuntu@ubuntu-HP-ProBook-655-G3:~/catkin_ws/devel$

To avoid having to run $ source ~/catkin_ws/devel/setup.bash whenever you open a new terminal you have to add the aforementioned line in the very end of your ~/.bashrc file.

Use the nano editor to change .bashrc.  Enter 

                $ nano ~/.bashrc 

Use the down arrow and go to the bottom of the file.  It should look like this:


Enter 
source /home/ubuntu/catkin_ws/devel/setup.bash

For Azure virtual server: /home/laj0xsp/catkin_ws/devel/setup.bash

It should now look like this:  {or replace “ubuntu” with your userid}


Then "Ctrl+o"; enter; to write the updated file; Ctrl+x to exit

Ctrl+Alt+T to open a new window.  In that new window enter $ roscd
The results should be:

You can close both windows.  You now have ROS installed with the catkin environment setup.


TODO: 
Decide if we need sudo apt-get install gparted  in order to manage partitions
I am following this https://tuxboot.org/download/ in order to test clonezilla