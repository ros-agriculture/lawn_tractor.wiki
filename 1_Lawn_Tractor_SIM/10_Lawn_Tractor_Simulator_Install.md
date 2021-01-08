## Installing

It can be implemented in several ways; but in this document we will address two main ways:

- Local installation. A complete system installation
- Docker installation.
    - [Tractor SIM](10_Lawn_Tractor_Simulator_Install#docker-tractor-sim). An implementation of lubuntu + ROS + Rviz + [**move_base**](http://wiki.ros.org/move_base) and many other software packages, that you can access throu your browser over vnc.
    - [Lawn Tractor](10_Lawn_Tractor_Simulator_Install#docker-lawn-tractor).  An implementation of ROS + Rviz + [**move_base_flex**](https://wiki.ros.org/move_base_flex) and many other software packages, that is more advance than the previos one.

Seen from my point of view, which is someone with basic knowledge, on several occasions I have run into problems with package installations and libraries, mainly due to the python system with ROS. Let us remember that ROS-1 works with python2 and currently a system in use and abuse, it frequently runs everything in python3 which makes things break, as for example with pip. Docker gives us the opportunity to encapsulate everything in a virtualization of very low demand of requirements and to maintain the two ends in good health. It also offers an interesting way for w10 users through the new ubuntu system console that is installed from the microsoft application store. As we see there are several ways of looking at the same isues, the good news is that we have options and we can choose what we want, so let's get to things ...
to install the set you have the following options: local installation, docker linux, docker w10 and virtual server in the cloud.. so..

### Local installation

If you don't have a Ubuntu 16.04 computer running ROS Kinetic. [This script](https://github.com/linorobot/rosme) provided by [LinoRobot](https://linorobot.org/) will install ROS for you. This simulator runs on Ubuntu 16.04 and ROS Kinetic, therefore you should have a similar base system, which is rare and is where docker practicality comes in.. Then you should run the following command in bash..


    $ cd catkin_ws/src

    $ git clone https://github.com/ros-agriculture/ros_lawn_tractor.git
    
    $ git clone https://github.com/ros-agriculture/geonav_transform.git
    
    $ cd ..
    
    $ rosdep update
    
    $ rosdep install -y --from-paths . --ignore-src --rosdistro ${ROS_DISTRO}

    $ sudo apt-get install python-catkin-tools -y
    
    $ catkin build

    $ source devel/setup.bash

    $ echo "source ~/catkin_ws/devel/setup.bash" >> ~/.bashrc # Add new catkin build source to your startup script

    $ roslaunch lawn_tractor_sim lawn_tractor_sim.launch



### Docker installation
Two main containers are used: **Docker Tractor SIM** and **Docker Lawn Tractor**; but for more up-to-date information it is advisable to check [ros-a page at docker hub](https://hub.docker.com/u/rosagriculture). Also maybe usefull install [portainer](https://www.portainer.io/) to better manage docker, some of us find it very useful. So...

#### Docker Tractor SIM
An implementation of lubuntu + ROS + Rviz + [**move_base**](http://wiki.ros.org/move_base) and many other software packages, that you can access throu your browser over vnc.

Follow this steps for getting your docker container working.

Install Docker, so If you have docker installed skip to Download Start File.

    $ sudo curl -sSL https://get.docker.com | sudo sh

Get Start File


    $ wget https://raw.githubusercontent.com/ros-agriculture/lawn_tractor/master/docker/start.sh

give the appropriate privileges to run the file

    $ sudo chmod +x start.sh

And now that we have everything ready, we run it

    $ ./start.sh

The first time it will download the docker container to your machine, depending on your connection this may take a while. In the following occasions this will not happen. After that initial download, the container will automatically start and you will be able to access the simulator container by terminal; but it will be much more comfortable for you to work with terminator to be able to create multiple instances of the docker image .. So ..

    $ terminator

and to load the simulator itself, you must execute:
    
    roslaunch lawn_tractor_sim lawn_tractor_sim.launch

If you are unfamiliar with Docker, it is suggested you learn the basics from a source such as - https://docker-curriculum.com
 To use the docker instance in the future please check out the wiki: https://github.com/ros-agriculture/tractor_sim/wiki

#### Docker Lawn Tractor

Follow this steps for getting your docker container working.

Install Docker, so If you have docker installed skip to Download Start File.

    $ sudo curl -sSL https://get.docker.com | sudo sh

Get Start File


    $ wget https://raw.githubusercontent.com/ros-agriculture/lawn_tractor/master/docker/start.sh

give the appropriate privileges to run the file

    $ sudo chmod +x start.sh

And now that we have everything ready, we run it

    $ ./start.sh

The first time it will download the docker container to your machine, depending on your connection this may take a while. In the following occasions this will not happen. After that initial download, the container will automatically start and you will be able to access the simulator container by terminal; but it will be much more comfortable for you to work with terminator to be able to create multiple instances of the docker image .. So ..

    $ terminator

and to load the simulator itself, you must execute:
    
    roslaunch lawn_tractor_sim lawn_tractor_sim.launch

If you are unfamiliar with Docker, it is suggested you learn the basics from a source such as - https://docker-curriculum.com
 To use the docker instance in the future please check out the wiki: https://github.com/ros-agriculture/tractor_sim/wiki

#### Docker W10 install

**Pending doc**

### Cloud Based Simulation
[Here](https://www.loom.com/share/c9868920819a466d827d522a2aa76c8e) you vill find a tutorial on running the lawn tractor simulator at [The Construct page](https://www.theconstructsim.com/) and using the [ROS Development Studio](https://www.theconstructsim.com/rds-ros-development-studio/?utm_source=youtube&utm_medium=ros_q_a_150). The ROSJect file with simulator already [here](http://www.rosject.io/l/8e95478/).
