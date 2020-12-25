rviz is a 3D visualizer for the Robot Operating System (ROS) framework, you can find more information about [rviz in the ROS wiki](http://wiki.ros.org/rviz). It can be implemented in your system in several ways; but in this document we will address two: the installation in a complete system and the installations through docker. The latter in my opinion has many advantages and although learning to manipulate docker is not very complicated, there comes a point that we are saturated with continuing to add topics to the list.
Seen from my point of view, which is someone with basic knowledge, on several occasions I have run into problems with package installations and libraries, mainly due to the python system with ROS. Let us remember that ROS-1 works with python2 and currently a system in use and abuse, it frequently runs everything in python3 which makes things break, as for example with pip. Docker gives us the opportunity to encapsulate everything in a virtualization of very low demand of requirements and to maintain the two ends in good health. It also offers an interesting way for w10 users through the new ubuntu system console that is installed from the microsoft application store. As we see there are several ways of looking at the same isues, the good news is that we have options and we can choose what we want, so let's get to things ...

### Classic install


### Docker linux install

docker run -p 6080:80 --device=/dev/input/js0 rosagriculture/tractor_sim

### Docker W10 install