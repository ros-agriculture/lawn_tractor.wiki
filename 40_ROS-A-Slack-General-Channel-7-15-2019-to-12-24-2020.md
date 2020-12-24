ROS Agriculture General Slack Channel July 15, 2019 to December 24, 2020

Note:  The Github Wiki system apparently doesn't allow images?


Unlock messages prior to July 15th, 2019 in ROS Agriculture
To view and search all the messages in your workspace’s history, rather than just the 10,000 most recent, upgrade to one of our paid plans.
See Upgrade Options
July 16th, 2019



Bob Hassett  7:13 AM

Bob Hassett
How are the times added?

Thread in #general | Jul 15th, 2019 | View message


ROS-A  7:01 PM
@channel [Meeting Reminder]  ROS Agriculture community meeting starts in an hour.  Web meeting link: http://meet.ros-a.org  Meeting ID is: 143104309  Mat Sadowski from the Weekly Robotics Newsletter https://weeklyrobotics.com/ will be joining us tonight.  Sohin has put together a presentation on the safety system for the ROS Lawn Tractor.

weeklyrobotics.com
Weekly Robotics Newsletter | Go, Robots!
Weekly Robotics Newsletter - stay up to date on state of the art robotics, drones, space, open source projects and research.

1

1



1 reply
1 year ago
View thread



Mat Sadowski  9:06 PM
Thanks for having me Today! Here is the Weekly Robotics presentation: https://docs.google.com/presentation/d/1u5VPv9YZxDVfFqGmiufRq6XSk6bi1KnZdBs79LzhzHc/edit?usp=sharing


I'd appreciate any feedback you might have on this project


ROS-A  9:06 PM
Notes from the community meeting:
20:37:31     From Sohin Shah : https://drive.google.com/file/d/130skA97lfejbSxHW7Xglh4feI7UOnHVa/view
20:39:49     From Matt Droter  : IMU https://www.tindie.com/products/onehorse/ultimate-sensor-fusion-solution-lsm6dsm-lis2md/
21:04:03     From Matt Droter  : Functional Safety Presentation - https://youtu.be/s-fSUk30Yhc?t=219
PDF 

ros_lawn_tractor_safety.pdf
PDF from Google Drive
Click to open in Google Drive



Tindie
Ultimate Sensor Fusion Solution - LSM6DSM + LIS2MD by Pesky Products on Tindie
EM7180 Sensor Hub coupled with the LSM6DSM + LIS2MDL IMUs provides < 2 degree heading accuracy! (119 kB)
https://cdn.tindiemedia.com/images/resize/s0Q9JbD6Gm9NdY7d9X1GqVmD8_0=/p/1200x630/smart/i/44691/products/2019-02-24T06%3A11%3A53.953Z-_i3mrqdfy-r63F3CMIzO9sWL2H2atGE2VOo7clZaD6dsVJqwFhG_KPAiIncYUbQxEWZetj4Siac9D_CEbolf1elDZhd5uvpV_eHv18VEWJW0MV2LBHI4KRx4x_xbYXMRTb6h_pbKq8tlL2UtR44dv_.jpg

YouTube | ROS Agriculture
Communitymeeting 09252018


1


July 17th, 2019



ROS-A  12:15 PM
Recording from the community meeting:  https://youtu.be/dgBTCRYIthg

YouTube | ROS Agriculture
Community Meeting 07172019


1



1 reply
1 year ago
View thread



kalyan  4:16 PM
https://venturebeat.com/2019/07/17/aws-udacity-deepracer-scholarship/

VentureBeat
AWS and Udacity launch DeepRacer machine learning course and scholarship
AWS and Udacity are teaming up to launch a scholarship program to teach students how to devise AI models that drive autonomous cars.
Jul 17th, 2019 (104 kB)
https://venturebeat.com/wp-content/uploads/2019/07/blog.png?w=1200&strip=all
July 18th, 2019



seebq  10:03 AM
we quietly released our Boustrophedon planner for ROS: https://github.com/Greenzie/boustrophedon_planner under MIT license (so have at it!)

GitHub
Greenzie/boustrophedon_planner
Coverage path planner. Contribute to Greenzie/boustrophedon_planner development by creating an account on GitHub.


2



10:03
Here’s it in action:
greenzie_boustrophedon_planner_rviz_image.png 





10:04
Watch out dumb robomowers that go back and forth!  This is much more efficient way to cover a lawn or field

10:05
Would love help with docs, samples, usage, etc.


jsampson  11:01 AM
I noticed you had posted your Boustrophedon code a week before you announced it. And after you announced it I looked and two people had already forked your code. When I looked at those I realized they are both collections of navigation and planners. They apparently fork anything they run across. But they make a great index as a starting point. So I would suggest people browse through these list to see if you find something that interests you.

https://github.com/Forrest-Z?tab=repositories
https://github.com/NEU-ZJX?tab=repositories

GitHub
Forrest-Z - Overview
A fake programmer. Forrest-Z has 393 repositories available. Follow their code on GitHub.


GitHub
NEU-ZJX - Overview
NEU-ZJX has 106 repositories available. Follow their code on GitHub.


1

2




ssohin  11:28 AM
The IROS 2020 Organizing Committee is looking for a motivated graduate student volunteer to organize Tutorials for IROS 2020 in Las Vegas (25 -29 Oct). This is a highly-visible, core organizing role that requires initiative, excellent organizational and communication skills, and good time management.
Students interested in this position should email the IROS 2020 Program Chair, Paul Oh, at paul.oh@unlv.edu, using the subject line [IROS 2020 Tutorials] and CC Megan Emmons (mremmons@rams.colostate.edu), Senior Chair of RAS Student Activities Committee. Applicants should include their CV and highlight their volunteer and research experience as both of those skills will be crucial to the success of the event. The deadline for application consideration is 1 August 2019.

1


July 21st, 2019



Het Shah  11:19 PM
Hello everyone, I am Het Shah, a fourth year undergraduate at Indian Institute of Technology, Kharagpur pursuing Mechanical Engineering. I have experience working on autonomous vehicles specifically on Motion Planning And Controls. I was exploring the applications of Robotics in everyday life and how can I contribute back to the community and found ROS Agriculture. I would love to explore robotics in agriculture especially for a country like India where significant population relies on agriculture. Please let me know any specific project on which I can contribute.

1 reply
1 year ago
View thread

July 23rd, 2019



Karthik Sundar  6:26 AM
IMG-20190723-WA0002.jpg 






seebq  9:23 AM
Fresh from arxiv.org: https://arxiv.org/pdf/1907.09224.pdf and the library looks great: https://github.com/ethz-asl/polygon_coverage_planning  this is much better than the https://github.com/Greenzie/boustrophedon_planner we posted, but ours might be better for mowing for now (we only go one direction to make those nice stripes)

GitHub
ethz-asl/polygon_coverage_planning
Coverage planning in general polygons with holes. Contribute to ethz-asl/polygon_coverage_planning development by creating an account on GitHub.


GitHub
Greenzie/boustrophedon_planner
Coverage path planner. Contribute to Greenzie/boustrophedon_planner development by creating an account on GitHub.


1





6 replies
Last reply 1 year ago
View thread



ROS-A  7:00 PM
@channel [Meeting Reminder]  ROS Agriculture community meeting starts in an hour.  Web meeting link: http://meet.ros-a.org  Meeting ID is: 143104309  Open discussion / project review tonight.


ROS-A  9:19 PM
Notes from the community meeting:
20:12:47     From Sohin Shah : ERLE Brain: http://docs.erlerobotics.com/brains/erle-brain-3
20:44:05     From Sohin Shah : Adafruit LED Matrix: https://www.adafruit.com/product/2736
20:47:45     From Matt Droter  : Arduino IDE Setup  http://wiki.ros.org/rosserial_arduino/Tutorials/Arduino%20IDE%20Setup
20:49:45     From Matt Droter  : Adafruit Feather M0 with RFM95 LoRa Radio - 900MHz - RadioFruit  https://www.adafruit.com/product/3178

docs.erlerobotics.com
Erle-Brain 3 | Erle Robotics Docs
Erle Robotics Official Docs

adafruit.com
Flexible Adafruit DotStar Matrix 8x32 - 256 RGB LED Pixels
For advanced DotStar fans, we how have a bendable, flexible 8x32 DotStar LED Matrix! Control all 256 ultra-bright LEDs using only 2 microcontroller pins, set each LED as you wish to scroll ...
PRICE
$99.95 USD
STOCK
21 IN STOCK

adafruit.com
Adafruit Feather M0 with RFM95 LoRa Radio - 900MHz
This is the Adafruit Feather M0 RFM95 LoRa Radio (900MHz). We call these RadioFruits, our take on an microcontroller with a &quot;Long Range (LoRa)&quot; packet radio transceiver with built ...
PRICE
$34.95 USD
STOCK
OUT OF STOCK

July 24th, 2019



ROS-A  10:37 AM
Recording from the community meeting:  https://youtu.be/I1xGBc-KcXs

YouTube | ROS Agriculture
Community Meeting 07242019

July 25th, 2019



jsampson  12:50 PM
Are there going to be videos posted from Ag Info conference?

1 reply
1 year ago
View thread

July 30th, 2019



ROS-A  7:00 PM
@channel [Meeting Reminder]  ROS Agriculture community meeting starts in an hour.  Web meeting link: http://meet.ros-a.org  Meeting ID is: 143104309  Open discussion / project review tonight.


ROS-A  9:05 PM
Notes from the community meeting:
20:07:44     From Sohin Shah : https://www.amazon.com/Suncast-GDS200D-Garden-Scooter/dp/B000TM8K7E/ref=sr_1_3?keywords=garden%2Bscooter&qid=1564535058&s=gateway&sr=8-3&th=1
20:08:21     From Sohin Shah : Metal Garden Scooter: https://www.amazon.com/Sunnydaze-Rolling-Garden-Degree-Swivel/dp/B01CR8GILC/ref=sr_1_2_sspa?keywords=garden+scooter&qid=1564535058&s=gateway&sr=8-2-spons&psc=1&spLa=ZW5jcnlwdGVkUXVhbGlmaWVyPUEzSFVQNDBMNEs2VE1HJmVuY3J5cHRlZElkPUEwNzUwNTk5MTUwT0RLVUU2VlJHViZlbmNyeXB0ZWRBZElkPUEwNDM3NjQ1Mk9GSzdJMjdFMzBFOSZ3aWRnZXROYW1lPXNwX2F0ZiZhY3Rpb249Y2xpY2tSZWRpcmVjdCZkb05vdExvZ0NsaWNrPXRydWU=
20:26:06     From Matt Droter  : ultrasonic sensor https://www.ebay.com/itm/JSN-SR04T-Waterproof-Ultrasonic-Sensor-Distance-Detection-Module-for-Arduino/183304077630?_trkparms=aid%3D333200%26algo%3DCOMP.MBE%26ao%3D1%26asc%3D20171012094517%26meid%3Da4bf836d34454d8888220b1702531588%26pid%3D100008%26rk%3D6%26rkt%3D12%26sd%3D273550496437%26itm%3D183304077630%26pg%3D2047675&_trksid=p2047675.c100008.m2219
20:27:02     From Sohin Shah : RealSense Bundle: https://store.intelrealsense.com/buy-intel-realsense-depth-and-tracking-bundle.html
20:44:49     From Matt Droter  : reinforcement learning with AWS RoboMaker  https://aws.amazon.com/blogs/machine-learning/an-introduction-to-reinforcement-learning-with-aws-robomaker/
20:50:47     From Matt Droter  : ROS-Based Approach for robot as a service in cloud computing  https://www.researchgate.net/publication/311583610_ROS-Based_Approach_for_robot_as_a_service_in_cloud_computing
20:55:26     From AllanScherger : https://simplynuc.com/nuc-products/
July 31st, 2019



ROS-A  2:27 PM
Recording from the community meeting:  https://youtu.be/NAOeOLpYAuI

YouTube | ROS Agriculture
Community Meeting 07302019

August 1st, 2019



Walter Langlois  12:50 AM
Anybody used one of these https://www.seeedstudio.com/HPS-3D160-Solid-State-LiDAR.html  They seem real cheap

seeedstudio.com
HPS-3D160 Solid-State LiDAR
HPS-3D160 is a new generation high-performance solid-state LiDAR sensor based on the principle of ToF, with optimized lighting system and low distortion infrared optical lens, measure distance up to 12m on 90% reflective rate white target


1




2 replies
Last reply 1 year ago
View thread

August 4th, 2019



Walter Langlois  2:45 PM
Thanks
August 6th, 2019



ROS-A  7:00 PM
@channel [Meeting Reminder]  ROS Agriculture community meeting starts in an hour.  Web meeting link: http://meet.ros-a.org  Meeting ID is: 143104309  Open discussion / project review tonight.


ROS-A  9:03 PM
Notes from the community meeting:
20:04:41     From Matt Droter : OpenIMU - https://openimu.readthedocs.io/en/latest/intro/what-is-openimu.html
20:06:20     From Matt Droter : OpenIMU300ZA EZ - https://www.mouser.com/ProductDetail/ACEINNA/OpenIMU300ZA?qs=u16ybLDytRanAzo5jn8xEg%3D%3D
20:13:55     From Matt Droter : 8 Channel I2C Solid State Relay Module for Arduino Raspberry PI and All Mic, ... https://www.amazon.com/dp/B07JGSNWFF/ref=cm_sw_r_tw_dp_U_x_TwIsDbH1MMV31
20:16:05     From Jeff Sampson : https://www.mpja.com/High-Power-MOS-Driver-Module-400W/productinfo/35379+MP
20:21:21     From Matt Droter : Firmata - https://www.arduino.cc/en/reference/firmata
PyMata - https://pypi.org/project/PyMata/1.4/
20:21:35     From Matt Droter : ROS Arduino Tutorials  http://wiki.ros.org/rosserial_arduino/Tutorials
20:36:18     From Matt Droter : ROS andriod sensors https://github.com/yycho0108/ros_android_sensors
20:38:59     From Matt Droter : ROSbags - http://wiki.ros.org/rosbag
20:46:20     From Matt Droter : ROS RQT http://wiki.ros.org/rqt
August 7th, 2019



ROS-A  9:48 AM
Recording from the community meeting:  https://youtu.be/OUh3guM09YU

YouTube | ROS Agriculture
Community Meeting 08062019

August 13th, 2019



Shawn Schaerer  4:21 PM

Shawn Schaerer
any feedback on this estop?  We are looking at getting one.  I also was looking at Tele-Radio (https://www.tele-radio.com/) Panther or Tiger which has a good SIL / PL rating

From a thread in #general | Aug 13th, 2019 | View reply


ROS-A  7:00 PM
@channel [Meeting Reminder]  ROS Agriculture community meeting starts in an hour.  Web meeting link: http://meet.ros-a.org  Meeting ID is: 143104309  Presentation by Joe Speed Field CTO at ADLINK Technology  https://www.linkedin.com/in/joespeed   Also, Nick Fragale from Rover Robotics https://roverrobotics.com/ will be joining us.

roverrobotics.com
Rover Robotics
Our goal is to make reliable and rugged mobile robots easier to build.

1

1

1




ROS-A  9:15 PM
Notes from the community meeting:
19:53:39     From Joe Speed : - our ground robotics collaboration Rover Robotics with Intel + ADLINK + AWS RoboMaker

- why ROS2 with Cyclone DDS for mobile robots (I'll talk about why AWS is working with it)

- why Rover Robotics is great base for ROS-Agriculture
20:02:45     From Sohin Shah : FarmBot: https://farm.bot/
20:03:35     From Matt Droter  : Joe Speed Field CTO at ADLINK Technology https://www.adlinktech.com
Nick Fragale Founder Rover Robotics https://roverrobotics.com
20:04:07     From Joe Speed : - our ground robotics collaboration Rover Robotics with Intel + ADLINK + AWS RoboMaker

- why ROS2 with Cyclone DDS for mobile robots (I'll talk about why AWS is working with it

- why Rover Robotics is great base for ROS-Agriculture
20:08:54     From Joe Speed : https://blog.roverrobotics.com/ros-2-is-it-time-to-switch-tutorial-included/
20:19:22     From Joe Speed : https://github.com/RoverRobotics
20:31:10     From Joe Speed : http://poultrypatrol.com
20:50:38     From Matt Droter  : https://micro-ros.github.io/ (edited) 

1




Joe Speed  9:16 PM
hi Folks, Nick and I enjoyed talking w you Nick is nick@roverrobotics.com  I’m joe.speed@adlinktech.com for iMessage or email, or twitter DM @joespeeds

3




Joe Speed  9:23 PM
Eclipse Cyclone DDS, a small & fast open source DDS for ROS 2 mobile robots was mentioned that works with ROS 2 Dashing and is being contributed to ROS 2 Eloquent. Here is the source https://github.com/atolab/rmw_cyclonedds  https://github.com/eclipse-cyclonedds/cyclonedds (edited) 

GitHub
atolab/rmw_cyclonedds
ROS2 RMW layer for Eclipse Cyclone DDS. Contribute to atolab/rmw_cyclonedds development by creating an account on GitHub.


GitHub
eclipse-cyclonedds/cyclonedds
Eclipse Cyclone DDS project. Contribute to eclipse-cyclonedds/cyclonedds development by creating an account on GitHub.


9:26
we make DDS and IoT software. We also make rugged compute modules, edge AI HW used by lots of robot makers. Our engineering is better than our website

www.adlinktech.com

9:27
</ad off>
August 14th, 2019



ROS-A  6:25 PM
Recording from the community meeting:  https://youtu.be/ZhmcZRKVe4s

YouTube | ROS Agriculture
Community Meeting 08132019

August 15th, 2019



Chouaib  11:00 AM
Hello there. My name is Chouaib Harik, and I'm a postdoc research fellow at the Center for Precision Agriculture (precisionag.no) that belongs to the Norwegian Institute for Bioeconomy. I'm working on both indoor an outdoor navigation for agricultural vehicles. I'm glad to join the channel, and looking forward to interact with you guys.

Best,
Chouaib

7

1


August 18th, 2019



Mahmoud Shoshah  4:04 AM
This is a physical simulation of Al-Jazari's robot, DoDo, in Gazebo.

https://youtu.be/H0qd8Xrwdqo

YouTube | Aljazari الچزرى
DoDo's physical simulation


2


August 20th, 2019



ROS-A  7:01 PM
@channel [Meeting Reminder]  ROS Agriculture community meeting starts in an hour.  Web meeting link: http://meet.ros-a.org  Meeting ID is: 143104309  Open discussion / project review tonight.


ROS-A  9:16 PM
Notes from the community meeting:
20:14:48     From Matt Droter  : ROS Canbus_Interface  https://github.com/juancamilog/canbus_interface
20:15:55     From Matt Droter  : ROS canopen node http://wiki.ros.org/ros_canopen
20:16:09     From jeremy : that’s the one I forked to transmit can bus messages too. Not sure how performant it is.
20:16:33     From jeremy : ...juancamilog
20:17:04     From Jeff Sampson : Okay, I had to look it up. We are using http://wiki.ros.org/socketcan_interface
20:22:57     From Ross V. : Ok. Thanks I'm thinking about making the modules based on STM32F1x or similar because thats what I'm familar with
20:24:32     From Matt Droter  : Kar-Tech’s CAN-enabled 12V linear actuators  http://kar-tech.com/products/additional-devices/12-24v-linear-actuator.html
20:29:56     From Matt Droter  : CANable USB to CAN - https://www.tindie.com/products/protofusion/canable-usb-to-can-bus-adapter/
20:33:18     From Matt Droter  : CAN Bus module https://www.ebay.com/itm/5Pcs-MCP2515-Module-CAN-Bus-Module-TJA1050-Receiver-SPI-For-Arduino-US/302214924267?ssPageName=STRK%3AMEBIDX%3AIT&_trksid=p2057872.m2749.l2649
20:34:28     From Matt Droter  : CAN Bus books https://copperhilltech.com/technical-literature/
20:35:25     From Jeff Sampson : The Tindie isolated module: https://store.protofusion.org/product/canable-pro/
20:36:52     From Ross V. : https://blog.hackster.io/the-can32-an-esp32-based-can-bus-board-af5c9e1bd8ec
20:45:05     From Matt Droter  : ISOBlue 2.0 https://www.isoblue.org/
20:51:41     From Matt Droter  : Vehicle spy https://www.intrepidcs.com/products/software/vehicle-spy/
20:54:17     From Matt Droter  : Jeff's F9P https://github.com/ros-agriculture/ublox_f9p
20:55:30     From Ross V. : http://vt-designer.com/en/product/isoaglib
21:01:52     From Matt Droter  : F9P GPS 2.5cm $200 https://www.ardusimple.com/ (edited) 
August 21st, 2019



ROS-A  6:44 AM
Recording from the community meeting:  https://youtu.be/qPVySvJhfbY

YouTube | ROS Agriculture
Community Meeting 08202019



Shawn Schaerer  12:52 PM
Here is a J1939 library.  Not sure if anyone has seen it.  https://github.com/famez/J1939-Framework

GitHub
famez/J1939-Framework
Framework to work with J1939 Frames used in CAN bus in bus, car and trucks industries - famez/J1939-Framework

August 22nd, 2019



ROS-A  1:11 PM
There is a new Channel (#safety) for the discussion of Ag robot safety.  If you would like to learn how to make your robot safe or have a safety system on your robot please join the discussion.

1

1




ROS-A  6:17 PM
Dr. Chouaib Harik from the Center for Precision Agriculture (precisionag.no) will be joining us at the Lawn Tractor meeting Friday at 12 noon Eastern Standard Time.  Please join us if you are available.  Meeting link is http://meet.ros-a.org

1

2


August 27th, 2019



defied  6:26 PM
Does anyone know if any ROS-based companies are headed to CONEXPO in March?


ROS-A  7:00 PM
@channel [Meeting Reminder]  ROS Agriculture community meeting starts in an hour.  Web meeting link: http://meet.ros-a.org  Meeting ID is: 143104309  Open discussion / project review tonight.


ROS-A  9:03 PM
Notes from the community meeting:
20:02:34     From Matt Droter  : Click PLC's https://www.automationdirect.com/adc/overview/catalog/programmable_controllers/click_series_plcs_(stackable_micro_brick)
20:11:18     From Matt Droter  : Nano https://gist.github.com/droter/50cd4e0affc4a6071945a8c68b975629
20:31:15     From Matt Droter  : Sohin's presentation on the lawn tractor safety system.  https://drive.google.com/open?id=130skA97lfejbSxHW7Xglh4feI7UOnHVa
20:34:26     From Sohin Shah : Greenzie Path Planner: https://github.com/Greenzie/boustrophedon_planner
20:45:37     From Wilbert Talen : Inclinometer https://www.mouser.ca/TE-Connectivity/Sensors/Motion-Position-Sensors/Inclinometers/DOG2-MEMS-Series/_/N-ccfn7?P=1yro7l2Z1yzs6ii
20:47:11     From Wilbert Talen : This one is also pretty good for an inclinometer but not as stable as the one above https://www.sparkfun.com/products/12756
20:52:21     From Wilbert Talen : https://www.ardusimple.com/simplertk2blite/
20:55:08     From Jeff Sampson : ublox eval board configuration: https://github.com/u-blox/ublox-C099_F9P-uCS


4 replies
Last reply 1 year ago
View thread

August 28th, 2019



ROS-A  9:39 AM
Recording from the community meeting:  https://youtu.be/_F2cypAu4l4

YouTube | ROS Agriculture
Community Meeting 08272019

September 3rd, 2019



ROS-A  7:00 PM
@channel [Meeting Reminder]  ROS Agriculture community meeting starts in an hour.  Web meeting link: http://meet.ros-a.org  Meeting ID is: 143104309  Open discussion / project review tonight.


ROS-A  9:14 PM
Notes from the community meeting:
20:07:37     From Jeff Sampson : Connection techniques: http://sampson-jeff.com/article/art1/art1-1.htm
20:08:38     From Matt Droter  : KiCad http://kicad-pcb.org/
20:14:43     From Matt Droter  : PiCAN 2 - CAN Bus Interface for Raspberry Pi  https://copperhilltech.com/pican-2-can-bus-interface-for-raspberry-pi/
20:15:10     From Matt Droter  : The PiCAN board is fully compatible with the new Raspberry Pi 4 Model B.
20:35:29     From Matt Droter  : ros wstool http://wiki.ros.org/wstool
20:51:26     From Ross V. : https://opendds.org/about/
20:57:36     From Matt Droter  : ROS2 Tutorial https://index.ros.org/doc/ros2/Tutorials/
20:59:01     From Matt Droter  : ROS2 Efficient intra-process communication https://index.ros.org/doc/ros2/Tutorials/Intra-Process-Communication/
21:07:36     From jeremy : https://roscon.ros.org/2015/
21:08:17     From Matt Droter  : Proposal for Implementation of Real-time Systems in ROS 2  https://design.ros2.org/articles/realtime_proposal.html
September 4th, 2019



ROS-A  9:19 AM
Recording from the community meeting:  https://youtu.be/svZZddLVakU

YouTube | ROS Agriculture
Community Meeting 090932019

September 10th, 2019



ROS-A  7:00 PM
@channel [Meeting Reminder]  ROS Agriculture community meeting starts in an hour.  Web meeting link: http://meet.ros-a.org  Meeting ID is: 143104309  Open discussion / project review tonight.


ROS-A  9:03 PM
Notes from the community meeting:
20:04:58     From Matt Droter  : Joystick https://github.com/ros-agriculture/tractor_teleop
20:28:09     From Ross V. : Matt- might be 5 dollars to cut one of these open if a custom sensor mount is difficult to fab Spark Plugs Engine Digital Tach Hour Meter Tachometer Gauge Motorcycle ATV P6r3 https://ebay.us/ZSZ2bG
20:29:22     From Matt Droter  : Here are a couple of examples of making odometry from encoder data
https://answers.ros.org/question/241602/get-odometry-from-wheels-encoders/
https://answers.ros.org/question/296112/odometry-message-for-ackerman-car/
How I built ROS odometry for Ackermann vehicle without encoder - https://medium.com/@waleedmansoor/how-i-built-ros-odometry-for-differential-drive-vehicle-without-encoder-c9f73fe63d87
20:34:41     From Matt Droter  : The fuse stack provides a general architecture for performing sensor fusion https://github.com/locusrobotics/fuse
20:50:18     From Matt Droter  : Ground speed radar http://www.dickey-john.com/product/radar-iii/
20:54:41     From Matt Droter  : SimpleKalmanFilter - https://github.com/denyssene/SimpleKalmanFilter
20:55:28     From Al Jones : https://drive.google.com/open?id=1nbOcpiNXdP3RHp7nlieUDrc5kAtMV30Y
20:56:41     From Matt Droter  : linorobot.org PID https://github.com/linorobot/linorobot/wiki/2.-Base-Controller#24-calibrating-pid
20:57:27     From Matt Droter  : PID tuning http://smithcsrobot.weebly.com/uploads/6/0/9/5/60954939/pid_control_document.pdf
20:58:04     From Ross V. : https://www.mathworks.com/help/control/ref/pidtune.html
September 11th, 2019



ROS-A  7:45 AM
Recording from the community meeting:  https://youtu.be/5KGQK4c0sdA

YouTube | ROS Agriculture
Community Meeting 09102019


1




Joe Speed  9:58 AM
who is using ROS 2? In testing we did of ROS 2 Eloquent Nav2 it passed 100/100 tests when run with rmw_cyclonedds. With default RMW, ROS 2 E Nav2 failed 7 tests and had 50% greater CPU and RAM  https://github.com/atolab/rmw_cyclonedds (edited) 

GitHub
atolab/rmw_cyclonedds
ROS2 RMW layer for Eclipse Cyclone DDS. Contribute to atolab/rmw_cyclonedds development by creating an account on GitHub.



6 replies
Last reply 1 year ago
View thread

September 17th, 2019



ROS-A  7:00 PM
@channel [Meeting Reminder]  ROS Agriculture community meeting starts in an hour.  Web meeting link: http://meet.ros-a.org  Meeting ID is: 143104309   Tonight we have a presentation from Jeremy Adams @jeremy on ROS2.  Learn more about what ROS2 can do.


ROS-A  9:32 PM
Notes from the community meeting:
20:15:24     From Matt Droter  : ROS2 Design - https://design.ros2.org/
20:19:10     From Matt Droter  : ROS2 Tutorials - https://index.ros.org/doc/ros2/Tutorials/
20:19:42     From Matt Droter  : Real-Time Programming in ROS 2 - https://index.ros.org/doc/ros2/Tutorials/Real-Time-Programming/
20:20:57     From Matt Droter  : ROS2 use of DDS-Security - https://github.com/ros2/sros2/blob/master/README.md
21:10:17     From Matt Droter  : Use quality-of-service settings to handle lossy networks - https://index.ros.org/doc/ros2/Tutorials/Quality-of-Service/
21:23:56     From Matt Droter  : ROS2 tutorials from The Construct - https://www.youtube.com/playlist?list=PLK0b4e05LnzYNBzqXNm9vFD9YXWp6honJ


ssohin  9:37 PM
ROSCon 2018 Talk: Hands-on ROS 2: A Walkthrough: https://vimeo.com/292693129

Vimeo | OSRF
ROSCon 2018 Madrid: Hands-on ROS 2: A Walkthrough
Mikael Arguedas (Open Robotics), Karsten Knese (Robert Bosch LLC)



In this talk we show the current state of ROS 2 features through hands-on demonstrations. We guide the developer through a set of features and functionalities of ROS 2 beginning with creating a simple “hello world” package and consecutively increasing functionality. We show how to launch multiple nodes, how lifecycle nodes can be used to bootstrap a complete system, through to how the ROS 2 security features can be utilized to secure applications. This talk is meant to highlight the newly available features and tools of ROS 2 and aims to incline developers to start working with it.

September 18th, 2019



ROS-A  10:53 AM
Recording from the community meeting:  https://youtu.be/8tA7VYSJv-A

YouTube | ROS Agriculture
Community meeting 09172019

September 20th, 2019



jeremy  5:51 AM
Here are the slides from this weeks discussion.
PDF 

C++ Meetup_ ROS2 and DDS.pdf
2 MB PDF
2 MB — Click to view




2




Mat Sadowski  6:30 AM
Very interesting presentation, thanks @jeremy! I've recently seen this article from Rover Robotics: https://blog.roverrobotics.com/navigation2-now-were-getting-somewhere/ . I didn't work with ROS2 yet and I was surprised to see that 'bring up' time could depend on DDS implementation. Do you know why is that?

Rover Robotics – Blog
ROS 2 Navigation: now we’re getting somewhere!
Here's how to use ROS 2 Navigation stack to get around and check the health of your data! My workspace has the repos linked from openrover-demo.repos, and everything else (including the Navigation2 stack) is installed on Ubuntu via apt. Which version of ROS to use? Every version of ROS 2 has its...
Sep 10th, 2019 (137 kB)
https://blog.roverrobotics.com/wp-content/uploads/2019/09/joyride-thumbnail-532x315.png

1

1



1 reply
1 year ago
View thread

September 24th, 2019



ROS-A  7:05 PM
@channel [Meeting Reminder]  ROS Agriculture community meeting starts in an hour.  Web meeting link: http://meet.ros-a.org  Meeting ID is: 143104309  Open discussion / project review tonight.


jsampson  8:02 PM
When I click on http://meet.ros-a.org I get "domain name has expired".  I'll try dir4ect through Zoom.


Allan Scherger  8:02 PM
Hi - same here....


jsampson  8:06 PM
I was able to sign in to Zoom and enter 143104309 as the meeting ID and it works...


ROS-A  8:19 PM
Domain name is fixed now.
September 25th, 2019



ROS-A  8:56 AM
Recording from the community meeting: https://youtu.be/MP367_IdgME
00:34:08    Matt Droter :    ROS Teleop https://github.com/ros-teleop
00:43:23    Matt Droter :    https://github.com/ros-teleop/teleop_tools/blob/kinetic-devel/joy_teleop/config/joy_teleop_example.yaml

YouTube | ROS Agriculture
Community Meeting 09242019


GitHub
ros-teleop
Packages especially for teleoperating ROS robots. ros-teleop has 5 repositories available. Follow their code on GitHub.


GitHub
ros-teleop/teleop_tools
A set of generic teleoperation tools for any robot. - ros-teleop/teleop_tools

September 27th, 2019



jeremy  12:14 PM
replied to a thread:
Very interesting presentation, thanks @jeremy! I've recently seen this article from Rover Robotics: https://blog.roverrobotics.com/navigation2-now-were-getting-somewhere/ . I didn't work with ROS2 yet and I was surprised to see that 'bring up' time could depend on DDS implementation. Do you know why is that?
@Joe Speed Showed me that video at packexpo this week. I’m not entirely sure but I would expect you’d need to do some profiling to tell for sure. The real question is will that impact more than just init.


Mahmoud Shoshah  9:28 PM
Peace be upon you, thanks to Allah, this is the complete version of Al Jazari's Autonomous Crop Sprayer DoDo with 120 liter tank and 5m boom. 
https://youtu.be/ea8p-ZMTkh8 (edited) 

YouTube | Aljazari الچزرى
Al Jazari's dodo 120L/5M autonomous crop sprayer


3


September 29th, 2019



Ravi Yenduri  10:30 AM
joined #general along with Tim Gulotta.
October 1st, 2019



ROS-A  7:00 PM
@channel [Meeting Reminder]  ROS Agriculture community meeting starts in an hour.  Web meeting link: http://meet.ros-a.org  Meeting ID is: 143104309  Open discussion / project review tonight.


ROS-A  9:03 PM
Notes from the community meeting:
20:46:01     From Matt Droter  : ROSCon 2017 https://roscon.ros.org/2017/
20:48:12     From Sohin Shah : ROSCon 2018 Madrid: Deterministic reversible debugging of ROS nodes with Mozilla rr: https://vimeo.com/293623186
20:48:51     From Matt Droter  : ROSBags Record data and playback - http://wiki.ros.org/rosbag
20:50:28     From jeremy : https://vimeo.com/293623186
20:50:32     From jeremy : mozilla rr
20:53:01     From Matt Droter  : ROSBag https://webviz.io/

roscon.ros.org
ROSCon 2017
The annual ROS developer conference.

Vimeo | OSRF
ROSCon 2018 Madrid: Deterministic reversible debugging of ROS nodes with Mozilla rr
Juraj Oršulić (Faculty of Electric Engineering and Computing, University of Zagreb)



In this talk we give a short introduction to Mozilla rr, a powerful C/C++ debugging tool for Linux, and show how to more effectively debug ROS nodes by republishing messages from rr recordings. Mozilla rr serves as a gdb (GNU debugger) replacement which efficiently records the execution of a process and then provides repeatable deterministic debugging of the recording, enabling a very powerful debugging experience with reverse execution.


webviz.io
Webviz
Visualizing robotics data in the browser (280 kB)
https://open-source-webviz-ui.s3-us-west-2.amazonaws.com/landing/og-image.png
October 2nd, 2019



ROS-A  9:56 AM
Recording from the community meeting:  https://youtu.be/TrL4Mw5o3F8

YouTube | ROS Agriculture
Community Meeting 10012019

October 4th, 2019



Rohan Walia  8:44 PM
I just got an old machine that I want to install Ros on. I was looking for advice on light Linux distros compatible with ROS 1. Any help would be greatly appreciated.



3 replies
Last reply 1 year ago
View thread

October 8th, 2019



ROS-A  7:00 PM
@channel [Meeting Reminder]  ROS Agriculture community meeting starts in an hour.  Web meeting link: http://meet.ros-a.org  Meeting ID is: 143104309  Open discussion / project review tonight.


ROS-A  9:49 PM
Notes from the community meeting:
00:26:38    Matt Droter :    socketcan - http://wiki.ros.org/socketcan_interface
00:27:06    Matt Droter :    Socketcan Bridge - http://wiki.ros.org/socketcan_bridge
00:29:28    Matt Droter :    https://github.com/juancamilog/canbus_interface
00:40:08    Matt Droter :    https://github.com/ros-agriculture/tractor_sim
00:50:46    Joe Speed:    Have to drop, thanks! Btw, working on Cyclone DDS connector for CANBus because of a Porsche racing team. Will share when I have something for you
00:51:35    Joe Speed:    fyi https://github.com/ros2/rmw_cyclonedds

GitHub
juancamilog/canbus_interface
ROS interface to a canbus using socketcan and python-can - juancamilog/canbus_interface


GitHub
ros-agriculture/tractor_sim
ROS Lawn Tractor simulator in docker container. Contribute to ros-agriculture/tractor_sim development by creating an account on GitHub.


GitHub
ros2/rmw_cyclonedds
ROS2 RMW layer for Eclipse Cyclone DDS. Contribute to ros2/rmw_cyclonedds development by creating an account on GitHub.

October 9th, 2019



ROS-A  8:18 AM
Recording from the community meeting:  https://youtu.be/MwIUJDVmEQo

YouTube | ROS Agriculture
Community Meeting 10082019

October 15th, 2019



ROS-A  7:01 PM
@channel [Meeting Reminder]  ROS Agriculture community meeting starts in an hour.  Web meeting link: http://meet.ros-a.org  Meeting ID is: 143104309  Open discussion / project review tonight.


Ben  10:33 PM
I'm sorry for bolting from the meeting.  Just when we were having a good discussion.  I'd love to see anything helpful to get my pointcloud imported into Gazebo as an simulation environment for path planning.  Cheers guys, Ben

1




jsampson  10:46 PM
I noticed that when I searched for this I didn't see anything obvious pop up. I think the problem you would have is that this huge number of points would bog down Gazebo. But... consider if you would take all of your collected point clouds and combine them into a single huge file. Then, since Gazebo is telling you your current x/y position and the direction you are looking, you could create a side function that will look into this huge x/y/z file from the viewpoint that Gazebo is specifiing. So you could create your own camera object that returns the point that are in view.

There are references to loading a "mesh" into Gazebo. But again I think that will put a major burden on Gazebo to have to keep track of all of this extra data.

1




2 replies
Last reply 1 year ago
View thread



ROS-A  11:03 PM
Notes from the community meeting:
20:17:17     From Sohin Shah : https://msadowski.github.io/Realsense-T265-First-Impressions/
20:34:36     From Sohin Shah : https://youtu.be/Cl5XRS78R4Y (edited) 

msadowski blog
Intel Realsense T265 tracking camera for mobile robotics - first impressions
I have used the Intel Realsense T265 tracking camera for quite a while now. This post summarizes my experience with it and provides some tips on how to use it with ROS. (289 kB)
https://msadowski.github.io/images/t265.jpg

YouTube | Beh nam
Assembling Laser scans into PCL point cloud Using Gazebo and ROS

October 16th, 2019



ROS-A  8:24 AM
Recording from the community meeting:  https://youtu.be/5_gL8tWihW8

YouTube | ROS Agriculture
Community meeting 10152019

October 22nd, 2019



ROS-A  7:00 PM
@channel [Meeting Reminder]  ROS Agriculture community meeting starts in an hour.  Web meeting link: http://meet.ros-a.org  Meeting ID is: 143104309  Open discussion / project review tonight.


Ben  8:29 PM
Sorry guys,

8:31
Poor internet connection from our 4G cell today

.  Was just commenting on how important odometry accuracy is to us.  Very few opportunities for high quality, absolute position updates from GPS and very long rows to follow so odometry is critical for the way we're trying to navigate.  Also very important for being able to geotag other collected data down the track, such as for yield mapping while harvesting.

1




ROS-A  9:05 PM
Notes from the community meeting:
20:04:55     From Matt Droter  : Assign a static USB port on Linux - https://msadowski.github.io/linux-static-port/
20:20:28     From Matt Droter  : Monitor Raspberry Pi Temp - https://medium.com/@kevalpatel2106/monitor-the-core-temperature-of-your-raspberry-pi-3ddfdf82989f
20:30:09     From Matt Droter  : ZED Mini Stereo Camera https://www.stereolabs.com/zed-mini/
20:30:44     From Matt Droter  : Intel RealSense 435i https://www.intelrealsense.com/depth-camera-d435i/
20:31:54     From Matt Droter  : NVidia Xavier https://developer.nvidia.com/embedded/jetson-agx-xavier-developer-kit
20:33:25     From Matt Droter  : Stereo Camera Slam - http://wiki.ros.org/rtabmap_ros
20:55:30     From Matt Droter  : Semantic Segmentation with SegNet and python on the Jetson Nano https://github.com/dusty-nv/jetson-inference/blob/master/docs/segnet-console-2.md

20:56:33     From Jeff Sampson : Other people seem to be having problems with USB serial on RPi: https://www.raspberrypi.org/forums/viewtopic.php?t=192112
October 23rd, 2019



ROS-A  9:31 AM
Recording from the community meeting:  https://youtu.be/FNDRvrsWLHw

YouTube | ROS Agriculture
Community Meeting 10222019

October 24th, 2019



VKuehn  9:07 AM
Hi

1 reply
1 year ago
View thread

October 29th, 2019



ROS-A  7:00 PM
@channel [Meeting Reminder]  ROS Agriculture community meeting starts in an hour.  Web meeting link: http://meet.ros-a.org  Meeting ID is: 143104309  Open discussion / project review tonight.
October 30th, 2019



ROS-A  9:59 AM
Recording from the community meeting:  https://youtu.be/q0H5oYE4ZgA

YouTube | ROS Agriculture
Community Meeting 10292019



jsampson  11:28 AM
I just found some tutorials on the Raspberry Pi shutdown with a single pushbutton. And It also points out that you can also wake it up using the same pushbutton. Which I didn't know you could do. That does (or may) conflict if you have added a real time clock module. (Which I want to do.) Although I'm thinking an in-line 100 ohm resistor will get around that... Here is the first one I found and he has a has a separate page that explains everything quite well.
https://www.youtube.com/watch?v=wVnMZ4DXDNo
https://howchoo.com/g/mwnlytk3zmm/how-to-add-a-power-button-to-your-raspberry-pi
Here is another description of doing basically the same thing.
https://www.youtube.com/watch?v=4nTuzIY0i3k
And another method using a single pushbutton but using pins 25 and 26. So it is a more generic way to experiment with.
https://www.youtube.com/watch?v=Ns0JdZrXwdk

So this gives a quick and easy way to safely shutdown your Raspberry Pi. (edited) 

YouTube | howchoo
How to Add a Power Button to Your Raspberry Pi (+ FLIRC Case Install!)


howchoo
How to Add a Power Button to Your Raspberry Pi
This guide will show you how to add a power button or switch to your Raspberry Pi that can turn your Pi on or off.
Feb 26th, 2017 (82 kB)
https://howchoo.com/media/ow/y3/yt/raspberry-pi-power-button-l.jpeg

YouTube | ETA PRIME
RetroPie Add A Power Button / Switch Raspberry Pi 1 2 3


YouTube | Luc Small
How to shutdown your Raspberry Pi at the push of a button



ROS-A  4:42 PM
Livestream of ROSCon https://roscon.ros.org/2019/livestream.html

Program schedule: https://roscon.ros.org/2019/

roscon.ros.org
ROSCon 2019
The annual ROS developer conference.

3


November 3rd, 2019



jsampson  2:33 PM
@channel FYI, we had a time change in the US last night. We set our clocks back 1 hour. I think Europe did this two weeks ago. So we are equal to them again (I think). But this may affect video meeting times depending where you live. I know it took people in New Zealand by surprise last Spring when we changed our time the other direction.


Walter Gunter

  2:44 PM
We should all go by UTC...all my projects use that...why can't we?

1



2:44
;)

2:44

November 4th, 2019



defied  12:35 PM
Hi all. My company, TerraClear has position openings for a Robotics Systems Engineer and AI and Machine Vision Software Research Engineer.

12:35
You can google us and find information and articles on Geekwire and other sites. We've had a second round of funding and a lot of interest in our first project, which is an implement designed to detect and collect rocks in fields.

2



12:36
Take a look! https://www.terraclear.com/company

terraclear.com
Company
We are farmers. We imagine, design, and build solutions that control costs, automate crop production, and free farmers to focus on the high value aspects of farm production and management.


defied  12:36 PM
If anyone is interested in applying, please let me know in a PM. We are located in Bellevue Washington and Grangeville, Idaho.

2




2 replies
Last reply 1 year ago
View thread

November 5th, 2019



ROS-A  7:00 PM
@channel [Meeting Reminder]  ROS Agriculture community meeting starts in an hour.  Web meeting link: http://meet.ros-a.org  Meeting ID is: 143104309  Open discussion / project review tonight.


Walter Gunter

  9:10 PM
ok...

9:10
for deploying docvker

9:10
is it expecting to be on ubuntu?

9:11
what about running a docker on the raspi? or what ithe current state/expectation of how to use ROS on the raspi?


jeremy  9:17 PM
I’d use docker everywhere except embedded real-time. It’s the best way to managed dependencies without having to change for every build or run time scenario you want to try. It definitely works on a raspberry pi.


Walter Gunter

  9:18 PM
for my scenario, i need ROS Core running on a laptop, and i want it to interface with a ros node on the raspi that is connected to a little rover - with control/command coming from a java app on the laptop


jeremy  9:19 PM
Do you know about ros_master_uri and ros_ip?


Walter Gunter

  9:20 PM
i do not


jeremy  9:21 PM
After you source the setup.bash type env|grep ROS.

9:22
On the laptop leave the ROS master URI alone. On the pi set it to http://ip_of_the_laptop:11311


Walter Gunter

  9:23 PM
ah...got ya


jeremy  9:24 PM
For both add a new environment variable called ROS_IP and set it to the IP address your using on that machine to connect to the other machine

9:25
For example...

9:26
Laptop 10.10.10.200
Raspberry pi 10.10.10.100

Set the ROS_IP on the laptop to 10.10.10.200 and the pi to 10.10.10.100.


Walter Gunter

  9:27 PM
k...trying to set it up now - installing docker and i have to download the docker image...

9:27
then setup the pi


jeremy  9:28 PM
Oh. On docker?

9:28
That’s a little different.

9:28
You have to rub the docker with some special options so that they’ll talk.


Walter Gunter

  9:28 PM
ha..better, worse, just different


jeremy  9:29 PM
Not worse. Just adds some complexity to run between machines.


Walter Gunter

  9:29 PM
so, laptop will have docker container running this ros-ag setup

9:30
the pi, wouldn't mind running docker if there is one, if not, i can go straight


jeremy  9:32 PM
Docker run has three options you’ll want to use. Set host and add-host option to the same name. Set the net option to “host”. This should treat the container like the host os.


Walter Gunter

  9:35 PM
ok...i'll use it

9:37
thought it would be easyu to start with ros-industrial vm...
had to add the guest additions to copy and paste...
guess I could just work in linux guest os fully ... HA!

9:38
so, initial setup and transceivers are the bane of our existence?

9:42
HAHA!! got the initial docker Quick Start from the tractor-sim

1




jeremy  9:43 PM
I should do a docker tutorial sometime. I’ll have to find the time.

2




Walter Gunter

  9:44 PM
yeah, like what does it mean to :
Choose your favorite Ubuntu version with tags


jeremy  9:44 PM
docker pull ubuntu:18.04


Walter Gunter

  9:45 PM
ah...k... so, in the quick start, why does it suggest running the docker image that has 16.04... then download the 18.04?  is that normal, or am i confusing myself?

HTML5 VNC interface to access Ubuntu 16.04 LXDE desktop environment.


jeremy  9:46 PM
Do you have a linky?


Walter Gunter

  9:47 PM
https://github.com/ros-agriculture/tractor_sim

GitHub
ros-agriculture/tractor_sim
ROS Lawn Tractor simulator in docker container. Contribute to ros-agriculture/tractor_sim development by creating an account on GitHub.



Ravi Yenduri  9:51 PM
HTML5 VNC interface to access Ubuntu 16.04 LXDE desktop environment.
looks like missed a change over the years during which the README has been updated.

9:51
I would stick with Ubuntu 18.04


jeremy  9:54 PM
Assuming 18.04 has the dependencies he needs, yes.


Walter Gunter

  9:54 PM
so, i need to run the docker as indicated on the github quick start (and it is 18.04), or I will need to launch a terminal window from the vnc viewwer or browser and install ubuntu...

9:55
a little confused (seems like that movie that things keep folding in on itself) HAHA!

9:55
cuz i am running the docker  as suggested, then accessing it by 127.0.0.1:6080...

9:55
and then... next?


jeremy  9:55 PM
Looking at the dockerfile it looks a little overly complex but I’m not sure of Matt’s intent.

1 reply
1 year ago
View thread



Walter Gunter

  10:00 PM
am i missing where it has the tractorsim dockerfile?

10:00
cuz i just tried to run it and it said that it doeesn't exist...
November 6th, 2019



rje1974

  7:25 AM
Good morning.. I'm not sure what you are tryng to accomplish but for running the image, You have to execute de command in bash ./start.sh after that the docker conteiner is load and them you have to execute roslaunch lawn_tractor_sim lawn_tractor_sim.launch in the docker container bash.. That will load the rviz.. Is that what you are asking..?


Walter Gunter

  7:37 AM
Yeah.. basically how do I make the setup in tractor_sim run


Walter Gunter

  8:08 AM
ok


Walter Gunter

  8:24 AM
woohoo @rje1974 guided me to use the docker instructions from the lawn tractor pages
https://github.com/ros-agriculture/ros_lawn_tractor

GitHub
ros-agriculture/ros_lawn_tractor
Software for self driving lawn tractor. Contribute to ros-agriculture/ros_lawn_tractor development by creating an account on GitHub.



Walter Gunter

  9:26 AM
yeah, got it running (if i even know what that means... )  - of course, I do, but following the instructions is a little confusing....


Walter Gunter

  3:49 PM
okay...got the docker installed, and it's running...
i started another terminal using the container name, but still can't figure out how to get the roslaunch to work...


Walter Gunter

  6:21 PM
@ROS-A can we start a help channel

6:21
#help


droter  7:05 PM
@Walter Gunter Here is a tutorial on how to use the docker container.  https://www.youtube.com/watch?reload=9&v=TrL4Mw5o3F8&feature=youtu.be

YouTube | ROS Agriculture
Community Meeting 10012019


1

1




Walter Gunter

  7:41 PM
I watched it... Must have missed something... Going back in coach


Walter Gunter

  8:47 PM
Hahaha...click the button Walter


Walter Gunter

  9:10 PM
woohoo@!!!
image.png 






Walter Gunter

  9:15 PM
this thing is almost walter proof  (not NZ Walter) (edited) 

9:18
Thanks to @rje1974 and @ROS-A gettin' er dun!

2




jeremy  10:17 PM
VNC is pretty heavyweight to show graphical interfaces. X windows servers are a lot lighter weight. You can use X windows with docker (http://wiki.ros.org/docker/Tutorials/GUI). I recommend pulling from osrf/ros dockerhub as opposed to just ros since the osrf/ros as desktop full installs of ROS.


docker pull osrf/ros:melodic-desktop-full-bionic
November 7th, 2019



ROS-A  11:19 AM
Recording from the community meeting:  https://youtu.be/Xr0XDVY8wpU

YouTube | ROS Agriculture
Community Meeting 11052019



jsampson  1:09 PM
As to the question of which CAN transceiver I use, I use this one: https://www.ebay.com/itm/5Pcs-SN65HVD230-Can-Bus-Transceiver-Communication-Module-US-Stock-t/132715080742
I have successfully used these on Nvidia TX2, Teensy 3.2 and the STM32F4-discovery board.
Note: these say 3.3V. If you are going to use it on a 5V CPU you may need something different. Or maybe this chip will work and they just labeled the board as 3.3V. Microchip makes one that is for 5V.

eBay
5Pcs SN65HVD230 Can Bus Transceiver Communication Module US Stock w
5Pcs SN65HVD230 Can Bus Communication Module Transceiver Ic New.


2


November 12th, 2019



ROS-A  7:00 PM
@channel [Meeting Reminder]  ROS Agriculture community meeting starts in an hour.  Web meeting link: http://meet.ros-a.org  Meeting ID is: 143104309  Open discussion / project review tonight.
November 13th, 2019



Jeremy Adams OCI  10:20 AM
I'm officially in here twice. My new day job allows me more ability to participate and learn what all parts of the ROS and robotics community needs. Great to be involved even more!

1




ROS-A  3:48 PM
Notes from the community meeting:
18:49:08	From Walter Gunter : https://docs.microsoft.com/en-us/azure/kinect-dk/hardware-specification
18:49:51	From Walter Gunter : OV12A10 12MP CMOS
18:51:14	From Walter Gunter : hahaha
18:53:08	From Matt Droter  : https://ignitionrobotics.org/home
18:54:09	From Walter Gunter : exactly...it's just old habits...and comfort....  wasted effort
18:55:04	From Walter Gunter : have y'all checked out the NVIDIA Isaac SDK and simulation environment.... I recall it not being ROS ready yet...
18:55:45	From AllanScherger : as we get to reinforcement learning there will be more simulation
18:56:04	From AllanScherger : can't do the massive parallelism in the real world.
18:59:33	From Walter Gunter : 485 isn't addressable right?
19:03:31	From Walter Gunter : robots!!!

docs.microsoft.com
Azure Kinect DK hardware specification
Understand the components, specifications, and capabilities of the Azure Kinect DK.


ignitionrobotics.org
Ignition Robotics
Simulation Driven Robotics. Iterate quickly on design concepts and control strategies with Ignition Robotics rich suite of tools, libraries, and cloud services.

1



3:49
Recording  from the community meeting:  https://youtu.be/lwIojINeERY

YouTube | ROS Agriculture
Community Meeting 11122019

November 15th, 2019



Mat Sadowski  1:30 AM
https://arxiv.org/pdf/1911.03098.pdf < I found this paper quite interesting, especially the bits about navigation in crop rows

3


November 19th, 2019



Walter Gunter

  11:09 AM
ubiquity pi image for the pi 4 - anyone have any luck getting this flashed

11:09
i flashed it, but having some issues getting it to boot, so gonna flash again to make sure I did it right...

11:10
using this image 2019-06-19-ubiquity-xenial-lxde-raspberry-pi.img


jsampson  11:39 AM
I didn't know that Ubiquity has updated to Pi 4. Did you find something that says it will work?


Walter Gunter

  11:41 AM
ah...good point.. this image is not for pi 4

11:41
they are still working on it

11:41
k

11:41
tks!


jsampson  11:42 AM
I haven't found any ROS for Raspberry Pi 4. Other than compiling the whole thing from source...


Walter Gunter

  11:43 AM
yeah...don't need that right now, just a quick image so i can try to interface with this little robot (edited) 


Walter Gunter

  12:56 PM
very cool - put it on a pi3 b v1.2 - and it boots up as an AP...


Walter Gunter

  4:47 PM
@ROS-A can we have a quick discussion on the call tonight, on the interface between ros on the pi on the robot and ros on the laptop?
i bet there's an image somewhere to make it easier (edited) 

1



1 reply
1 year ago
View thread



ROS-A  7:00 PM
@channel [Meeting Reminder]  ROS Agriculture community meeting starts in an hour.  Web meeting link: http://meet.ros-a.org  Meeting ID is: 143104309  Open discussion / project review / ROS Networking tonight.


Walter Gunter

  8:02 PM
20191119_190231.jpg 






droter  9:11 PM
Notes from the community meeting:
18:04:36	From Matt Droter  : ROS Networking http://wiki.ros.org/ROS/NetworkSetup
18:33:42	From Matt Droter  : ROS Topic Publish - http://wiki.ros.org/rostopic#rostopic_pub


Walter Gunter

  10:51 PM
There is no docker0 bridge on Windows
Because of the way networking is implemented in Docker Desktop for Windows, you cannot see a docker0 interface on the host. This interface is actually within the virtual machine.


2 replies
Last reply 1 year ago
View thread

November 21st, 2019



ROS-A  11:47 AM
Recording from the community meeting:  https://youtu.be/X7BjnEFq6M0

YouTube | ROS Agriculture
Community Meeting 11192019

November 25th, 2019



Walter Gunter

  12:19 PM
what is a good suggestion when WIFi isn't an option?


jsampson  12:22 PM
What are you trying to do that WiFi is not an option?


Walter Gunter

  12:23 PM
wifi either spotty or not allowed


jeremy  12:24 PM
Cell data?


Walter Gunter

  12:25 PM
cell not an option either

12:25
this will be indoors and isolated-ish

12:25
zigbee?

12:25
am i limiting the system if i don't use wifi?


jeremy  12:26 PM
Spotty WiFi isn’t necessarily a problem in robotics.

12:27
And if it’s spotty WiFi, another protocol is equally likely to have a problem


Walter Gunter

  12:30 PM
well, maybe - spotty wifi is mostly due to bad site surveys and not enough AP's...or too much traffic and too much latency...
understood on the robots can work in spotty wifi, that is true and will ultimately be okay... But for trying to understand any limitations and looking into alternatives...

12:30
zigbee just needs two endpoints - 1 on the laptop, and 1 on the robot

12:31
wifi needs AP, laptop antenna and pi antenna


jeremy  12:31 PM
The RF is going to be the limiting factor to zig bee and WiFi.

1




Walter Gunter

  12:32 PM
sometimes the technology isn't the issue, it's organizational limitations or security requirements (or approvals)

12:32
ha

12:32
which is my case for this setup - i have some of those i am trying to work with... and look at additional options


jsampson  12:34 PM
You don't have to have an AP for WiFi. You can set your RPi to be an AP and connect directly to with the laptop. And you may or may not need extra antennas.

1




Walter Gunter

  12:34 PM
ah yeah - you are right

12:34
i am doing that right now with the ubiquity image on the pi

12:35
probably okay for at least 50 feet right?  with no obstacles...

12:35
pfft

12:35
dont need nothing special;

12:35
BOM list decreased

12:35
k
December 3rd, 2019



ROS-A  7:00 PM
@channel [Meeting Reminder] ROS Agriculture community meeting starts in an hour. Web meeting link: http://meet.ros-a.org Meeting ID is: 143104309 Open discussion / project review tonight.


ROS-A  9:03 PM
Notes from the community meeting:
18:29:58	From Matt Droter  : Octave - https://www.gnu.org/software/octave/
18:30:19	From Matt Droter  : Matplotlib - https://matplotlib.org/
18:31:41	From Matt Droter  : Jupyter Notbooks and ROS - https://github.com/RoboStack/jupyter-ros
18:50:04	From Matt Droter  : Roll compensation - Inclinometer https://www.mouser.ca/TE-Connectivity/Sensors/Motion-Position-Sensors/Inclinometers/DOG2-MEMS-Series/_/N-ccfn7?P=1yro7l2Z1yzs6ii

gnu.org
GNU Octave
GNU Octave is a programming language for scientific computing.


GitHub
RoboStack/jupyter-ros
Jupyter widget helpers for ROS, the Robot Operating System - RoboStack/jupyter-ros

December 4th, 2019



ROS-A  11:23 AM
Recording from the community meeting:  https://youtu.be/3Bhh6gy4Bs0

YouTube | ROS Agriculture
Community Meeting 12032019

December 10th, 2019



ROS-A  7:00 PM
@channel [Meeting Reminder] ROS Agriculture community meeting starts in an hour. Web meeting link: http://meet.ros-a.org Meeting ID is: 143104309 Open discussion / project review tonight.


Walter Gunter

  7:30 PM
gonna miss it...working on my ros2 setup - should be easy right


2

1



1 reply
1 year ago
View thread

December 11th, 2019



ROS-A  3:51 PM
Notes from the community meeting:
00:37:10	Jeff Sampson:	https://www.phidgets.com/?tier=3&catid=10&pcid=8&prodid=1158
00:37:50	Jeff Sampson:	https://www.phidgets.com/?tier=3&catid=10&pcid=8&prodid=1025
00:39:26	Jeff Sampson:	http://wiki.ros.org/phidgets_imu
00:40:02	Jeff Sampson:	https://github.com/droter/em7180_imu
00:49:19	Jeff Sampson:	Ross's No-Till, Tillage and forage presentation

Phidgets Inc
PhidgetSpatial Precision 3/3/3 High Resolution - 1044_1B at Phidgets
This spatial board has a 3-axis accelerometer, gyroscope and compass with high resolution readings at low magnitudes.

Phidgets Inc
PhidgetSpatial 3/3/3 Basic - 1042_0B at Phidgets
This spatial board has a 3-axis accelerometer, gyroscope and compass and connects to your computer via USB.

GitHub
droter/em7180_imu
ROS IMU driver package for the Ultimate Sensor Fusion Solution - LSM6DSM + LIS2MD MPU9250 EM7180 Sensor Hub IMU - droter/em7180_imu



ROS-A  4:21 PM
Recording from the community meeting:  https://youtu.be/n3DUq3x5eEs

YouTube | ROS Agriculture
Community Meeting 12102019

December 16th, 2019



jsampson  1:11 PM
Survey:   [this was asked in #projects, but it only has 50 subscribers (out of ~300 total)]

Do you have uBlox F9P GNSS receivers?
Are they Ardusimple, UBlox eval, Drotek, Sparkfun, other?
Are you running RTK? Non RTK?
If RTK? Are you using your own base station or CORS NTRIP correction data?
Are you using two receivers to get static heading?
Are you using the ROS F9P driver in our ROS Agriculture github? Or other driver?

https://github.com/ros-agriculture/ublox_f9p
https://github.com/ros-agriculture/ntrip_ros

To start it off, I have 1 Ardusimple simpleRTK2B rev 1.0 and a 1.1. The 1.1 has an extra output pin and the USB connectors are more likely to stay attached. For RTK I use Minnesota DOT CORS correction data (either with a Verizon cell modem hotspot or a laptop using RTKLIB str2str tool and Swiftnav radio transceivers.) I also added a second receiver to get moving-baseline static heading (mainly as an experiment). I am using the ROSAg F9P ROS driver and the ROSAg NTRIP ROS driver (or no NTRIP ROS driver if I am using the laptop and Swiftnav radios).

GitHub
ros-agriculture/ublox_f9p
ROS driver for ublox ZED-F9P receiver. Contribute to ros-agriculture/ublox_f9p development by creating an account on GitHub.


GitHub
ros-agriculture/ntrip_ros
NTRIP client, imports RTCM streams to ROS. Contribute to ros-agriculture/ntrip_ros development by creating an account on GitHub.


1 reply
1 year ago
View thread



jsampson  1:12 PM
I should have also asked... Do you have it working successfully?

1 reply
1 year ago
View thread

December 17th, 2019



Chouaib  12:53 AM
Do you have uBlox F9P GNSS receivers?
No



Are they Ardusimple, UBlox eval, Drotek, Sparkfun, other?
I dont get the question, but if it related to the previous one, then No




Are you running RTK? Non RTK?
RTK




If RTK? Are you using your own base station or CORS NTRIP correction data?
Own base station (One fixed, and one mobile, depending on where we conduct experiments)



Are you using two receivers to get static heading?
I am using one receiver, and the bearing between two readings (when moving) to estimate the heading of the vehicle.




Are you using the ROS F9P driver in our ROS Agriculture github? Or other driver?
No


jsampson  11:02 AM
Sorry for the confusion.

To clarify, the question "Do you have uBlox F9P GNSS receivers?" is asking if people are using this module:
https://www.u-blox.com/en/product/zed-f9p-module

And the question "Are they Ardusimple, UBlox eval, Drotek, Sparkfun, other?" is asking if it is packaged in one of these products:
https://www.ardusimple.com/store/
https://www.u-blox.com/en/product/c099-f9p-application-board
https://store.drotek.com/rtk-zed-f9p-gnss
https://www.sparkfun.com/products/15136
Other: https://www.gnss.store/gnss-gps-modules/99-ublox-zed-f9p-rtk-gnss-receiver-board-with-sma-base-or-rover.html
...

I asked this to get an idea of who is running what...


2 replies
Last reply 1 year ago
View thread



ROS-A  7:00 PM
@channel [Meeting Reminder] ROS Agriculture community meeting starts in an hour. Web meeting link: http://meet.ros-a.org Meeting ID is: 143104309 Open discussion / project review tonight.


ROS-A  9:32 PM
Notes from the community meeting:
18:12:36	From Walter : https://github.com/EvanKrall/rvr_ros
18:14:55	From Matt Droter  : This tutorial will help you install Python3 with ROS1 https://www.miguelalonsojr.com/blog/robotics/ros/python3/2019/08/20/ros-melodic-python-3-build.html
18:16:33	From Matt Droter  : Your first robot, part 1: A beginner's guide to ROS and Ubuntu Core https://kyrofa.com/posts/your-first-robot-a-beginner-s-guide-to-ros-and-ubuntu-core-1-5
18:25:23	From Jeff Sampson : Video that had Joe Speed and Rover Robotics: https://youtu.be/ZhmcZRKVe4s
18:28:56	From Matt Droter  : Allan's Blender for robotic arm demo
18:30:31	From Matt Droter  : Open source 3D creation.  https://www.blender.org
18:31:37	From Matt Droter  : Easy-to-use robotics manipulation platform - https://moveit.ros.org/
December 18th, 2019



Walter Gunter

  7:11 AM
alright - so i take it back - definitely took a lot longer than 20 minutes - it took 20 minutes just to get the initial default portion setup, and then you have to build all the packages - and yes, ran out of resources...

7:11
ended up doiing a swap increase to complete the build

7:12
and now, i am fully compiled ros_kinetic on a raspberry pi, AND i can communicate over serial to the RVR... BUT, i need to create the node that will do the communication over serial .   The driver I found seems like it is missing something - it isn't fully using catkin_make yet, and the libraries aren't included as it would be in that situation - more to follow

1




ROS-A  12:40 PM
Recording from the community meeting:  https://youtu.be/4ECGYCjLVMI

YouTube | ROS Agriculture
Community Meeting 12182019



Walter Gunter

  3:00 PM
Compiled kinetic on the Raspberry Pi 3 B LIKE A BOSS!!   AND I can communicate to the RVR platform....Now to create some nodes and topics and such....


Walter Gunter

  3:07 PM
And no...I was wrong...It took waaaaay longer than 20 minutes @jsampson  hahaha

December 20th, 2019



Allan Scherger  9:20 AM
@droter  I'm curious if we're meeting the next two weeks given the holidays?


droter  10:50 AM
@Allan Scherger Good point. Yes, looks like the next two meetings fall on holidays.  So no community meeting the next two weeks.
December 24th, 2019



ROS-A  7:00 PM
@channel [Meeting Notice] No community meeting today.  Enjoy the holiday.

1


December 31st, 2019



ROS-A  7:00 PM
@channel [Meeting Notice] No community meeting today.  Happy New Year!


1

1




Walter Gunter

  7:28 PM
Happy new year my peeps!!! May 2020 bring us lots of autonomous awesomeness!!!  ROBOTS!! (edited) 

6

2


Wednesday, January 1st



Ben  3:08 PM
Happy New Year!


🥳. Now back to struggling with computers

. Going to ease into the year sitting on a tractor for a few days. It’s rather therapeutic at times!

1


Tuesday, January 7th



ROS-A  7:00 PM
@channel [Meeting Reminder] ROS Agriculture community meeting starts in an hour. Web meeting link: http://meet.ros-a.org Meeting ID is: 143104309 Open discussion / project review tonight.


ROS-A  9:02 PM
Notes from the community meeting:
18:46:10	From Matt Droter  : ROS Lawn Tractor simulator - https://github.com/ros-agriculture/tractor_sim/wiki
18:46:43	From Matt Droter  : roslaunch - http://wiki.ros.org/roslaunch

GitHub
ros-agriculture/tractor_sim
ROS Lawn Tractor simulator in docker container. Contribute to ros-agriculture/tractor_sim development by creating an account on GitHub.

Wednesday, January 8th



ROS-A  9:03 AM
Recording from the community meeting:  https://youtu.be/-JQ77rXgAoc (edited) 

YouTube | ROS Agriculture
Community Meeting 01072020



Pedro Machado  9:11 AM
Can I suggest using next time?http://www.linuxandubuntu.com/home/terminator-a-linux-terminal-emulator-with-multiple-terminals-in-one-window

LinuxAndUbuntu
Terminator A Linux Terminal Emulator With Multiple Terminals In One Window - LinuxAndUbuntu
Each Linux distribution has a default terminal emulator for interacting with the system through commands. But the default terminal app might not be perfect for you. There are so many terminal apps that will provide you more functionalities to perform more tasks simultaneously to sky-rocket speed of your work. Such useful...
Jul 23rd, 2016 (50 kB)
https://i0.wp.com/www.linuxandubuntu.com/wp-content/uploads/2017/02/terminator-linux-terminal.jpg?fit=640%2C359

1



9:12
this way it will much easier to have everything in the same window

9:16
also, consider using moveit https://moveit.ros.org/ for planning the path using the kinematic solver

moveit.ros.org
MoveIt Motion Planning Framework
Incorporating the latest advances in motion planning, manipulation, 3D perception, kinematics, control and navigation.

9:19
Another suggestion is using blender for creating 3D objects and export them to gazzebo http://answers.gazebosim.org/question/23398/exporting-model-and-textures-from-blender/ and then visualise on RVIZ

9:19
I hope it helps
Thursday, January 9th



ROS-A  12:13 PM
If you are interested in participating in a ROS-A Europe community meeting please fill in the time that works best for you https://doodle.com/poll/natbkpvwwuingkx6

doodle.com
Doodle: First ROS-A Europe Meeting (Rescheduled)
I would like to invite you to our first ROS Agriculture Europe Meeting. Please fill in the doodle to choose available time slots and one preferred topic between navigation and perception by January 10th, 2020. You could fill in the topic with your name, i.e. Ting-Chia Chiang (topic preference: Navigation) . Thank you! Tentative agenda of the call: 1. Introduction of participants 2. Short overview of current ROS-A given by Matt Droter (Founder) 3. One topic to discuss Goal: to identify the main problem in agricultural robotics and to talk about what service ROS-A Europe can provide to make the problem easier or even solve the problem. 4. Ideas for ROS-A Europe community building Goal: to thin… Show more (7 kB)
https://doodle.com/graphics/static/facebookSharingThumbnail.png


3 replies
Last reply 11 months ago
View thread

Saturday, January 11th



Taylor Alexander  11:53 AM
Howdy folks. I am new here. I am a robotics engineer with two years of professional ROS experience now working on a solar powered farming robot that will be open source.

11:55
Image from iOS 





4




Walter Gunter

  12:03 PM
Nice!!


Pedro Machado  12:03 PM
Welcome @Taylor Alexander (edited) 


Taylor Alexander  12:31 PM


12:31
Anyone here live in the SF Bay Area?


Pedro Machado  12:31 PM
UK here


Taylor Alexander  12:31 PM
Cool

12:32
Pedro what got you interested in ag robots?


Walter Gunter

  12:52 PM
SLC!!!  Robots Rule!!  Programming them builds character!!


Taylor Alexander  1:01 PM
Hah yah


Pedro Machado  1:26 PM
@Taylor Alexander where can I find more details about your project?

1:26
I am very curious

1:26
publications, videos, etc...


Taylor Alexander  1:29 PM
Nothing published yet.


Pedro Machado  1:29 PM
previous publications?

1:30
you can find my publications here https://www.researchgate.net/profile/Pedro_Machado10


Taylor Alexander  1:33 PM
Awesome, I opened a tab and I will look more at that later.

1:35
Here’s a link to my website and a post about one of my other robots.

1:35
https://reboot.love/t/new-cameras-on-rover/277

reboot.love
New cameras on Rover!
Hey fam I am really excited to share the latest with Rover. I’m a little behind on my youtube releases so the next video won’t mention this yet, but I got new cameras for Rover! This is the camera system: https://www.e-consystems.com/nvidia-cameras/jetson-agx-xavier-cameras/four-synchronized-4k-cameras.asp#module-features It’s four 4k cameras with hardware synchronized shutters and the whole system can stream simultaneously at 4k 30fps for each camera! I’m actually going to be able to incorpo...
Dec 11th, 2019

Sunday, January 12th



Javier Epeloa  8:03 AM
Hello Taylor, amazing robot! Nowaday i working in a very similar robot!

8:03
WhatsApp Image 2020-01-09 at 12.56.18.jpeg 





8:03
im use e-bike wheels

8:05
WhatsApp Image 2020-01-10 at 10.01.13.jpeg 





8:05
this is the CAD file


Taylor Alexander  12:10 PM
Oooh lovely! Are you using RTK GPS? We got RTK working with two $75 GPS receivers and a couple of raspberry pis.

12:10
Well, we chose to use two receivers on the robot so it’s three GPS receivers total.


jsampson  6:58 PM
Javier posted posted some videos earlier:

6:58
https://rosagriculture.slack.com/archives/C67AH8UE8/p1576252944000100

Javier Epeloa
Testing e-bikes wheels with ros integration. I obtain the odometry from the hall sensors of the wheels.
2 files 

Test_1.mp4
11 MB MPEG 4 Video
Click to view details

Test_2.mp4
14 MB MPEG 4 Video
Click to view details


Posted in #random | Dec 13th, 2019 | View message


jsampson  7:12 PM
I see that one of these robots (that appear to be twins) looks like it is runnung the "fat" bike tires. (Maybe both are) How well do these work in a farm field? I assume they work great on smooth packed soil. But how well do they work on rough or plowed soil?


Taylor Alexander  7:12 PM
Yah. Ours uses extra fat mountain bike tires.

7:13
I haven’t tried them on a lot of varied terrain yet, but I’d expect them to work well.


jsampson  7:32 PM
Has anyone determined how much solar power it takes to run a vehicle for a typical day in a farm field? I realize you could measure average current usage in various conditions (like smooth ground, plowed gound, in the grass). Then assuming a solar panel will give you 25% to 100% power depending on time of day and cloud conditions you could specify a panel. But I just wondered if anyone has documented that.


Taylor Alexander  7:32 PM
I’m going to be running some power tests in the next couple of months. But no data yet.
Tuesday, January 14th



ROS-A  5:15 AM
replied to a thread:
If you are interested in participating in a ROS-A Europe community meeting please fill in the time that works best for you https://doodle.com/poll/natbkpvwwuingkx6
Hi @Chouaib, the ROS-A Europe meeting link:  https://meet.tudelft.nl/t.ting-chia/QV6JSJ85 (edited) 
View newer replies


Mat Sadowski  6:04 AM
@ROS-A Any chance that in the future ROS-A Europe meetings we can use some client that actually works on Linux? Couldn't join now because of that




4 replies
Last reply 11 months ago
View thread



Javier Epeloa  6:23 AM
i'm don't tested the tires in a farm yet. But here in Argentina there is another robot that using the e-bike wheels and works great. I'm using 4 x350watts wheels (the size is 20'), and 2x350W solar panel. The wheels can activate if the robot needs more power to move.  in a normal terrain i only use 2 tires to move the robot. The weight of the robot is around 140kg


Allan Scherger  6:44 PM
We used this last week on the AWS gpu instance you visualize rviz via TurboVNC: https://virtualgl.org/vgldoc/2_0/


ROS-A  7:00 PM
@channel [Meeting Reminder] ROS Agriculture community meeting starts in an hour. Web meeting link: http://meet.ros-a.org Meeting ID is: 143104309 Open discussion / project review tonight.


Taylor Alexander  7:41 PM
How long is a meeting typically?


2 replies
Last reply 11 months ago
View thread

Wednesday, January 15th



Ferran Roure  8:51 AM
Hi! I'm Ferran Roure, from Eurecat Tech Center in Barcelona. I'm looking for a specific piece of harware for one of our projects. I need a camera module that should be able to take photos automatically, with georeference and orientation information. Is there some comercial solution for this? Thannnks!



3 replies
Last reply 11 months ago
View thread

Tuesday, January 21st



ROS-A  7:00 PM
@channel [Meeting Reminder] ROS Agriculture community meeting starts in an hour. Web meeting link: http://meet.ros-a.org Meeting ID is: 143104309
@Taylor Alexander will be presenting on his solar powered farming robot.


Taylor Alexander  7:00 PM
Yep!

1



7:00
I don’t know if my connection will support screen sharing, but I don’t have much to share visually.

7:01
This is the robot.

7:01
Image from iOS 






Walter Gunter

  7:01 PM
What kind of controller?


Taylor Alexander  7:02 PM
Raspberry pi


Walter Gunter

  7:02 PM
Cool beans (edited) 

7:02
I might have some NAV questions

7:02
For the fall tonight


Taylor Alexander  7:03 PM
I am also making another ground vehicle which might be of interest.
Image from iOS 





1




Walter Gunter

  7:03 PM
Ha...Nice!!


Taylor Alexander  7:03 PM
It’s almost a meter long (people tell me they can’t tell scale)


ROS-A  9:02 PM
Notes from the community meeting:
18:11:27	From Matt Droter  : ODrive motor controller - https://odriverobotics.com/
18:14:30	From Matt Droter  : Delta Robot - https://en.wikipedia.org/wiki/Delta_robot
18:16:05	From Matt Droter  : GPS Ublox M8T - https://www.u-blox.com/en/product/neolea-m8t-series
18:17:57	From Matt Droter  : ZeroMQ - https://zeromq.org/
18:19:18	From Matt Droter  : Python Pipes - https://docs.python.org/2/library/pipes.html
18:19:47	From jeff : RTKLIB open source RTK source: http://www.rtklib.com/
18:20:14	From Matt Droter  : Redis is an open source (BSD licensed), in-memory data structure store - https://redis.io/
18:42:55	From Matt Droter  : Rover Robot - https://reboot.love/
18:44:39	From Matt Droter  : Rover's Big Day Out - https://youtu.be/ToGT3KokPZA
18:46:26	From Matt Droter  : Cameras - https://www.e-consystems.com/
18:49:30	From Matt Droter  : Onshape CAD - https://www.onshape.com/

1


Wednesday, January 22nd




Walter Gunter

  2:46 AM
trying to use the simple_navigation.launch on ubiquity ros pi image (disabled the fiducial and only using move_simple), but need to figure out the tf i bet...
and then setup the odometry message? but didn't see it in the move_basic nav topics list


Pedro Machado  4:51 AM
image.png 





4:51
https://www.vf2020.com/

4:54
image.png 






ROS-A  9:04 AM
Recording from the community meeting:  https://youtu.be/W1Ygy1M7e_I

YouTube | ROS Agriculture
Community Meeting 01212020



Walter Gunter

  4:28 PM
hey hey - who is the nav genius up in here?  for move_basic/move_base?

4:28
https://wiki.ros.org/move_basic
Thursday, January 23rd



Sul  9:27 AM
Hello everyone, my name is sultan. I am mechatronics engineer working at agrotech company where I build smart systems for automation in agriculture. Pleasure to meet you all. Let me know what you guys are upto.


5 replies
Last reply 11 months ago
View thread



Sul  9:50 AM
replied to a thread:
Hello everyone, my name is sultan. I am mechatronics engineer working at agrotech company where I build smart systems for automation in agriculture. Pleasure to meet you all. Let me know what you guys are upto.
How do you implement the hardware side of the projects? Have done a lot of programming but don't know much about ROS for now. Normally I do mechanical design, electronics and Arduino/python programming.
View newer replies


seebq  1:09 PM
More updates on our boustrophedon (ox-cart) planner for ROS: https://github.com/Greenzie/boustrophedon_planner big update we pushed that can plan out a coverage plan with good turns for non-holonomic (cannot strafe) robots.  Let us know if you’re using it, happy to help contribute.

GitHub
Greenzie/boustrophedon_planner
Coverage path planner. Contribute to Greenzie/boustrophedon_planner development by creating an account on GitHub.


2




2 replies
Last reply 11 months ago
View thread



ROS-A  3:30 PM
ROS-Industrial Conference.  Highlights of ROS in Agriculture Domain - https://youtu.be/S-TfjMSXbM4

YouTube | ROS-I Consortium
05 - Highlights of ROS in Agricultural Domain, Andreas Linz, HS Osnabrück

Friday, January 24th



Javier Epeloa  7:39 AM
3 files 

robot_with_panels.jpeg
76 kB JPEG
76 kB — Click to view

robot_hardware_configuration.mp4
15 MB MPEG 4 Video
Click to view details

robot_first_test.mp4
2 MB MPEG 4 Video
Click to view details





18 replies
Last reply 11 months ago
View thread



Javier Epeloa  7:40 AM
The first test that i'm doing over the robot using e-bike geared wheels

7:42
MPEG 4 Video 

ros_twist.mp4
11 MB MPEG 4 Video
Click to view details




2

1



7:42
here the movement of the wheels using twist commands

7:42
i can read the odometry too


Mat Sadowski  1:05 PM
https://www.wevolver.com/article/our.top.tips.for.conducting.robotics.field.research < Some good tips on field testing robots right here (spoiling the next Weekly Robotics issue)

wevolver.com
Our Top Tips For Conducting Robotics Field Research
Timothy Barfoot, an autonomous space robotics researcher and associate professor at the University of Toronto, put together an excellent presentation on lessons learned from conducting field research in remote locations. (1 MB)
https://wevolver-project-images.s3.amazonaws.com/0.rmbu005w2ljClearpath-in-the-Field-2-1080x675.png

4


Tuesday, January 28th



ROS-A  7:00 PM
@channel [Meeting Reminder] ROS Agriculture community meeting starts in an hour. Web meeting link: http://meet.ros-a.org Meeting ID is: 143104309 Open discussion / project review tonight.


ROS-A  9:04 PM
18:05:53	From Matt Droter  : Teensy https://www.pjrc.com/store/teensy40.html
18:07:54	From Matt Droter  : LinoRobot https://github.com/linorobot/linorobot/wiki
18:15:01	From Matt Droter  : https://kyrofa.com/posts/your-first-robot-a-beginner-s-guide-to-ros-and-ubuntu-core-1-5
Your first robot - https://www.youtube.com/watch?v=KidVVqbsIHI
 http://camjam.me/edukit
18:15:23	From Matt Droter  : ROS class on edX https://online-learning.tudelft.nl/courses/hello-real-world-with-ros-robot-operating-systems/
18:16:35	From Matt Droter  : Waffle https://www.roscomponents.com/en/mobile-robots/215-turtlebot-3-waffle.html
18:17:35	From Matt Droter  : ROS Online Course
:   https://www.youtube.com/playlist?list=PLRG6WP3c31_U7TFGduEIJWVtkOw6AJjFf
18:32:11	From Matt Droter  : URDF Tutorials - http://wiki.ros.org/urdf/Tutorials
18:36:13	From Matt Droter  : Visual Studio Code and URDF https://youtu.be/HOVs7vylcC8
18:38:56	From Matt Droter  : VS Code ROS Extension - https://marketplace.visualstudio.com/items?itemName=ms-iot.vscode-ros&ssr=false#overview
Wednesday, January 29th



ROS-A  10:24 AM
Recording from the community meeting:  https://youtu.be/3ExE45FK4I0

YouTube | ROS Agriculture
Community Meeting 01282020

Saturday, February 1st



Allan Scherger  6:32 PM
http://emanual.robotis.com/docs/en/platform/turtlebot3/machine_learning/#machine-learning

emanual.robotis.com
ROBOTIS e-Manual
e-Manual wiki
Monday, February 3rd



Chouaib  1:46 AM
To add to the reading list i guess:

AgROS: A Robot Operating System Based Emulation Tool for Agricultural Robotics

https://www.mdpi.com/2073-4395/9/7/403

MDPI
AgROS: A Robot Operating System Based Emulation Tool for Agricultural Robotics
This research aims to develop a farm management emulation tool that enables agrifood producers to effectively introduce advanced digital technologies, like intelligent and autonomous unmanned ground vehicles (UGVs), in real-world field operations. To that end, we first provide a critical taxonomy of studies investigating agricultural robotic systems with regard to: (i) the analysis approach, i.e., simulation, emulation, real-world implementation; (ii) farming operations; and (iii) the farming type. Our analysis demonstrates that simulation and emulation modelling have been extensively applied to study advanced agricultural machinery while the majority of the extant research efforts focuses o… Show more


1




2 replies
Last reply 11 months ago
View thread

Tuesday, February 4th



ROS-A  7:00 PM
@channel [Meeting Reminder] ROS Agriculture community meeting starts in an hour. Web meeting link: http://meet.ros-a.org Meeting ID is: 143104309 Open discussion / project review tonight.


ROS-A  9:40 PM
Notes from the community meeting:
00:19:53	Matt Droter :	Build your own robot - https://linorobot.org/
00:21:29	Matt Droter :	Autoware https://www.autoware.ai/
00:21:54	Matt Droter :	Autoware Github - https://github.com/autowarefoundation/autoware
00:26:29	Matt Droter :	ROSlibpy - https://roslibpy.readthedocs.io/en/latest/
00:29:16	Matt Droter :	Machine Learning -  http://emanual.robotis.com/docs/en/platform/turtlebot3/machine_learning/#machine-learning
00:30:11	Matt Droter :	Free 6 week long ROS class on edX https://online-learning.tudelft.nl/courses/hello-real-world-with-ros-robot-operating-systems/
00:34:17	Matt Droter :	Real time object detection - https://youtu.be/bcM5AQSAzUY
00:40:32	Matt Droter :	heatmap http://wiki.ros.org/heatmap
00:43:04	Matt Droter :	Global planner - https://github.com/karlkurzer/path_planner
00:47:28	Matt Droter :	http://wiki.ros.org/diff_drive_controller
00:58:29	Jeremy:	http://wiki.ros.org/differential_drive
01:07:51	Matt Droter :	Four wheel drive - https://github.com/linorobot/linorobot/wiki/2.-Base-Controller#4wd-and-mecanum-drive-wiring (edited) 
Wednesday, February 5th



ROS-A  10:08 AM
Recording from the community meeting:  https://youtu.be/BcoNgxl6OJ8

YouTube | ROS Agriculture
Community Meeting 02042020

Tuesday, February 11th



Earl B Pancoast III  8:02 AM
Hello my name is Earl, I farm 100 acres plus a full time job. I also build and fight robots on the pro and hobby level. I have experience with fab and rc controllers but am trying to learn ros and pi so I can build a robot scare crow to run deer out of my fields. If anyone is near the south new jersey area and wants to work together or trade fab for ros help let me know. Meanwhile I’m working my way threw the content here trying to pick up some knowledge.
2 files 







1

1



3 replies
Last reply 10 months ago
View thread



ROS-A  7:00 PM
@channel [Meeting Reminder] ROS Agriculture community meeting starts in an hour. Web meeting link: http://meet.ros-a.org Meeting ID is: 143104309 Open discussion / project review tonight.
Wednesday, February 12th



ROS-A  10:57 AM
Recording from the community meeting:  https://youtu.be/q9ML3dsouFc

YouTube | ROS Agriculture
Community Meeting 02122020


10:59
ROSCon will happen November 15th - November 16th, 2020 (Workshops on November 14th)
Join us in New Orleans, Louisiana!  https://roscon.ros.org/2020/

roscon.ros.org
ROSCon 2020
The annual ROS developer conference.

1


Saturday, February 15th



Javier Epeloa  4:20 PM
Hello guys. I'm wrote an article about the integration of e-bike  wheels with ROS. This is the link: https://medium.com/@javiereduardoepeloa/controlling-e-bike-wheels-with-ros-1e58bc4d688f

Medium
Controlling e-bike wheels with ROS
The e-bike wheels are a good option if you think in build a robot. The e-bikes comes with a controllers that can move the wheels applying…
Reading time
5 min read
Feb 15th (465 kB)
https://miro.medium.com/max/818/1*4HbN5tm6NSYO0l7ds2EWeA.png

6

2


Tuesday, February 18th



ROS-A  7:00 PM
@channel [Meeting Reminder] ROS Agriculture community meeting starts in an hour. Web meeting link: http://meet.ros-a.org Meeting ID is: 143104309
ROS Joy Node / Open discussion / project review tonight.


Farmer Dave  8:03 PM
I have been using wheel chair motors 2 power theFarmHand but I don't like the chain and they don't have enough power for. I have been using an RC remote to control to theFarmHand. But that motor controller is for brushed DC motors.

I just ordered 2 high torque low speed wheelbarrow hub motors for theFarmHand tractor. It will probably be a month or so before they arrive. 
Looking at the schematic here it shows that you only using five of the wires there's like a dozen wires coming out of that motor control or what are you doing with the rest?

If you have not seen theFarmHand 
check out https://imgtagram.com/tag/thefarmhandtractor

imgtagram.com
Find, view and download by tag #thefarmhandtractor at Imgtagram
Find, view and download by tag #thefarmhandtractor from Instagram at Imgtagram Web Viewer and Downloader



4 replies
Last reply 10 months ago
View thread



ROS-A  9:03 PM
Notes from the community meeting:
18:11:43	From Al Jones : BLDC ESC https://hackaday.com/2019/05/15/an-open-source-esc-for-brushless-motors/
18:18:26	From Matt Droter : https://github.com/ros-agriculture/tractor_teleop
18:19:09	From Al Jones : Simple instructions to go from keyboard and then joystick: https://docs.google.com/document/d/1un5deVGoVcbbRDhKxb8c5Mpfy7TV4Hy-uoIYPlSGNQA/edit
18:19:28	From Matt Droter : http://wiki.ros.org/joy/Tutorials/ConfiguringALinuxJoystick
18:41:06	From Allan : Thanks for the links!
18:51:10	From Matt Droter : str2str RTKLib http://www.rtklib.com/prog/manual_2.4.2.pdf
18:58:12	From Matt Droter : IMU https://www.tindie.com/products/onehorse/ultimate-sensor-fusion-solution-lsm6dsm-lis2md/
Wednesday, February 19th



Pedro Machado  4:14 AM
Dear all we have now a new Special Interest Group (SIG) working on Agriculture datasets #sig_datasets. Everyone interested in contributing is welcome.

1 reply
10 months ago
View thread



ROS-A  11:42 AM
Recording from the community meeting:  https://youtu.be/oB4BQ_iBrAM

YouTube | ROS Agriculture
Community Meeting 02182020



vinny  12:19 PM
Hi all, There is a Request for Proposal for a project with the US Army Research Center right now, involving autonomous vehicles at Ft. Carson.
If anyone's day job is agricultural robotics, there is a runway/ airfield maintenance use case they are asking for: https://www.us-ignite.org/news/us-ignite-issues-rfp-for-autonomous-vehicle-research-testbed-service-vehicle-pilot/

US Ignite
US Ignite Issues RFP for Autonomous Vehicle Research Testbed: Service Vehicle Pilot – US Ignite
US Ignite is seeking proposals from technology partners to deploy, operate and maintain autonomous vehicles (“AV”) to help serve the needs of U.S. Army Installation at Fort Carson, near the city of Colorado Springs, Colorado. The objective of this request for proposal is to complete an Autonomous Service Vehicle Pilot (“the Pilot”) as part of …

1 reply
10 months ago
View thread



jsampson  1:44 PM
Two comments on the meeting video.

I kept saying the original Swiftnav receiver was single band only. I may be wrong about that. I didn't check...

The other thing I noticed was my microphone audio would fade up and down. Somewhere (either the Linux settings or the Zoom settings) there is a setting that says automatically adjust audio level. I may try turning that off to see if it helps.
Thursday, February 20th



Ting-Chia (Karen) Chiang  8:38 AM
Hi all,

I am Ting-Chia Chiang, from TU Delft in the Netherlands. As part of ROS-A (Europe) community, we would like to request a category be created for ROS-Agriculture on ROS discourse. We believe it is an ideal and efficient way to increase the growth and visibility of ROS-A. 

@Gijs van der Hoorn - 3ME has already written a proposal on ROS discourse. In order to get the category created, we would need as many people posting a comment stating you are/want to be part of this community and would also like to see this category as we can get.

Here is the link to the proposal: https://discourse.ros.org/t/new-category-for-ros-agriculture/12864
Thank you! (edited) 

ROS Discourse
New category for ROS-Agriculture
With this post I would like to request a category be created for ROS-Agriculture (ROS-A). Similarly to #autoware, #carma and #ros-industrial, the ROS-A community would like to join other ROS users here on ROS Discourse as we feel this is an ideal way to foster interaction and cross-community pollination (


). ROS-A has traditionally been using Slack for casual conversation, “face to face” chats and impromptu discussions about the software we use, Github for design ...
Reading time
1 mins

Likes
19

Feb 19th


2




Javier Epeloa  2:59 PM
GBOT 2.0 ready!
4 files 











4




Pedro Machado  3:56 PM
Looks great. How heavy it is?


Javier Epeloa  6:46 PM
Hello pedro. 130kg
Friday, February 21st



Mat Sadowski  4:14 AM
Looks like we've did it! https://discourse.ros.org/c/ros-agriculture/63

ROS Discourse
ROS-Agriculture
Welcome to the ROS-Agriculture Discourse category! This is the place for ROS-A discussions, announcements and interaction with ROS (1 and 2) users in agriculture wherever they are. Any and all topics related to the use of ROS in agriculture are welcome here (including navigation and localisation in open fields, vinyards and orchards, identification and localisation of crops and plants, manipulation, closed-loop control of drones for crop-dusting and many more).


5

2


Tuesday, February 25th



ROS-A  7:00 PM
@channel [Meeting Reminder] ROS Agriculture community meeting starts in an hour. Web meeting link: http://meet.ros-a.org Meeting ID is: 143104309 Open discussion / project review tonight.


ROS-A  9:07 PM
Notes from the community meeting:
18:11:38	From Matt Droter : https://kyrofa.com/posts/your-first-robot-a-beginner-s-guide-to-ros-and-ubuntu-core-1-5
Your first robot - https://www.youtube.com/watch?v=KidVVqbsIHI
http://camjam.me/edukit
18:22:51	From Matt Droter : ROS Smach - http://wiki.ros.org/smach
18:24:45	From Al Jones : https://rosagriculture.slack.com/archives/CBQDL2GFP/p1581098048048900?thread_ts=1580604247.019800&cid=CBQDL2GFP
18:30:05	From Matt Droter : https://thepihut.com/collections/raspberry-pi-gaming/products/raspberry-pi-compatible-wireless-gamepad-controller?variant=38135423121
18:37:57	From Al Jones : asy install of ROS....https://github.com/linorobot/linorobot/wiki/1.-Getting-Started
18:44:00	From Al Jones : alt gamepad: https://www.wish.com/product/5da43aed2f54605b52f40005?hide_login_modal=true-WFyQebiITyiG8AGeKUtHFfkk0tfj9rKHQBRCwEfhyeYsnDJZnnIHW-AaArExEALw_wcB
19:03:38	From Allan : https://www.phidgets.com/?tier=3&catid=103&pcid=83&prodid=434
19:04:27	From Allan : https://www.phidgets.com/?tier=3&catid=103&pcid=83&prodid=1010

1 reply
10 months ago
View thread

Wednesday, February 26th



ROS-A  9:35 AM
Recording from the community meeting: https://youtu.be/UdRbmlHo7yg

YouTube | ROS Agriculture
Community Meeting 02252020



John Lee  9:55 AM
The Edu kit Matt recommended is not available anymore?

1



1 reply
10 months ago
View thread



John Lee  10:20 AM
Hi, all, I am considering a wireless controller for the camjam robot edukit (currently out of stock) need your expert opinion. So what's the difference between the $6.99 Al showed us last night vs the below cheaper one
https://www.banggood.com/Bakeey-Wireless-Bluetooth-3_0-Gamepad-Joystick-Game-ControllerHolderReceiver-for-Phone-Tablet-p-1351083.html?gmcCountry=US&currency=USD&createTmp=1&utm_source=googleshopping&utm_medium=cpc_bgs&utm_content=frank&utm_campaign=ssc-us-all-0627&gclid=CjwKCAiAy9jyBRA6EiwAeclQhDVz4QDFnOaC02S16DCLwBcSNujxyxYHIFGcwZNX0meLmuyrlvElDBoCd8YQAvD_BwE&ID=46277&cur_warehouse=CN 
And I have one 3DR solo remote controller in house, Not sure it will do the same job?
https://www.amazon.com/Robotics-Controller-Solo-Quadcopter-AT11A/dp/B01MYTHZDA

www.banggood.com
Bakeey Wireless bluetooth 3.0 Gamepad Joystick Game Controller+Holder+Receiver for Phone Tablet Smart Devices & Accessories from Mobile Phones & Accessories on banggood.com
Online Shopping at Banggood.com！ (21 kB)
https://imgaz1.staticbg.com/thumb/view/oaupload/banggood/images/33/FB/bef47bea-c003-4876-928b-9773f7302c43.jpg

1 reply
10 months ago
View thread

Thursday, February 27th



Joe Speed  4:52 AM
you all look at Rover Robotics? I love those folks. $5k ROS/ROS2 IP67 waterproof rover, 100kg payload, 13kmh (8mph), 4-5 hour operation, drop tested from 2 stories high (titanium axels), available in 2wd, 4wd, caterpillar tracks w flippers (self-righting, climbs stairs). Is used in a poultry farm for teleops, hosed down between barns. https://roverrobotics.com And they have new $1.5k Rover Zero version that is almost as sturdy, carries almost as much, goes almost as far. https://github.com/roverrobotics  https://www.youtube.com/watch?v=dJJOIg33p00 (edited) 

roverrobotics.com
Rover Robotics
We sell affordable, industrial-grade robots that are ROS enabled. Perfect for research application or for industrial use, their modular design allows you to easily add the sensors and the computer of your choice. Our robots rugged design is a product of its use by the police and military.

1

1




3 replies
Last reply 10 months ago
View thread



Mat Sadowski  5:49 AM
Hi! Is anyone aware of any ROS friendly GPS visualization tools?

1




4 replies
Last reply 10 months ago
View thread



Javier Epeloa  4:49 PM
First test on field
MPEG 4 Video 

test_1.mp4
5 MB MPEG 4 Video
Click to view details





4 replies
Last reply 10 months ago
View thread



Javier Epeloa  4:49 PM
steering
MPEG 4 Video 

test_2.mp4
8 MB MPEG 4 Video
Click to view details




2

2



4:49
i'm use a ps3 joystick and teleop node

4:49
with ros

4:51
the robot can move at 2km/h without problem with only two of the four wheel over grass (edited) 
Friday, February 28th



Chouaib  1:40 AM
@Javier Epeloa are you logging the power consumption?


Javier Epeloa  5:27 AM
Hi, yes. When the robot is moving about 400W. If i use the four wheels about of 900W. There is a peak when robot start but i can't measure


Javier Epeloa  5:27 AM
i have two panels of 360W


4 replies
Last reply 10 months ago
View thread

Tuesday, March 3rd



ROS-A  7:00 PM
@channel [Meeting Reminder] ROS Agriculture community meeting starts in an hour. Web meeting link: http://meet.ros-a.org Meeting ID is: 143104309 Open discussion / project review tonight.


Joe Speed  7:03 PM
onstage now at TechCrunch Robotis UC Berkeley
2 files 







1

1




ROS-A  9:02 PM
Notes from the community meeting:
18:35:47	From Vinny Ruia : University of Florida GPS/IMU Fusion Board: [https://sylphase.com/technology.html]
18:43:02	From Vinny Ruia : University of Florida Design Paper for RobotX, an interesting read: [https://robonation.org/app/uploads/sites/2/2019/09/UFlorida_RX18_Paper.pdf]
18:47:13	From Matt Droter : ROS for beginners, an easy to follow set of short videos on the http://wiki.ros.org/ROS/Tutorials/ is by Shawn Chen on YouTube: https://www.youtube.com/watch?v=ehtUb55Rmmg&list=PLk51HrKSBQ8-jTgD0qgRp1vmQeVSJ5SQC&index=1
18:48:33	From Matt Droter : ROS install script https://github.com/linorobot/rosme

YouTube | Shawn Chen
ROS kinetic tutorial #01 Introduction and preparation


GitHub
linorobot/rosme
ROS Installation file. Contribute to linorobot/rosme development by creating an account on GitHub.

Wednesday, March 4th



ROS-A  10:55 AM
Recording from the community meeting:  https://youtu.be/2wWV2jQtivQ

YouTube | ROS Agriculture
Community meeting 03032020

Thursday, March 5th



JelliclesFarm

  11:39 PM
Hey all. Thoughts: https://www.bloomberg.com/news/features/2020-03-05/farmers-fight-john-deere-over-who-gets-to-fix-an-800-000-tractor ?

Bloomberg.com
Farmers Fight John Deere Over Who Gets to Fix an $800,000 Tractor
The right-to-repair movement has come to the heartland, where some farmers are demanding access to the software that runs their equipment. (155 kB)
https://assets.bwbx.io/images/users/iqjWHBFdfxIU/ica.xFI6YMmY/v0/1200x675.jpg

11:39
“One tweak could cascade throughout an entire software system and lead to unintended consequences,” says Julian Sanchez, Deere’s director of precision agriculture strategy and business development. In a fast-moving vehicle weighing as much as 20 tons, he says, that could mean carnage. It doesn’t take much imagination to envision a coding mistake by a hacker, or even a well-intended farmer or mechanic, that sends a 500-horsepower combine careening into a farmhouse or through a clutch of workers eating lunch in the fields.[..]
Friday, March 6th



defied  10:53 AM
If they are leasing the tractors, that's one thing. But if the farmers own it, there should be sufficient training available to run a farmer through what it takes to repair. Hell, if they did that, the farmers would probably use their services anyways (if it's not structural or mechanical work).


Allan Scherger  11:26 AM
Ubuntu (Linux) vs...
Monday, March 9th



Al Jones  1:22 PM
Maybe it has been said before, but I thought it was interesting.  https://www.usda.gov/media/press-releases/2020/02/20/secretary-perdue-announces-new-innovation-initiative-usda

usda.gov
Secretary Perdue Announces New Innovation Initiative for USDA
(Washington, D.C, February 20, 2020) – U.S. (182 kB)
https://www.usda.gov/sites/default/files/usda-press-release-twitter-final.jpg

2




Taylor Alexander  3:06 PM
I noticed when I google for “ros agriculture” the website (rosagriculture.org) is the 7th search result (and it’s a blog post, not the main page). I wanted to share it with someone and almost couldn’t find it. I initially searched using duck duck go and it’s not even on the first page there.


ROS-A  3:15 PM
Thanks Taylor, We are looking to move the website over to this format https://www.mkdocs.org/ or https://github.com/jekyll/jekyll  Is there anyone in the community that would like to contribute in this project?

mkdocs.org
MkDocs
Project documentation with Markdown.

GitHub
jekyll/jekyll

Jekyll is a blog-aware static site generator in Ruby - jekyll/jekyll


1




2 replies
Last reply 9 months ago
View thread



Allan Scherger  7:25 PM
On an earlier ROS-A weekly call I mentioned that I'm using dynamixel servos. Here is github ROS code for working with the dynamixel arms. https://github.com/Interbotix/interbotix_ros_arms/tree/melodic

GitHub
Interbotix/interbotix_ros_arms
ROS packages for the InterbotiX X-series family of robotic arms and turrets - Interbotix/interbotix_ros_arms

Tuesday, March 10th



Marc Hanheide (Lincoln)  10:15 AM
Thanks to @Pedro Machado for adding me. I'm a Prof in Intelligent Robotics and Interactive System at L-CAS at University of Lincoln. We have a number of ROS-driven agri-robotics projects, and have a quite sizable ROS distribution (kinetic/melodic) of released packages running our robots. The platforms mostly used is SAGA's Thorvald (https://lcas.github.io/Thorvald/), for which a fully integrated working Gazebo simulation is readily available. Our projects are in fruit picking, crop care, yield prediction, and more. We have datasets (#sig_datasets) of crops and plants for picking, weeding, etc. We are part of the "Lincoln Agri-Robotics", UK's centre of excellence in agricultural robotics: https://lar.blogs.lincoln.ac.uk/about/ (website still early days)


jsampson  6:01 PM
For anyone not in USA. We had a daylight savings time last weekend. So the weekly meeting will start in 2 hours from now (2 hours from the time stamp on this message, assuming it automatically corrects). And @ROS-A will also send out a reminder in 1 hour.


ROS-A  7:00 PM
@channel [Meeting Reminder] ROS Agriculture community meeting starts in an hour. Web meeting link: http://meet.ros-a.org Meeting ID is: 143104309 Open discussion / project review tonight.

1




ROS-A  9:00 PM
Notes from the community meeting:
18:08:51	From Matt Droter : Came across this package to power on/off usb hubs https://github.com/mvp/uhubctl
18:14:47	From Matt Droter : http://wiki.ros.org/roslaunch/Tutorials/Roslaunch%20Nodes%20in%20Valgrind%20or%20GDB
18:28:50	From Matt Droter : https://github.com/CamJam-EduKit/EduKit3/
18:29:27	From Matt Droter : https://shop.4tronix.co.uk/collections/motor-controllers/products/4tronix-picocon-motor-robot-controller-for-raspberry-pi-kit
18:30:40	From Matt Droter : https://shop.4tronix.co.uk/collections/robot-kits/products/pizazz-2wd-acrylic-chassis-motors
18:45:02	From Allan : https://github.com/dfki-ric/phobos
18:45:26	From Allan : https://github.com/Interbotix/interbotix_ros_arms/tree/melodic
18:51:13	From Matt Droter : Steerbot car-like http://wiki.ros.org/steer_bot_hardware_gazebo
18:52:18	From Matt Droter : Odometry http://wiki.ros.org/navigation/Tutorials/RobotSetup/Odom


2 replies
Last reply 9 months ago
View thread

Wednesday, March 11th



ROS-A  2:49 PM
Recording from the community meeting:  https://youtu.be/Njj-GihSF1Y

YouTube | ROS Agriculture
Community Meeting 03102020


1

1

2


Tuesday, March 17th



Pedro Machado  5:54 PM
We need experts from different domains (Engineering, Biologists, Medics, Designers/Architects) for joining the Open Ventilator project. Let's help to save lives https://join.slack.com/t/open-ventilator/shared_invite/zt-cq0c2o4x-gXJLb0sZ4dVTUPt3oZy61Q

2

2




ROS-A  7:00 PM
@channel [Meeting Reminder] ROS Agriculture community meeting starts in an hour. Web meeting link: http://meet.ros-a.org Meeting ID is: 143104309 Open discussion / project review tonight.


Bob Hassett  7:44 PM
replied to a thread:
Notes from the community meeting:…
Can you describe the material?


jsampson  7:48 PM
Uh, what material are you referring to?


Bob Hassett  7:58 PM
The notice of an on line class in “robotics”

8:00
I can’t find the notice now.


Bob Hassett  8:31 PM
I found the notice
Image from iOS 






ROS-A  9:01 PM
Notes from the community meeting:
18:35:29	From Doug Thorpe : https://www.phidgets.com/?tier=3&catid=10&pcid=8&prodid=1031
PhidgetGPS
Main chip: SKYTRAQ Venus638LPx-L 1124-KY
Also: CY7C64215-28PVXC  1007  A 05   4370
18:41:28	From Doug Thorpe : 4 proportional valves running Kyler's loader and steering on his Yanmar tractor via Matt at http://www.progressivepower.net/v-nachi-proportional-control-valves.htm
18:42:16	From Matt Droter : F9P GPS https://www.ardusimple.com/simplertk2b-sbc/
18:44:53	From Doug Thorpe : DO3 subplates
https://www.surpluscenter.com/Hydraulics/Hydraulic-Adapters-Fittings/Subplates/

Phidgets Inc
PhidgetGPS - 1040_0B at Phidgets
Measure global position, velocity and heading with the Phidget GPS. Best case accuracy of 2.5m CEP.

progressivepower.net
Nachi hydraulic Proportional Control Valves model EPR, ER, EGB, ES, ESD, EOG, EOF, EDA and EDC
info on Nachi proportional hydraulic control valves including models EPR, ER, EGB, ES, ESD, EOG, EOF, EDA and EDC from Indiana Nachi distributor

ArduSimple
simpleRTK2B-SBC multiband RTK Single Board Computer with u-blox ZED-F9P- ArduSimple
simpleRTK2B-SBC is customizable multiband RTK Single Board Computer based on u-blox ZED-F9P with centimeter level accuracy. (746 kB)
https://www.ardusimple.com/wp-content/uploads/2020/01/SBC.png

surpluscenter.com
Subplates | Hydraulic Adapters & Fittings | Hydraulics | www.surpluscenter.com
Subplates,Hydraulic Adapters & Fittings,Hydraulics, 1 STATION D03 SUBPLATE Brand new, machined aluminum subplate. One station parallel circuit


jsampson  9:16 PM
Well that Ardusimple simpleRTK2B-SBC is NOT what I'm running. I'm running a pair of the original boards: https://www.ardusimple.com/simplertk2b/

ArduSimple
simpleRTK2B multiband RTK application board with u-blox ZED-F9P- ArduSimple
simpleRTK2B is a multiband RTK application board based on u-blox ZED-F9P with centimeter level accuracy and Arduino, STM32 and Ardupilot-Pixhawk support (748 kB)
https://www.ardusimple.com/wp-content/uploads/2019/05/simpleRTK2Btop.png


Allan Scherger  9:18 PM
Is there a way I can do this without using an arduino?


Taylor Alexander  9:19 PM
RTK? It can be done with a couple of $75 GPS receivers and a couple raspberry pis.


Allan Scherger  9:20 PM
what do you recommend if I want to go straight into my ubuntu laptop? or into a windows laptop?

9:20
(ie and then into ROS)


Taylor Alexander  9:21 PM
You can leave out one of the raspberry pis and use any computer.

9:22
The issue with the solution I recommend is the learning curve in setup. I’m using it effectively. Using a software library called rtklib. But it took some time to learn.

1



9:22
Cheap tho.


Allan Scherger  9:22 PM
do you have a link to the $75 GPS receivers you are using?


jsampson  9:26 PM
To comment to both of these (original) questions. I don't use an Arduino with my Ardusimple boards. That is just the form factor. I just plug in a single USB cable to one (or two) boards. That gives me power, corrections to the board, and position data back out.

I also have the uBlox M8T ($75) boards. They are single frequency and I had to use RTLlib to create the RTK fix. I could not get a "professional" result using those. I prefer the new multiband receivers. They lock on quicker and hold a fix better.

2



1 reply
9 months ago
View thread



Taylor Alexander  9:33 PM
Here’s the boards I’m using:

1



9:33
https://www.gnss.store/gnss-gps-modules/45-ublox-neo-m8t-time-raw-receiver-board-with-sma-rtk-ready.html?search_query=M8t&results=15

Eltehs GNSS OEM Store
NEO-M8T TIME & RAW receiver board with SMA (RTK ready) - Eltehs GNSS OEM Store
NEO-M8T GPS, GLONASS, Galileo, BeiDou, QZSS and SBAS RAW and timing receiver EVAL module USB, I2C, UART with SMA antenna connectors. RTK ready.


9:34
I agree with jsampson. They are single frequency and getting a fix is possible with a wide unobstructed view of the sky, but it took me some time to get it working. Dual frequency receivers are said to be easier to use.


jsampson  10:03 PM
Yes, those are the same M8T receivers I have. Except I bought them from the same company when they were called csgshop.com (with absolutley zero support available). I fought with those for years using RTKlib. One of my final results I got better results with the M8T than with a SwiftNav Multi multiband receiver. (I think the SwiftNav had version 1.5.14 firmware) That is when I got the F9P and I never looked back. I have come to the conclusion that if you buy the version that does the RTK calculations (instead of using RTKlib software) that you will get better results. I.e., M8P vs. M8T. Or the F9P vs. F9T. You can get RTKlib to give good results, but you are going to waste months (or years) of your life tweaking parameters. But I like the new generation that gives a lock in a few seconds (instead of waiting minutes) and the new stuff is far less touchy. And I assume more accurate.

1

1




Taylor Alexander  11:54 PM
Yep. We hired the developer of RTKLIB to advise us on parameter tweaks and the like. My boss wanted to use the absolute lowest cost hardware. It’s working for us, but it definitely seemed finicky!

1


Wednesday, March 18th



Taylor Alexander  12:04 AM
And I’ve imagined RTKLIB is kind of not worth it compared to the devices that do onboard calculation. I mean the library has its uses, but I don’t totally recommend others go that route.


Ben  4:24 AM
I’ve recently upgraded from m8p to F9P x 2 on my rover.  Still trying to get the correct output from the pair to ardurover so I get position and the relposned heading output.  I will say though they are a huge improvement.  The dual band really seems to help.  Still testing but early results are great.

Made a change to Cartographer and a Velodyne VLP-16 lidar as well.  Lots of integration to do but the early Cartographer output was very promising.  Got the same results in the orchard with the Lidar, gps and IMU as I got with just the Lidar and IMU.

2020-03-11-15-52-17_cart.bag_xray_xy_all_color 





2




2 replies
Last reply 9 months ago
View thread



ROS-A  9:27 AM
Recording from the community meeting:  https://youtu.be/Ryb5tJCtQhc

YouTube | ROS Agriculture
Community Meeting 03172020


2


Monday, March 23rd



Chouaib  3:38 AM
Hello guys, in case you missed the info, NVIDIA is holding an online conference, free of charge, tomorrow March 24th. Here is the link https://www.nvidia.com/en-us/gtc/session-catalog/?search=&ncid=em-targ-75630

NVIDIA
Conference Schedule of Sessions, Talks, and Events at NVIDIA GTC 2020
Schedule of conference sessions and hands-on labs. Reception, hang-outs, dinner, and party details. (439 kB)
https://www.nvidia.com/content/dam/en-zz/Solutions/gtc/social/GTC-session-catalog-1200x630.jpg
Tuesday, March 24th



ROS-A  7:00 PM
@channel [Meeting Reminder] ROS Agriculture community meeting starts in an hour. Web meeting link: http://meet.ros-a.org Meeting ID is: 143104309 Open discussion / move_base_flex review for the lawn tractor sim.


ROS-A  9:04 PM
Notes from the community meeting:
18:04:33	From Matt Droter : Move Base Flex (MBF) is a backwards-compatible replacement for move_base.  http://wiki.ros.org/move_base_flex
18:12:36	From Matt Droter : Create complex robot behaviors http://wiki.ros.org/flexbe
18:34:09	From Matt Droter : https://shop.4tronix.co.uk/collections/motor-controllers/products/4tronix-picocon-motor-robot-controller-for-raspberry-pi-kit
https://shop.4tronix.co.uk/collections/robot-kits/products/pizazz-2wd-acrylic-chassis-motors

4tronix
4tronix PicoCon Motor Robot Controller for Raspberry Pi - KIT
PicoCon - "No-Frills" Motor Controller Kit for Raspberry Pi Really simple to solder, only 8 components to be soldered PicoCon is a basic motor controller for your Raspberry Pi based mobile robot This board uses a dual H-Bridge chip controlled directly from the GPIO pins on your Raspberry Pi Dual H-Bridge driver to driv


4tronix
Pizazz 2WD Acrylic Chassis & Motors
Basic 2WD Acrylic Chassis & Motors Simple 2mm transparent acrylic plate with plenty of holes and mounting hardware to attach your favourite controller(s) and sensors. This great-value kit Includes: Acrylic chassis 210 x 150mm with lots of holes for mounting 2 motors 2 wheels Front caster wheel 4-cell AA battery hol

Wednesday, March 25th



Mat Sadowski  2:02 AM
I see you've talked about flexbe! Is anyone using it? I used BehaviourTree.CPP in one of the projects and I highly recommend it: https://github.com/BehaviorTree/BehaviorTree.CPP . This package is also used in Navigation 2, so it might be a good investment to learn it

GitHub
BehaviorTree/BehaviorTree.CPP
Behavior Trees Library in C++. Batteries included. - BehaviorTree/BehaviorTree.CPP


1



1 reply
9 months ago
View thread



ROS-A  12:14 PM
Recording from the community meeting:  https://youtu.be/NC4xNg-yGGc

YouTube | ROS Agriculture
Community meeting 03242020

Tuesday, March 31st



ROS-A  7:00 PM
@channel [Meeting Reminder] ROS Agriculture community meeting starts in an hour. Web meeting link: http://meet.ros-a.org Meeting ID is: 143104309 Open discussion / project review tonight.  GPS localization.


ROS-A  9:07 PM
Notes from the community meeting:
18:07:05	From Doug Thorpe : https://www.amazon.com/Wizard-Prophet-Remarkable-Scientists-Tomorrows/dp/0307961699
18:19:06	From Matt Droter : Hydraulic control with Servo https://youtu.be/7GK9KPS7eFI
18:50:31	From Doug Thorpe : https://www.nordicsemi.com/Products/Low-power-short-range-wireless/Direction-finding Bluetooth 5.1 position location using radio signal phase variations from 3 different antennas...
19:00:15	From Doug Thorpe : Half a kilometer Bluetooth 5.1 beacon: https://minewtech.en.alibaba.com/product/62083032773-804632877/High_precision_Bluetooth_5_1_beacon_with_nRF52811_chipset_for_location_and_indoor_position.html
19:04:47	From Vinny : 4km is the recommended range https://gis.stackexchange.com/questions/195248/how-much-error-should-occur-when-using-wgs84-to-ecef-coordinates

YouTube | ROS Agriculture
CommunityMeeting 07242018


nordicsemi.com
Zigbee - Nordic Semiconductor
a complete loT solution — from mesh network to the universal language that allows smart objects to work together (165 kB)
https://www.nordicsemi.com/-/media/Images/OpenGraph/screencapture-nordicsemi-Products-Low-power-short-range-wireless-Zigbee-2019-02-06-11_12_41_result.png

Geographic Information Systems Stack Exchange
How much error should occur when using WGS84 to ECEF coordinates?
The method is not recommended for distances larger than 4km. I am getting reasonable accuracy in terms of the east and north bearings, but for the up direction I am getting error upwards of 1km for



Doug  9:36 PM
Extremely hard to get concrete numbers for positioning accuracy and range for Bluetooth 5.1, especially since the specification is so new and there isn't much in the way of hardware out in the real world yet.
However, here is a September 2019 empircal study (maybe the first?):
https://arxiv.org/pdf/1909.08063.pdf  called "Dead on Arrival: An Empirical Study of the Bluetooth 5.1 Positioning System" that would seem to indicate that real-world implementations may not meet the specification's expectations.  From the results: ") the error is below 85 cm for more than 95% of the positions. However, this is far from meeting the centimetre level accuracy expected by IoT applications, since the absolute positioning error is <10 cm only in 15% of cases."
image.png 




Wednesday, April 1st



ROS-A  9:18 AM
Recording from the community meeting:  https://youtu.be/kHBzMp5E-lU

YouTube | ROS Agriculture
Community Meeting 03312020

Thursday, April 2nd



Wilco Bonestroo  10:15 AM
Hi, are the community meetings every week on Wednesday?


jsampson  11:37 AM
The community meetings are Tuesday at 9:00 PM Eastern time.  (6:00 PM Pacific time). You will have to convert to your time zone.

Or, if you look at the meeting notice on Tuesday, March 31st it says the meeting starts in one hour. Take the time that showed up on your system and add one hour.

2 replies
Last reply 9 months ago
View thread



jsampson  11:44 AM
The lawn tractor meetings are Friday morning at 12:00 PM Eastern time (9:00 AM Pacific). Those are usually not announced. But use the same meeting link as the general meeting. And both meetings are archived here: https://www.youtube.com/channel/UCnr6AObsHnHSGPge0HVlBpA/playlists

Or go here to view the community meetings in a more reasonable order: https://www.youtube.com/channel/UCnr6AObsHnHSGPge0HVlBpA/videos

YouTube
ROS Agriculture
An ecosystem to empower farmers with robotic tools.


YouTube
ROS Agriculture
An ecosystem to empower farmers with robotic tools.


11:46
For some reason the community meeting playlist is in a strange order. (The last I checked.)
Saturday, April 4th



André Aguiar  5:57 AM
Hello, I received an invitation to join the group.
I've sent a request to contribute with our most recent dataset and annotations of a large collection of vine trunk images.
What should I do next?





4 replies
Last reply 9 months ago
View thread

Tuesday, April 7th



ROS-A  7:00 PM
@channel [Meeting Reminder] ROS Agriculture community meeting starts in an hour. Web meeting link: http://meet.ros-a.org Meeting ID is: 143104309 Open discussion / project review tonight.

1




3 replies
Last reply 9 months ago
View thread



Joe Speed  8:10 PM
Hi Folks, ADLINK is launching “Vizi-AI” industrial AI vision dev kit. Intel Atom + Movidius Myriad-X VPU. GigE, USB3, 40-pin RPi HAT connector. Rover Robotics ran these at ROScon Macau.

Apply for Free Vizi-AI if you promise to do something interesting & write or make demo video about what you’ve done. CC or reference me Joe Speed when you do. Tip: “”visual inspection”, “don’t run over produce”, “mobile vision”, camera on wheels” are things they love. https://twitter.com/goto50ai/status/1246009856982687745 

Or buy one for $199 which is below the manufacturing cost. Price goes up after 1st batch is gone
https://devices.amazonaws.com/detail/a3G0h00000775upEAA/Vizi-AI-Industrial-Machine-Vision-Development-Kit

8:11
https://goto50.ai

goto50.ai
Goto50 | A community support network for those learning Machine Vision
Goto50 provides a community space for people looking to learn Machine Vision, where they are free to seek answers to specific questions or browse tutorials around Machine Vision



Joe Speed  8:16 PM
https://www.ipi.wiki

I-Pi SMARC
I-Pi SMARC, Industrial Prototyping for IOT with controlled Lifecycle
Seamless migration path from education and hobby prototyping platforms to industrial quality production solutions without the need for software change. SMARC modules have controlled lifecycles of up 15 years. Rugged -40+85. (21 kB)
https://static.wixstatic.com/media/2150bf_42e9bc2a76f8420eb3bde73f6792afec~mv2.jpg/v1/fill/w_400,h_222,al_c/2150bf_42e9bc2a76f8420eb3bde73f6792afec~mv2.jpg


Joe Speed  8:22 PM
https://twitter.com/ADLINK_Tech/status/1244610521707548673


Walter Gunter

  8:54 PM
i could do something cool...


ROS-A  9:02 PM
18:24:04	From Joe Speed : Hi Folks, ADLINK is launching “Vizi-AI” industrial AI vision dev kit. Intel Atom + Movidius Myriad-X VPU. GigE, USB3, 40-pin RPi HAT connector. Rover Robotics ran these at ROScon Macau.
Apply for Free Vizi-AI if you promise to do something interesting & write or make demo video about what you’ve done. CC or reference me Joe Speed when you do. Tip: “”visual inspection”, “don’t run over produce”, “mobile vision”, camera on wheels” are things they love. https://twitter.com/goto50ai/status/1246009856982687745
Or buy one for $199 which is below the manufacturing cost. Price goes up after 1st batch is gone
https://devices.amazonaws.com/detail/a3G0h00000775upEAA/Vizi-AI-Industrial-Machine-Vision-Development-Kit
18:24:37	From Joe Speed : https://goto50.ai
18:24:47	From Joe Speed : https://www.ipi.wiki
18:25:14	From Joe Speed : https://twitter.com/ADLINK_Tech/status/1244610521707548673
18:28:01	From Joe Speed : Rover Robotics runs ROS2 on the Vizi-AI w/o issue
18:29:49	From Joe Speed : $20 Monoprice pelican knock-off https://www.monoprice.com/product?p_id=12679
18:51:47	From Matt Droter : https://github.com/locusrobotics/fuse
19:00:42	From Joe Speed : https://github.com/dcmartin/feeva
Wednesday, April 8th



ROS-A  12:34 PM
Recording from the community meeting:  https://youtu.be/JaGo67M-t-8

YouTube | ROS Agriculture
Community Meeting 04072020

Tuesday, April 14th



ROS-A  7:00 PM
@channel [Meeting Reminder] ROS Agriculture community meeting starts in an hour. Web meeting link: http://meet.ros-a.org Meeting ID is: 143104309 Open discussion / project review tonight.


ROS-A  9:03 PM
Notes from the community meeting:
18:18:35	From Matt Droter : Mozilla IOT Gateway https://iot.mozilla.org/gateway/
18:29:05	From Allan : sudo apt-get install ros-melodic-ros-controllers
18:30:16	From Allan : sudo apt-get install ros-melodic-ackermann-msgs
18:30:35	From Matt Droter : Gazebo Ignition https://ignitionrobotics.org/libs/gazebo
18:33:51	From Matt Droter : GPS Driver https://github.com/ros-agriculture/nmea_navsat_driver

iot.mozilla.org
WebThings Gateway by Mozilla
Build your own Web of Things gateway (14 kB)
https://iot.mozilla.org/gateway/images/webthings_gateway_banner.png

ignitionrobotics.org
Ignition Robotics
Simulation Driven Robotics. Iterate quickly on design concepts and control strategies with Ignition Robotics rich suite of tools, libraries, and cloud services.

GitHub
ros-agriculture/nmea_navsat_driver
ROS package containing drivers for NMEA devices that can output satellite navigation data (e.g. GPS or GLONASS). - ros-agriculture/nmea_navsat_driver

Wednesday, April 15th



ROS-A  4:40 PM
Recording from the community meeting:  https://youtu.be/Yrp0hoFUNV8

YouTube | ROS Agriculture
Community meeting 04142020

Thursday, April 16th



ROS-A  9:19 AM
Interested in a Hackathon?  Join the discussion: https://discourse.ros.org/t/invitation-april-ros-agriculture-europe-community-meeting/13575

ROS Discourse
Invitation April ROS-Agriculture Europe community meeting
Hi all, I hope everyone is staying safe and healthy. I would like to invite you to our ROS-A Europe meeting this month. Please fill out the Doodle poll below by April 22nd at the latest. Doodle poll: The agenda is open for everyone, so please suggest/comment here any agenda topics you would like to cover. Ting-Chia
Reading time
1 mins

Likes
6

Apr 8th



Allan Scherger  2:19 PM
Can someone help me correct this problem? Thanks! (or what troubleshooting steps would you recommend?) Do I need to add something into the bash file or into a cmake.txt file? (edited) 
image.png 






jsampson  3:54 PM
What does it say if you do
rospack find rover_ros_ws

I assume you did not source the path to your workspace. (which for convenience you can add to your bash.rc files so it does it every time you open a new terminal window. Or the file is not in the right place.

Somehow you can display the ROS path. That would tell you if rover_ros_ws is in the path...


5 replies
Last reply 8 months ago
View thread



jsampson  4:22 PM
I'm on my Linux computer now. You need a line in your .bashrc that says:
source ~/catkin_ws/devel/setup.bash
Except your line needs to say rover_ros_ws instead of catkin_ws.
Which brings up a question that I don't know the answer to. Can you run more that one workspace a time? I am lazy and just have one workspace and dump every thing into that workspace.


15 replies
Last reply 8 months ago
View thread

Friday, April 17th



Doug  12:17 PM
It looks like that ROS-A Europe meeting is April 29th, 3 to 11 AM (Central-US timezone), https://doodle.com/poll/tmi8waknzwfs28mu


doodle.com
Doodle: April ROS-A Europe Meeting
Doodle is the simplest way to schedule meetings with clients, colleagues, or friends. Find the best time for one-to-ones and team meetings with our user-friendly calendar tool. Get started today! (7 kB)
https://doodle.com/graphics/static/facebookSharingThumbnail.png

1 reply
8 months ago
View thread

Sunday, April 19th



Shyam Ganatra  12:22 PM
Hello everyone,
I am interested in joining and contributing to ROS-A. I am a bit new to ROS. I have basic knowledge and done some projects on navigation. Is there anything on which I can work on?


jsampson  2:13 PM
Reminder: (This should be posted occasionally)

1. If you want to post something and you want everyone to see it, post it to #general or #random. Everyone is automatically include in those two channels. That way there is also no need to post to multiple channels. I personally prefer that the #general channel be left for announcements and posting of the links to the video meetings. So I tend to post new messages to #random. But there aren't any actual restrictions that I know of.

2. If you want to see or subscribe to other channels, click on the "+" sign next to "Channels". You can see what is available and browse through, If you want to add that channel, there is somewhere you can click on which will add it.

3. Also keep in mind this is the free version of slack. It has a limit of 10,000 messages (which was exceeded a long time ago). So that means with every new message posted, an old message falls off the back. So they are slowly disappearing. Therefore, don't post things here expecting them to stay here forever. Find somewhere else for (more) permanent storage. (like the ROS Agriculture wiki or github or Google Drive or your own web site)


Bob Hassett  2:19 PM
Good to know.


jsampson  2:21 PM
@Shyam Ganatra Welcome. What are you interested in? Do you have any projects you are working?


Shyam Ganatra  10:20 PM
@jsampson 
Thank you.
I am interested in autonomous navigation and currently working on of autonomous navigation of multiple robot in a given area.


jsampson  10:36 PM
One of the things that the #europe group is working on is multi robot navigation.
Tuesday, April 21st



ROS-A  7:00 PM
@channel [Meeting Reminder] ROS Agriculture community meeting starts in an hour. Web meeting link: http://meet.ros-a.org Meeting ID is: 143104309 Open discussion / project review tonight.


ROS-A  9:11 PM
Notes from the community meeting:
18:24:25	From Al Jones : Sam's URDF video: https://www.youtube.com/watch?v=7jOri9TkW0s&list=PL1VB67GrqH6z1e1VLwqItZaQCz_Hu5Ccb&index=9&t=19s
18:31:01	From Doug Thorpe : Jeff had a good link: ROS/Tutorials - ROS Wiki: http://wiki.ros.org/ROS/Tutorials
18:50:10	From Jeff Sampson : Ubiquity image for Raspberry Pi. The newest release will run on the RPi-4. https://downloads.ubiquityrobotics.com/pi.html
19:01:41	From Vinny Ruia : https://www.getfpv.com/holybro-pixhawk-4-neo-m8n-gps.html?utm_source=google&utm_medium=cpc&adpos=&scid=scplp8750&sc_intid=8750&gclid=Cj0KCQjws_r0BRCwARIsAMxfDRghn3807grPI3SaYfLxLPSZBPYVP2nnFsGxm5Cq90x1qOz199CU6roaAuijEALw_wcB

YouTube | ROS Agriculture
URDF and xacro for Robot Model


English
Holybro Pixhawk 4 Neo-M8N GPS
Holybro now offers a new GPS which works with the Pixhawk 4. It has a UBLOX M8N module on it, as well as an IST8310 compass and tri-colored LED indicator, along with the Safety switch making the connection more convenient and simple.

Wednesday, April 22nd



ROS-A  1:48 PM
Recording from the community meeting:  https://youtu.be/3DNpHUGhoKI

YouTube | ROS Agriculture
Community Meeting 04212020

Thursday, April 23rd



Kai Justice  10:08 AM
Are there methods for slowing servos without delaying position commands between steps and without lowering the operating voltage?



40 replies
Last reply 8 months ago
View thread

Tuesday, April 28th



ROS-A  7:00 PM
@channel [Meeting Reminder] ROS Agriculture community meeting starts in an hour. Web meeting link: http://meet.ros-a.org Meeting ID is: 143104309 Open discussion / project review tonight.


ROS-A  9:05 PM
Notes from the community meeting:
18:08:01	From Matt Droter : Robot Web Tools http://robotwebtools.org/
18:08:50	From Matt Droter : http://robotwebtools.org/tools.html#systems
18:50:11	From Jeff Sampson : CAN stuff:
18:50:16	From Jeff Sampson : https://www.ebay.com/itm/MCP2515-Module-CAN-Bus-TJA1050-Receiver-Transceiver-SPI-Arduino-Interface-USA/223487211570?hash=item3408e03832:g:Y-EAAOSw3ZtcuNLn
18:50:29	From Jeff Sampson : https://github.com/autowp/arduino-mcp2515
18:50:49	From Jeff Sampson : https://www.amazon.com/Innomaker-Converter-Module-Raspberry-Zero/dp/B07P9JGXXB/ref=sr_1_3?keywords=usb+can+for+raspberry+pi&qid=1562410956&s=gateway&sr=8-3
18:54:01	From Jeff Sampson : Robot Shop of Horrors: http://www.sampson-jeff.com/rsoh/
18:54:14	From afg : https://github.com/allangagnon/aws-robomaker-helloworld
18:59:17	From afg : https://www.option.com/

1 reply
8 months ago
View thread



Allan F. Gagnon  9:46 PM
LuvIt RED for Option Cloudgate!
PDF 

File from iOS
2 MB PDF
2 MB — Click to view



Wednesday, April 29th



ROS-A  9:03 AM
Recording from the community meeting: https://youtu.be/qdyLMyKHkVA

YouTube | ROS Agriculture
Community meeting 04282020



6 replies
Last reply 8 months ago
View thread

Tuesday, May 5th



ROS-A  7:01 PM
@channel [Meeting Reminder] ROS Agriculture community meeting starts in an hour. Web meeting link: http://meet.ros-a.org Meeting ID is: 143104309 Open discussion / project review tonight.


Doug  8:10 PM
Ross VanFange Cat 56C with linear actuator controls
image.png 





1



8:12
Kyler's Cat 765C  with drive by wire and up/down push button transmission.  Edit: actually its a 765A. (edited) 
image.png 





1

1




Ross V.  9:07 PM
Allan can you add me to your git?

1 reply
8 months ago
View thread



ROS-A  9:10 PM
Notes from the community meeting:
18:15:48	From Matt Droter : BO_ 2619670270 TIM21: 16 Vector__XXX
 SG_ CurvatureRequest m70 : 32|16@1+ (0.25,-8032) [-8032|8031.75] "1/km" Vector__XXX
 SG_ VehicleSpeedRequest m68 : 32|16@1+ (0.001,-32.128) [-32.127|32.127] "m/s"
18:37:08	From Al Jones : Magnetic sensor.  Talk to me about this one: https://ams.com/as5048a
18:56:26	From Vinny Ruia : Comparision of "Pure Pursuit" v.s. "Carrot" Planning : http://www8.cs.umu.se/kurser/TDBD17/VT06/utdelat/Assignment%20Papers/Path%20Tracking%20for%20a%20Miniature%20Robot.pdf
19:03:29	From Al Jones : https://www.ri.cmu.edu/pub_files/pub3/coulter_r_craig_1992_1/coulter_r_craig_1992_1.pdf
19:04:03	From Al Jones : Pure Pursuit goes back to at least to 1992 at CMU.

ams.com
AS5048A - 14-bit rotary position sensor with digital angle (interface) and PWM output - ams | ams
The AS5048A is a 14-bit rotary position sensor for absolute angular measurement and with a PWM output over a full turn of 360° based on contactless magnetic sensor technology.


Al Jones  9:15 PM
@Kyler Laird  My note from earlier work trying to implement pure pursuit.  Or was it follow the carrot?
image.png 





4


Wednesday, May 6th



ROS-A  10:47 AM
Recording from the community meeting:  https://youtu.be/LZa-rqRZTpc

YouTube | ROS Agriculture
Community meeting 05052020

Saturday, May 9th



Taylor Alexander  3:27 PM
I just came across a nice research paper:

3:27
https://sci-hub.tw/downloads-ii/2020-02-08/30/10.1002@rob.21938.pdf

2

1




Taylor Alexander  3:27 PM
On robotic weed control



4 replies
Last reply 7 months ago
View thread

Tuesday, May 12th



ROS-A  7:04 PM
@channel [Meeting Reminder] ROS Agriculture community meeting starts in an hour. Web meeting link: http://meet.ros-a.org Meeting ID is: 143104309 Open discussion / project review tonight.


ROS-A  9:10 PM
Notes from the community meeting:
18:05:39	From Matt Droter : ROS remap topic http://wiki.ros.org/roslaunch/XML/remap
 ROS topic tools - http://wiki.ros.org/topic_tools
 mqtt_bridge provides a functionality to bridge between ROS and MQTT in bidirectional. http://wiki.ros.org/mqtt_bridge
18:26:51	From Juan Riva : yes that one
18:27:07	From Matt Droter : MQTT broker as a module http://mosca.io
 ntpd_driver sends TimeReference message time to ntpd server http://wiki.ros.org/ntpd_driver
 Zero Overhead Pub/sub, Store/Query and Compute.  http://zenoh.io/
 Eclipse fog05
The End-to-End Compute, Storage and Networking Virtualisation solution.  https://fog05.io/\
18:45:28	From Doug Thorpe : Me: YDLidar 2XL arrived Saturday (5/9) afternoon
Amazon YDLidar X2L for $66.49 (with 5% coupon) from Amazon https://smile.amazon.com/gp/product/B07YC78WDK
YouTube YDLidar X4 demo: https://youtu.be/zcpXDC5RgvM
Issues: 2XL unlike 4X has no commands, just starts streaming angle/distance data upon power on.
So had to heavily research the lidar's serial data structure and "roll my own" Python code after a deep dive into the documentation at
http://www.ydlidar.com
Tried with Arduino, but Arduino Uno couldn't handle all the data (dropped bytes, even after expanding serial buffer)
With the rewritten Python code, I got it to work on Raspberry Pi 4 last night at 11pm, but didn't have much time today to work on it.
Currently troubleshooting issue with visualization.
18:46:22	From Joe Speed : https://discourse.ros.org/t/reducing-ros-2-cpu-overhead-by-simplifying-the-ros-2-layers/13808
18:47:19	From Joe Speed : you said lidar

https://twitter.com/eclipsecyclone/status/1256392489436450816?s=21
18:53:47	From Matt Droter : Lidar sensors for high-resolution, long range use in autonomous vehicles https://ouster.com/
19:03:50	From Matt Droter : Intel® RealSense™ LiDAR camera L515  https://www.intelrealsense.com/lidar-camera-l515
19:05:59	From Joe Speed (ADLINK) : https://www.ipi.wiki

2

1



1 reply
7 months ago
View thread

Wednesday, May 13th



ROS-A  1:38 PM
Recording from the community meeting:  https://youtu.be/-U3qGVvwnHw

YouTube | ROS Agriculture
Community Meeting 05122020

Thursday, May 14th



Tawanda  8:26 AM
Hi all, New member here. Looking forward to doing great projects together

1






13 replies
Last reply 7 months ago
View thread

Tuesday, May 19th



ROS-A  7:01 PM
@channel [Meeting Reminder] ROS Agriculture community meeting starts in an hour. Web meeting link: http://meet.ros-a.org Meeting ID is: 143104309 Open discussion / project review tonight / presentation on Allan's robot tonight.


ROS-A  9:06 PM
Notes from the community meeting:
18:17:48	From Matt Droter : SOSS: System Of Systems Synthesizer  https://github.com/osrf/soss
18:24:21	From Allan : we have a youtube of this as well so you can watch it there too.
https://www.youtube.com/watch?v=0F9IiBc68Lo&t=6s
18:26:38	From Vinny Ruia : The fleet management thing i was talking about earlier. Did not realize it was a SaS product, not a library https://discourse.ros.org/t/announcing-link-ros-cloud-topic-visualization-and-logging/14056
18:26:58	From Allan : our code is here - it is public now.
https://github.com/mturktest123/RoverROS
18:47:40	From tawanda : https://www.youtube.com/watch?v=fW7UVHz9QYA
18:54:21	From Juan Riva : http://wiki.ros.org/fiducials
18:57:07	From Matt Droter : https://linorobot.org/
19:03:11	From Allan : https://autorally.github.io/


Ravi Sharma  11:02 PM
replied to a thread:
Hi all, New member here. Looking forward to doing great projects together
Thanks for letting me join the group. I look forward to contributing in the development process.

2

4


Wednesday, May 20th



ROS-A  10:55 AM
Recording from the community meeting:  https://youtu.be/oVCus_gPIwo

YouTube | ROS Agriculture
Community Meeting 05192020



Allan Scherger  1:13 PM
Image from iOS 




Thursday, May 21st



Jeremy Adams OCI  2:25 PM
I suggest checking out the navigation working group for ROS2. Steve Macenski is leading that up. In the last meeting there was a conversation about adding GPS based localization support. They also have big plans for tutorials and extending the current simulation worlds.

1

1

1

1



2:25
https://index.ros.org/doc/ros2/Governance/

index.ros.org
Project Governance
a community-maintained index of robotics software
Tuesday, May 26th



Chouaib  5:23 AM
Hello guys. We are (in my institute) trying to get an overview of companies that have commercially available solutions to be used in Agriculture (data analysis, automation, or robotic platforms). I will be more than glad if you can reply to this thread with a link to a company that you know or heard of.

I am open as well for links to research projects related to the aforementioned fields.

Thanks you in Advance

1

1







7 replies
Last reply 7 months ago
View thread



ROS-A  7:00 PM
@channel [Meeting Reminder] ROS Agriculture community meeting starts in an hour. Web meeting link: http://meet.ros-a.org Meeting ID is: 143104309 Open discussion / project review tonight.

1




Farmer Dave  7:00 PM
Okay

1




ROS-A  9:09 PM
Notes from the community meeting:
18:19:30	From Matt Droter : ROS Topic command line tools  https://roboticsbackend.com/ros-topic-command-line-tools-practical-example-rostopic-and-rosmsg/
18:20:46	From Matt Droter : rqt_plot https://roboticsbackend.com/rqt-plot-easily-debug-ros-topics/
18:44:57	From Vinny Ruia :  Is this the reccomended Behavior Tree Library? https://github.com/miccol/ROS-Behavior-Tree\
18:48:36	From Matt Droter : https://www.behaviortree.dev/
18:58:18	From Matt Droter : Stage Position model - http://rtv.github.io/Stage/group__model__position.html
19:08:06	From Doug Thorpe : Wednesday: At 4.33pm, a Dragon crew capsule attached to a Falcon 9 rocket is set to take flight from the Kennedy Space Center at Cape Canaveral, bound for the international space station (ISS).

The Robotics Back-End
ROS Topic command line tools - practical example (rostopic and rosmsg) - The Robotics Back-End
Debug a ROS topic with command line tools: rostopic and rosmsg. Learn how to monitor your topics in the terminal, with a practical example and some real...
Sep 23rd, 2019

The Robotics Back-End
rqt plot - Easily Debug ROS topics - The Robotics Back-End
Master rqt plot to plot ROS topics and debug your ROS program. rqt_plot is a very useful tool that will save you a huge amount of time...
Jul 8th, 2019 (9 kB)
https://roboticsbackend.com/wp-content/uploads/2019/07/rqt_plot_empty.png

GitHub
miccol/ROS-Behavior-Tree
Behavior Trees Library for ROS (Robot Operating System). In C++ and python - miccol/ROS-Behavior-Tree


behaviortree.dev
BehaviorTree.CPP
Introduction to Behavior Trees
Wednesday, May 27th



ROS-A  1:20 PM
Recording from the community meeting:  https://youtu.be/TV6YvitxlNI

YouTube | ROS Agriculture
Community Meeting 05262020


1

2


Tuesday, June 2nd



ROS-A  7:00 PM
@channel [Meeting Reminder] ROS Agriculture community meeting starts in an hour. Web meeting link: http://meet.ros-a.org Meeting ID is: 143104309 Open discussion / project review tonight.

1

1




ROS-A  9:04 PM
Notes from the community meeting:
18:36:08	From Matt Droter : http://wiki.ros.org/ros_control
Wednesday, June 3rd



ROS-A  1:21 PM
Recording from the community meeting:  https://youtu.be/Bf5yeXpgjcs

YouTube | ROS Agriculture
Community Meeting 06022020

Saturday, June 6th



Karthik Sundar  11:39 PM
Has anyone use UWB anchors for localization and path planning in ROS?
Sunday, June 7th



Mat Sadowski  8:55 AM
Not with ROS but I've worked with some Decawave modules about 3-4 years ago


Walter Gunter

  8:57 AM
https://github.com/linorobot/ros_dwm1000?files=1

GitHub
linorobot/ros_dwm1000
Indoor/Outdoor Positioning System based on Decawave's DWM1000 Ultra Wide Band transceivers. - linorobot/ros_dwm1000


8:57
Maybe this ?
Monday, June 8th



Ravi Sharma  7:58 AM
The robot is ready and being tested in Hospital (empty Covid Ward for now). It will be handed over to the hospital staff in next few days.
MPEG 4 Video 

VIDEO-2020-06-08-15-00-15.mp4
17 MB MPEG 4 Video
Click to view details




4


Tuesday, June 9th



ROS-A  7:00 PM
@channel [Meeting Reminder] ROS Agriculture community meeting starts in an hour. Web meeting link: http://meet.ros-a.org Meeting ID is: 143104309 Open discussion / project review tonight.


ROS-A  9:16 PM
Notes from the community meeting:
18:03:48	From Matt Droter : Soil sensor https://www.alibaba.com/product-detail/4-20mA-Soil-NPK-sensor-soil_62199940983.html?spm=a2700.galleryofferlist.0.0.182a10dc3F8kvz
18:13:52	From Matt Droter : Soil compaction http://www.geoprospectors.com/
18:16:06	From Matt Droter : Rogo Ag
18:19:18	From Matt Droter : Autonomous Soil Sampling https://www.rogoag.com/
18:20:04	From Matt Droter : RowBot https://www.rowbot.com/
18:23:43	From Tawanda Minya : https://www.aerobotics.com/?identifier=default-sign-up-button
18:26:02	From Tawanda Minya : https://atap.google.com/soli/
18:26:38	From Juan Riva : planting is important too
18:27:16	From Matt Droter : https://www.youtube.com/watch?v=BKm8FolQ7jw
18:43:21	From Matt Droter : Farming robot https://burro.ai/
18:55:03	From Allan : https://www.youtube.com/watch?v=gIVNggpYuXA
18:55:15	From Allan : Kyler's link to Dubins path.
18:56:27	From Allan : https://www.google.com/search?q=reeds-shepp-paths-ros&client=ubuntu&hs=NMt&channel=fs&source=lnms&tbm=isch&sa=X&ved=2ahUKEwjDopqekvbpAhWlQTABHfctA9AQ_AUoAXoECAsQAw&biw=1104&bih=783
18:56:38	From Allan : this one includes reverse.
19:00:04	From Matt Droter : Pochito Bot with Dubins https://github.com/rje1974/Proyecto-Pochito/blob/master/software/base/tractor/catkin_ws/src/pochito/scripts/path_generator.py

2 replies
Last reply 6 months ago
View thread

Wednesday, June 10th



ROS-A  1:00 AM
https://discourse.ros.org/t/ros-i-community-meeting/14438

ROS Discourse
ROS-I Community Meeting
We are excited to be hosting a ROS-I Community Meeting. This is an open meeting to discuss recent activities by the regional Consortia, and a few updates by development partners. Currently we are slated for Jun 23, 2020, 14:00 (UTC). The virtual meeting will be hosted on Zoom and registration is required. You can register via this link. Stay tuned. Tentative agenda is as follows: 14:00 (UTC) – Welcome 14:10 (UTC) – ROS-I Americas Update - M. Robinson & Levi Armstrong, SwRI 14:30 (UTC) – ROS...
Reading time
1 mins

Likes
8

Jun 2nd



ROS-A  12:44 PM
Recording from the community meeting:  https://youtu.be/ZjJWwr3x2h0

YouTube | ROS Agriculture
Community Meeting 06092020

Friday, June 12th



Junglist  1:55 PM
Hello all, I finally got this working. It is crab mode only atm until I get ros_controllers going. It does absolutely nothing of actual use so far… :)
I was hoping for some feedback about potentially opensourcing this project. 
I originally wanted to opensource (strong copyleft) but now that I'm finally here I am on the fence as to whether it is the best path to take. Partly because I have so far failed to find anyone to collaborate on it, but also because as far as I can tell there are not all that many farmers around with the skills to replicate this from just schematics and github. So I fear that if I opensource then it won't be farmers that benefit but some random agri-tech startups instead by selling their version. In which case I would prefer to start selling kits myself when it is eventually ready.
But if other companies did start manufacturing this then would that even be a bad thing? Yes I would potentially be losing out financially, but as far as making easily hackable and affordable rovers available to farmers around the world then it would surely be a good thing?
I appreciate that I am probably getting way ahead of myself with all this but I am pretty much at the point where the lack of decision is holding me back with development. Any comments much appreciated.
https://www.youtube.com/watch?v=9YvkI0oLees

YouTube | ARRevolution
ArrBot - Crab Mode Test Drive


5





3 replies
Last reply 6 months ago
View thread

Tuesday, June 16th



ROS-A  7:01 PM
@channel [Meeting Reminder] ROS Agriculture community meeting starts in an hour. Web meeting link: http://meet.ros-a.org Meeting ID is: 143104309 tonight @vinny  will be going over the ROS Navigation Stack.


ROS-A  9:03 PM
Notes from the community meeting:
18:14:35	From Juan Riva : Hi to every one
18:17:17	From Matt Droter : TEB car-like robots http://wiki.ros.org/teb_local_planner/Tutorials/Planning%20for%20car-like%20robots
18:18:14	From Matt Droter : ROS move_base http://wiki.ros.org/move_base
18:19:57	From Matt Droter : move_base_flex http://wiki.ros.org/move_base_flex
18:24:28	From Matt Droter : Behavior Trees https://www.behaviortree.dev/
18:35:41	From Juan Riva : Great job Vinny..
18:46:29	From Matt Droter : ROS Flexbe - complex robot behavior http://wiki.ros.org/flexbe
18:54:51	From Walter Gunter : https://robmosys.eu/wiki/community:behavior-tree-demo:start
19:00:41	From Matt Droter : Delta Arm - http://deltaxrobot.com/


Walter Gunter

  9:22 PM
@droter you plan to add a camera to the delta?

1




4 replies
Last reply 6 months ago
View thread

Wednesday, June 17th



ROS-A  4:08 PM
Recording from the community meeting:  https://youtu.be/b5peHhGvOes

YouTube | ROS Agriculture
Community meeting 06162020

Sunday, June 21st



Allan Scherger  4:44 PM
ROS history and overview. Top Notch Folks in these videos.  https://www.redhat.com/en/open-source-stories/how-to-start-a-robot-revolution  (edited) 

redhat.com
How to Start a Robot Revolution
The future of robotics is being coded in the open. Meet the people behind the revolution. The newest Open Source Stories film is coming soon.


2




2 replies
Last reply 6 months ago
View thread

Tuesday, June 23rd



ROS-A  7:00 PM
@channel [Meeting Reminder] ROS Agriculture community meeting starts in an hour. Web meeting link: http://meet.ros-a.org Meeting ID is: 143104309 Open discussion / project review tonight.


ROS-A  9:35 PM
Notes from the community meeting:
18:38:05	 From Matt Droter : Construct class on GPS navigation  https://www.theconstructsim.com/ros-extra-class-use-gps-autonomous-robot-navigation/
18:44:02	 From Matt Droter : ROS map_server http://wiki.ros.org/map_server
18:45:04	 From Matt Droter : costmaps http://wiki.ros.org/costmap_2d
18:46:01	 From Allan : http://wiki.ros.org/mapviz
18:52:46	 From Allan : navpath...
18:53:25	 From Matt Droter : ROS Navigation Path http://docs.ros.org/melodic/api/nav_msgs/html/msg/Path.html
18:56:27	 From Matt Droter : Example of reading poses from a file https://gist.github.com/droter/cc63dd40b866bcfe3874bb35fa6c46f9
19:04:35	 From Matt Droter : Conformal coating https://en.wikipedia.org/wiki/Conformal_coating
Wednesday, June 24th



ROS-A  10:51 AM
Recording from the community meeting:  https://youtu.be/RD0gMWbqrBc

YouTube | ROS Agriculture
Community meeting 06232020



defied  8:31 PM
Does anyone have a list of ag companies that are building AGV platforms with ROS?



6 replies
Last reply 6 months ago
View thread

Thursday, June 25th



defied  3:33 PM
Ping?

2




Jeremy Adams OCI  4:41 PM
I failed to mention in the meeting on Tuesday but here’s a link to the webinar I presented for OCI on ROS2 and DDS.
https://objectcomputing.com/products/opendds/resources/ros2-dds-autonomous-systems-of-tomorrow?utm_campaign=Enhancing%20Technical%20Skills&utm_content=130350472&utm_medium=social&utm_source=linkedin&hss_channel=lcp-12949

objectcomputing.com
Autonomous Systems of Tomorrow: ROS2 + DDS = Infinite Possibilities
Gain insight into the future of robotics and autonomous systems from this in-depth discussion of Open Robotics' recently upgraded Robot Operating System (ROS). (462 kB)
https://objectcomputing.com/files/7115/9257/7741/ROS2_DDS_WEBINAR.png
Friday, June 26th



Walter Gunter

  9:32 AM
i can't see the video in there...




5 replies
Last reply 6 months ago
View thread

Tuesday, June 30th



ROS-A  7:00 PM
@channel [Meeting Reminder] ROS Agriculture community meeting starts in an hour. Web meeting link: http://meet.ros-a.org Meeting ID is: 143104309 Open discussion / project review tonight.


Doug  7:59 PM
A couple of weeks ago, I picked up a Versatile "400" Hydrostatic Swather, which I thought might be an interesting platform to use with the ROS Agriculture lawnmower project (that's me in the hat on the video). (edited) 
QuickTime Movie 

Spinning_Swather_2020-06-24.MOV
4 MB QuickTime Movie
Click to view details




2




ROS-A  9:01 PM
18:05:28	From Matt Droter : Navsat Driver for serial GPS https://github.com/ros-agriculture/nmea_navsat_driver
18:28:36	From Matt Droter : https://ntopology.com/
18:29:50	From Matt Droter : ROS Additive Manufacturing (RAM) https://discourse.ros.org/t/ros-additive-manufacturing-ram/3170
18:37:35	From Walter Gunter : https://design.ros2.org/articles/qos.html
18:39:10	From Doug Thorpe : DDS Wiki article:  https://en.wikipedia.org/wiki/Data_Distribution_Service
18:43:32	From Matt Droter : ROS Fiducials http://wiki.ros.org/fiducials
Wednesday, July 1st



ROS-A  10:43 AM
Recording from the community meeting:  https://youtu.be/NyfGJKsjuQ0

YouTube | ROS Agriculture
Community Meeting 06012020


1 reply
6 months ago
View thread

Thursday, July 2nd



Allan Scherger  9:27 AM
Current status:
image.png 





3

1

1

1




Javier Epeloa  1:26 PM
Nice!
Tuesday, July 7th



ROS-A  7:00 PM
@channel [Meeting Reminder] ROS Agriculture community meeting starts in an hour. Web meeting link: http://meet.ros-a.org Meeting ID is: 143104309 Open discussion / project review tonight.


ROS-A  9:09 PM
Notes from the community meeting:
18:33:51	From Matt Droter : Precise 3D vision  https://structure.io/
18:47:15	From Matt Droter : https://github.com/gareth-cross/rviz_satellite

structure.io
Structure by Occipital - Give Your iPad 3D Vision
With the Structure Sensor, the future is in your hands. Rapid 3D scanning of objects and people, 3D maps of interior spaces, and mixed reality experiences where fantasy becomes impossible to tell from reality. (18 kB)
https://structure.io/static/occipital/images/v2/mark-ii/mark-ii-ipad-angled@2x.jpg

GitHub
gareth-cross/rviz_satellite
Display internet satellite imagery in RViz. Contribute to gareth-cross/rviz_satellite development by creating an account on GitHub.


2


Wednesday, July 8th



ROS-A  9:40 AM
Recording from the community meeting:  https://youtu.be/ETGMtG9R6wo

YouTube | ROS Agriculture
Community Meeting 07072020


1 reply
6 months ago
View thread

Tuesday, July 14th



ROS-A  7:00 PM
@channel [Meeting Reminder] ROS Agriculture community meeting starts in an hour. Web meeting link: http://meet.ros-a.org Meeting ID is: 143104309 Open discussion / project review tonight.


ROS-A  9:00 PM
Notes from the community meeting:
18:19:43	From Matt Droter : Set a ROS navigation goal using latitude and longitude.  http://wiki.ros.org/gps_goal
18:30:35	From Vinny Ruia : https://playground.arduino.cc/Main/DisablingAutoResetOnSerialConnection/
18:38:36	From Vinny Ruia : AMCL : http://wiki.ros.org/amcl
18:42:15	From Vinny Ruia : Getting ground truth from Gazebo: https://www.sauravag.com/2017/06/how-to-get-ground-truth-pose-data-in-ros-gazebo/
18:52:07	From Matt Droter : OpenIMU  https://openimu.readthedocs.io/en/latest/300RI.html
18:57:01	From Matt Droter : NavTech Radar https://navtechradar.com/

1

1

1



1 reply
5 months ago
View thread

Wednesday, July 15th



ROS-A  11:43 AM
Recording from the community meeting:  https://youtu.be/JHYp-muq_14

YouTube | ROS Agriculture
Community Meeting 07142020

Tuesday, July 21st



ROS-A  7:00 PM
@channel [Meeting Reminder] ROS Agriculture community meeting starts in an hour. Web meeting link: http://meet.ros-a.org Meeting ID is: 143104309 Open discussion / project review tonight.


ROS-A  9:02 PM
Notes from the community meeting:
18:05:58	From Matt Droter : Paperspace GPU cloud tools built for developers. https://www.paperspace.com/
18:37:00	From Matt Droter : map_saver http://wiki.ros.org/map_server#map_saver
18:50:03	From Matt Droter : http://wiki.ros.org/robot_localization
18:51:03	From Matt Droter : https://github.com/methylDragon/ros-sensor-fusion-tutorial
18:53:40	From Matt Droter : https://github.com/earthrover/earth_rover_localization/
18:54:19	From Matt Droter : https://github.com/ros-agriculture/tractor_localization
18:55:31	From Al Jones : https://earthrover.farm/

1

1


Wednesday, July 22nd



ROS-A  12:41 PM
Recording from the community meeting:  https://youtu.be/3ybOYem4P5A

YouTube | ROS Agriculture
Community meeting 07212020

Thursday, July 23rd



Joe Speed  3:46 PM
My robot’s job is … 9.4% ROS Agriculture https://discourse.ros.org/t/my-robots-job-is/15574

ROS Discourse
My robot's job is
from the ROS user ML survey results being reviewed in ROS 2 Edge AI WG 2020-07-23T22:00:00Z (UTC). What is your robot’s job?
Jul 23rd


1

1

3


Tuesday, July 28th



ROS-A  7:00 PM
@channel [Meeting Reminder] ROS Agriculture community meeting starts in an hour. Web meeting link: http://meet.ros-a.org Meeting ID is: 143104309 Open discussion / project review tonight.


ROS-A  9:02 PM
Notes from the community meeting:
18:04:55	From Walter Gunter : https://www.kickstarter.com/projects/opencv/opencv-ai-kit
18:06:58	From Matt Droter : RealSense 515 https://www.intelrealsense.com/lidar-camera-l515
18:23:03	From Matt Droter : https://github.com/ros-agriculture/lawn_tractor/blob/master/lawn_tractor_sim/urdf/lawn_tractor.urdf.xacro
18:29:52	From Matt Droter : http://wiki.ros.org/catkin/workspaces
18:31:03	From Matt Droter : The Construct ROS Classes - https://www.theconstructsim.com/
18:31:32	From Walter Gunter : https://robocademy.com/2020/06/25/enroll-in-robot-operating-system-learning-path-by-lentin-joseph/
18:31:57	From Matt Droter : ROS Tutorial - http://wiki.ros.org/ROS/Tutorials/
ROS Tutorial Videos - Shawn Chen on YouTube: https://www.youtube.com/watch?v=ehtUb55Rmmg&list=PLk51HrKSBQ8-jTgD0qgRp1vmQeVSJ5SQC&index=1
18:33:28	From Matt Droter : ROS knowledge base https://answers.ros.org/questions/
18:43:08	From Matt Droter : Hobby Motors For Robotics https://odriverobotics.com/
18:45:32	From Walter Gunter : https://vesc-project.com/
18:48:13	From Walter Gunter : HGLRC FLIPSKY ESC V4.12 FSESC 50A-240A
https://www.amazon.com/HGLRC-FLIPSKY-SK8-ESC-Electric-Skateboard-EScooter/dp/B07GFB55NV

thoughts?

2 replies
Last reply 5 months ago
View thread

Wednesday, July 29th



ROS-A  12:32 PM
Recording from the community meeting:  https://youtu.be/ucf6fu9bTXo

YouTube | ROS Agriculture
Community Meeting 07282020

Tuesday, August 4th



ROS-A  7:00 PM
@channel [Meeting Reminder] ROS Agriculture community meeting starts in an hour. Web meeting link: http://meet.ros-a.org Meeting ID is: 143104309 Open discussion / project review tonight.


ROS-A  9:03 PM
Notes from the community meeting:
18:29:42	From Matt Droter : Curvature = cmd_vel.angular.z / cmd_vel.linear.x
18:30:56	From Jeff Sampson : The rotational velocity to steer angle page: http://wiki.ros.org/teb_local_planner/Tutorials/Planning%20for%20car-like%20robots
18:31:51	From Jeff Sampson : Explanation of curvature vs steer angle is explained here...
18:46:32	From Matt Droter : How to tune steering.
18:48:18	From jeremy : great stuff. See you guys next time.
18:52:22	From Matt Droter : numpy.polyfit  https://numpy.org/doc/stable/reference/generated/numpy.polyfit.html
18:52:27	From Matt Droter : Example https://data36.com/linear-regression-in-python-numpy-polyfit/
18:53:39	From Jeff Sampson : Kyler's small tractor: Yanmar
19:02:13	From J.Lee : great!

Data36
Linear Regression in Python using numpy + polyfit (with code base)
Learning linear regression in Python is the best first step towards machine learning. Here, you can learn how to do it using numpy + polyfit.
Feb 20th (108 kB)
https://data36.com/wp-content/uploads/2020/02/linear-regression-in-python.png
Wednesday, August 5th



ROS-A  10:54 AM
Recording from the community meeting:  https://youtu.be/V90vMTPU044

YouTube | ROS Agriculture
Community Meeting 08042020

Tuesday, August 11th



ROS-A  7:00 PM
@channel [Meeting Reminder] ROS Agriculture community meeting starts in an hour. Web meeting link: http://meet.ros-a.org Meeting ID is: 143104309 Open discussion / project review tonight.


ROS-A  9:13 PM
Notes from the community meeting:
17:59:54	From Matt Droter : With Probityfarms, you can budget, manage your farming activities, monitor your investment, and access funds faster. https://probityfarms.com/
18:57:32	From Matt Droter : Semantic Segmentation with SegNet  https://github.com/dusty-nv/jetson-inference/blob/master/docs/segnet-console-2.md
19:04:53	From Tawanda Minya : Apologies everyone, I have to log off. Take care and chat soon
19:06:54	From Allan : I need to leave early too... good stuff!
19:09:58	From Matt Droter : ROSCon 2012 - Understanding tf - https://www.youtube.com/watch?v=2gVo06HR2Tc

probityfarms.com
Probityfarms ~ Helping farmers manage farm records to increase yield and access funds.
Our Free farm management tool helps farmers manage their farm activities to boost yields and access funds faster

GitHub
dusty-nv/jetson-inference
Hello AI World guide to deploying deep-learning inference networks and deep vision primitives with TensorRT and NVIDIA Jetson. - dusty-nv/jetson-inference


YouTube | WillowGaragevideo
ROSCon 2012 - Understanding tf


1 reply
4 months ago
View thread

Wednesday, August 12th



ROS-A  11:46 AM
Recording from the community meeting:  https://youtu.be/_BxKQrsgKyI

YouTube | ROS Agriculture
Community meeting 08112020

Tuesday, August 18th



ROS-A  7:00 PM
@channel [Meeting Reminder] ROS Agriculture community meeting starts in an hour. Web meeting link: http://meet.ros-a.org Meeting ID is: 143104309 Open discussion / project review tonight.


ROS-A  9:02 PM
Notes from the community meeting:
18:09:51	From Matt Droter : https://www.theconstructsim.com/
18:13:14	From Matt Droter : Building a cloud robotics development platform using JupyterLab and ROS https://blog.jupyter.org/jupyterlab-ros-3dc9dab7f421
18:13:32	From Jeff Sampson : Teaching ROS: https://www.google.com/search?q=teaching+ros&rlz=1C1CHBF_enUS887US887&oq=teaching+ros
18:29:16	From Matt Droter : Nice write up of transforms from the University of Virginia.  https://linklab-uva.github.io/autonomousracing/assets/files/L11-compressed.pdf
18:32:18	From Matt Droter : tf tutorials http://wiki.ros.org/tf/Tutorials
18:34:18	From Matt Droter : ROS static transform http://wiki.ros.org/tf#static_transform_publisher
18:44:39	From Matt Droter : Example transforms in a URDF for your robot https://youtu.be/HOVs7vylcC8?t=127
18:46:48	From Matt Droter : ROS documentation for standard measurements: http://www.ros.org/reps/rep-0103.html
18:47:50	From Matt Droter : ROS node to build a 3D map of fiducials and estimate robot pose from fiducial transforms  http://wiki.ros.org/fiducial_slam


John Lee  10:31 PM
https://www.theconstructsim.com/teach-ros-effectively-v1-2/

The Construct
Teach ROS Effectively - The Construct
Tailor-Made Robot Operating System Courses for Universities. You students or Lab's new members will learn ROS by programming Online Simulated Robots.
Wednesday, August 19th



ROS-A  8:42 AM
Recording from the community meeting:  https://youtu.be/WiljhxoIe2w

YouTube | ROS Agriculture
Community meeting 08182020



Allan Scherger  1:08 PM
https://www.lincoln.ac.uk/news/2020/07/1623.asp

University of Lincoln Press Office
Consortium Wins Bid to Create 'World's First Robotic Farm'
The future of UK and international farming and food production has been boosted after Innovate UK announced today funding of £2.5m for what is widely considered to be the world's first robotic farm.

Thursday, August 20th



Allan Scherger  6:07 AM
Is there a command line code for finding which .py or .cpp file created the publishers and subscribers in ROS? or is the only way to find them via searching the code?



41 replies
Last reply 4 months ago
View thread

Friday, August 21st



John Lee  9:03 AM

Allan. Where can we see the robotic farm proposal details?

1 reply
4 months ago
View thread



ROS-A  6:31 PM
Open call for ROS Agriculture demos for Virtual ROS World (Nov 12).  https://discourse.ros.org/t/ros-world-2020-november-12th-2020/16029
Any ideas for demos?

ROS Discourse
ROS WORLD 2020 -- November 12th, 2020
Hi All, As you all know by now ROSCon New Orleans has been postponed until 2021, due to the pandemic. HOWEVER, we wouldn’t, and shouldn’t go a full year without getting the community together to see one another and discuss our progress. Therefore I am pleased to announce that we are currently organizing a virtual ROSCon like event that we’re calling ROS World. Our plan for ROS World is to make it a free event for the entire ROS community that will be live streamed across the world on Novemb...
Reading time
1 mins

Likes
28

Aug 21st


2

1

1


Tuesday, August 25th



ROS-A  7:00 PM
@channel [Meeting Reminder] ROS Agriculture community meeting starts in an hour. Web meeting link: http://meet.ros-a.org Meeting ID is: 143104309 Open discussion / project review tonight.


Walter Gunter

  10:17 PM
I commit today to have a project update next week

2

1

1

1


Thursday, August 27th



Allan Scherger  3:07 PM
If I see 5 publishers going into one topic is there a way to see the data from each publisher separately; or does it get all blended together without a way to sort it out? For example; if I run rostopic echo /tf it doesn't have an identifier showing which publisher produced each line of data??
image.png 






jsampson  3:29 PM
I don't know what your are attempting to figure out... But you may want to look at these pages:
http://wiki.ros.org/tf
http://wiki.ros.org/tf/Debugging%20tools
I didn't realize that TF goes through topics. Maybe I need to go look at that...


Allan Scherger  3:57 PM
Here is what the layout of the Publishing Nodes; /tf Topic; and Subscriber Nodes looks like:
image.png 





3:58
The problem is one or more of the Publishers is publishing bad data... but I can't see the individual data points from each publisher. I can only query the topic where everything is combined using rostopic echo /tf


jsampson  4:10 PM
My guess is that /odometry node and /amcl node are both creating a map-to-odom  transform. (A well known problem.) If so then you need to disable the map-to-odom transform in /odometry node.
 To see conflicts, save the results from rostopic echo /tf and see if you have two nodes publishing conflicting data. So if two entries are showing map-to-odom and the numbers are alternating between two different values, that is a problem.

Here is another reference: http://library.isr.ist.utl.pt/docs/roswiki/tf(2f)FAQ.html
And this page shows what to expect in rostopic echo /tf messages: https://answers.ros.org/question/190337/tf-message-visible-in-rostopic-echo-tf-but-not-in-rviz-and-tf_monitor/ This apge also notes that after ros-hydro they switched to tf2. So beware of old documentation that was never updated...

answers.ros.org
TF message visible in "rostopic echo /tf" but not in Rviz and tf_monitor - ROS Answers: Open Source Q&A Forum
We are using our own implementation to publish a tfMessage type through rosjava. In the simplest test I can see the message with the command rostopic echo /tf as: transforms: - header: seq: 567527 stamp: secs: 567 nsecs: 526999929 frame_id: map child_frame_id: robot transform: translation: x: 0.0 y: 0.0 z: 0.0 rotation: x: 0.0 y: 0.0 z: 0.0 w: 1.0 While this looks fine, the command rosrun tf tf_monitor shows no frames, rosrun tf tf_echo map robot is unable to return the transform (empty list of current frames), and rviz does not find any frames. The command rosrun tf view_frames generates this visualization. The data is coming from a simulator where I publish the /tf message and the /clock… Show more


Allan Scherger  4:32 PM
good ideas! to see the conflicts, save the results....  - if I do something like rostopic echo /tf >echodata.csv is that what you are suggesting? and then look in the csv file to see the resuluts?

4:34
echodata.csv 
transforms: 
  - 
    header: 
      seq: 0
      stamp: 
Click to expand inline (25,541 lines)




jsampson  4:50 PM
Yes, that is what I am suggesting. (Except you don't need to call it .csv because it is just text.) So if you do a search on
"map" you can see one message shows linear X as 0.421... and another one is -0.00014...
That is  problem. I didn't look at your other entries.
And this doesn't address if your AMCL is producing valid numers. Since last we talked you were not supplying a valid static map...
But you can not have two conflicting source providing conflicting transforms.
I don't know the correct way to track this down. This is just a hack to find it...
But, go in and turn off any TF publication in your odometry node. Or rename topics so you get the one that you want.

1




jsampson  5:24 PM
For instance... If you look at this example: http://wiki.ros.org/navigation/Tutorials/RobotSetup/Odom
You will see they are publishing an "odom" topic and they are publishing a a "map_to_odom" transform. (I didn't realize this actually publishes to /tf transform.)
To disable the "map_to_odom" transform in this example here, comment out line 55.
Or a more flexible method would be to load a parameter (maybe called "publish_transform") and if that is true you can execute line 55. If false, skip line 55. Then you can set this at run time (either from the command line or from a launch file).
You have to do this because AMCL blatently provides its own map_to_odom transform (That is its entire purpose. It nudges the odom marker around to dynamically correct your position in the world (map) frame. If you zoom in on  RVIZ you an see this happening.)
So if you are running AMCL, disable the transform update in your odometry node...
If you are running the "robot_localization" node, I believe it takes a different approach. It does not "nudge" the odom marker. It just takes the odom information (maybe forward velocity and rotational velocity) and does its magic on that info... So yes, it is confusing...

1




Allan Scherger  8:29 PM
I’ll dig into it more - this is good info.

1 reply
4 months ago
View thread

Friday, August 28th



Allan Scherger  10:57 AM
what is the link to the lawn tractor meeting?


jsampson  11:00 AM
meet.ros-a.org Or just scroll back to a general meeting and use that one.

1 reply
4 months ago
View thread



ROS-A  1:27 PM
ROS World 2020 Registration is open:  https://roscon.ros.org/world/2020/

roscon.ros.org
ROS World 2020
The annual ROS developer conference.
Tuesday, September 1st



Allan Scherger  9:02 AM
https://www.fira-agtech.com/en/registration/

FIRA
Registration - FIRA (1 kB)
https://www.fira-agtech.com/wp-content/uploads/2017/04/FIRA-logo-rvb-72dpi-200px.png


2 replies
Last reply 4 months ago
View thread



Walter Gunter

  3:34 PM
i will talk about the ros1_bridge for use with ROS2 tonight

2



3:34
not too shabby...


ROS-A  7:01 PM
@channel [Meeting Reminder] ROS Agriculture community meeting starts in an hour. Web meeting link: http://meet.ros-a.org Meeting ID is: 143104309 ROS1_bridge to ROS2 discussion / project review tonight.


ROS-A  9:17 PM
Notes from the community meeting:
18:04:33	From Jeff Sampson : Todays discussion: ROS1 ROS2 ROS1_bridge
18:08:44	From Walter Desktop of awesomeness : https://github.com/ros2/ros1_bridge
18:40:15	From Vinny Ruia : Transform broadcaster: http://wiki.ros.org/tf/Tutorials/Writing%20a%20tf%20broadcaster%20%28Python%29
18:58:25	From Vinny Ruia : ROSMON : http://wiki.ros.org/rosmon
19:11:12	From Matt Droter : <arg name="tf_broadcast" default="false" />

GitHub
ros2/ros1_bridge
ROS 2 package that provides bidirectional communication between ROS 1 and ROS 2 - ros2/ros1_bridge

Wednesday, September 2nd



ROS-A  11:06 AM
Recording from the community meeting:  https://youtu.be/VPJw3iSJKVA

YouTube | ROS Agriculture
Community Meeting 09012020


1 reply
4 months ago
View thread



ROS-A  11:08 AM
Call for paper - Robotics in Agriculture at FIRA 2020
As has been achieved previous year, the french association for agriculture robotics (RobAgri) and INRAE (https://www.inrae.fr/en) are organizing a scientific workshop during the international Forum of Agriculture robotics:
“Adaptation of robots behavior for an efficient use in agriculture”
The Forum and conference will take place virtually this year from 8th to 10th of december 2020 (https://www.fira-agtech.com/en/schedule-2020/).
During this Forum, we propose a scientific workshop in three sessions (see call for paper in attached file)
	Robot decision for adaptation to off-road and task diversity, and safety preservation
	Human – robot interaction and cobotic application for agriculture
	Implements automation and coordination with robots for agriculture tasks achievement
Interested people may contribute by submitting a 1 page summary of their works related to one of these topics for October 31st of 2020 at the following adress (Fira2020.conference@gmail.com).

Roland Lenain
Directeur de Recherche INRAe
Leader Mobility and Robotics team, TSCF Unit
9 avenue Blaise Pascal CS20085
63178 Aubiere Cedex
Tel: (+33)4 73 440690
PDF 

Workshop_scientific_forum_FIRA2020_2.pdf
149 kB PDF
149 kB — Click to view



Tuesday, September 8th



Allan Scherger  6:05 PM
I'm getting an error with moveit - the code previously worked and it works on another computer but somewhere I made an update on my ubuntu 18 computer that affected moveit. Any ideas? Here is the error message:
 Found this website that has the same error described on it but it claims it's resolved -> https://github.com/ros-planning/moveit_ros/issues/299
image.png 






ROS-A  7:00 PM
@channel [Meeting Reminder] ROS Agriculture community meeting starts in an hour. Web meeting link: http://meet.ros-a.org Meeting ID is: 143104309 Open discussion / project review tonight.


jsampson  7:00 PM
Looks like the first error that says the .so file does not exist is probably the problem. The file may have gotten deleted during updates. It may be that file name was not in a newer configuration file so it decided to delete the file when you did an update.

Possibly rosdep would reload the file (and other missing files):
http://wiki.ros.org/rosdep
http://wiki.ros.org/ROS/Tutorials/rosdep

Another thing that may work would be to uninstall moveit (with a purge) and reinstall it.


5 replies
Last reply 4 months ago
View thread



ROS-A  9:01 PM
Notes from the community meeting:
18:12:55	From Matt Droter : If you are interested in building an indoor test robot.  Here are the links:
Robot - https://shop.4tronix.co.uk/collections/robot-kits/products/pizazz-2wd-acrylic-chassis-motors
Motor Controller - https://shop.4tronix.co.uk/collections/motor-controllers/products/4tronix-picocon-motor-robot-controller-for-raspberry-pi-kit
Joystick - https://thepihut.com/collections/raspberry-pi-gaming/products/raspberry-pi-compatible-wireless-gamepad-controller?variant=38135423121
Raspberry Pi and SD Card
Optional - Raspberry Pi Camera V2
Robot Tutorial - https://kyrofa.com/posts/your-first-robot-a-beginner-s-guide-to-ros-and-ubuntu-core-1-5
(We use this RPi image instead of Ubuntu Core https://downloads.ubiquityrobotics.com/pi.html)
ROS Tutorial - http://wiki.ros.org/ROS/Tutorials/
ROS Tutorial Videos - Shawn Chen on YouTube: https://www.youtube.com/watch?v=ehtUb55Rmmg&list=PLk51HrKSBQ8-jTgD0qgRp1vmQeVSJ5SQC&index=1
ROS install script for your laptop or computer https://github.com/linorobot/rosme
18:52:12	From Matt Droter : FarmOS web based farm management - https://farmos.org/
18:54:38	From Jeff Sampson : https://www.google.com/search?q=use+python+2.7+and+python+3.6+in+same+ros+node&rlz=1C1CHBF_enUS887US887&oq=use+python+2.7+and+python+3.6+in+same+ros+node&aqs=chrome..69i57.16525j0j7&sourceid=chrome&ie=UTF-8


droter  9:24 PM
If you are running python3 and would like to load ROS1 rospy here are the files you need to install:
sudo apt-get install python3-pip python3-yaml
sudo pip3 install rospkg catkin_pkg
https://medium.com/@beta_b0t/how-to-setup-ros-with-python-3-44a69ca36674

Medium
How to setup ROS with Python 3
Fix various issues you are likely to come across while developing Python 3 package for ROS.
Reading time
3 min read
Feb 27th, 2019

1


Wednesday, September 9th



ROS-A  10:50 AM
Group discount to this year's virtual International Forum of Agricultural Robotics (FIRA) Conference https://www.fira-agtech.com/en/registration/

Group rate starts from 5 persons. and it is -20% off from the current rate. So it will be a reduction on our early bird rate if you register now, from October it will be on the normal rate (€150).

We currently have 3, is there anyone else who is interested in attending at a discount rate?  We need to register by the end of the month to get the early bird pricing of (~€95)

FIRA
Registration - FIRA (1 kB)
https://www.fira-agtech.com/wp-content/uploads/2017/04/FIRA-logo-rvb-72dpi-200px.png




+1
11 replies
Last reply 2 months ago
View thread



ROS-A  4:10 PM
Recording from the community meeting:  https://youtu.be/EcikfhKybqY

YouTube | ROS Agriculture
Community meeting 09082020

Tuesday, September 15th



ROS-A  7:00 PM
@channel [Meeting Reminder] ROS Agriculture community meeting starts in an hour. Web meeting link: http://meet.ros-a.org Meeting ID is: 143104309 Open discussion / project review tonight.


ROS-A  9:08 PM
Notes from the community meeting:
18:33:56	From John Lee : https://www.dexterindustries.com/howto/use-cinch-operating-system/
18:34:55	From Allan : https://github.com/mturktest123/rosGUI/tree/master
19:01:31	From Jeff Sampson : https://roscon.ros.org/2015/presentations/robot_localization.pdf
19:02:43	From Jeff Sampson : https://www.youtube.com/watch?v=nfvvpYBAMww

Dexter Industries
Use Cinch Operating System - Dexter Industries
What is Cinch? We’ve released a new version of our robot software for the Raspberry Pi called Cinch. Cinch is designed to make it even easier to connect to your robot and start programming!  Often homes and schools have complex wifi setups that make it hard to connect to the Raspberry Pi. The Cinch Operating System solves this problem for Raspberry Pi Robots by allowing …


GitHub
mturktest123/rosGUI
Contribute to mturktest123/rosGUI development by creating an account on GitHub.


YouTube | Go Go Gadget Flow
Working with the robot localization Package ROSCon 2015 Hamburg Day 2 Tom Moore

Wednesday, September 16th



ROS-A  4:38 PM
Recording from the community meeting:  https://youtu.be/_RKZBJPjkFU

YouTube | ROS Agriculture
Community Meeting 09152020

Tuesday, September 22nd



ROS-A  7:00 PM
@channel [Meeting Reminder] ROS Agriculture community meeting starts in an hour. Web meeting link: http://meet.ros-a.org Meeting ID is: 143104309 Open discussion / project review tonight.


Joe Speed  7:00 PM
we’re racing autonomous cars, next could we race autonomous tractors? Anything with wheels can & should be raced, right? https://twitter.com/JoeSpeeds/status/1308539087301689344 (edited) 

2




droter  7:02 PM
tractor race (2 MB)
https://media3.giphy.com/media/HcHSD3xGMplcc/giphy-downsized.gif?cid=6104955e8ba736dea46890301ef83bdc3b071eea4a07a9a1&rid=giphy-downsized.gif

Posted using /giphy

4

1




ROS-A  9:03 PM
Notes from the community meeting:
18:20:10	From Matt Droter : https://github.com/droter/Yolo-Training-GoogleColab
18:35:51	From Matt Droter : ag datasets http://wiki.ros.org/agriculture
18:41:13	From Matt Droter : training with synthetic data - https://github.com/ros-agriculture/synthetic_data
18:57:46	From Matt Droter : simulator - https://github.com/ros-agriculture/tractor_sim/wiki
19:01:54	From Matt Droter : Deep Unsupervised Learning -- Berkeley Spring 2020 https://www.youtube.com/playlist?list=PLwRJQ4m4UJjPiJP3691u-qWwPGVKzSlNP

GitHub
droter/Yolo-Training-GoogleColab
Custom tiny-yolo-v3 training using your own dataset and testing the results using the google colaboratory. - droter/Yolo-Training-GoogleColab


GitHub
ros-agriculture/synthetic_data
Test for generating Agricultural synthetic data. Contribute to ros-agriculture/synthetic_data development by creating an account on GitHub.


GitHub
ros-agriculture/tractor_sim
ROS Lawn Tractor simulator in docker container. Contribute to ros-agriculture/tractor_sim development by creating an account on GitHub.


YouTube
Deep Unsupervised Learning -- Berkeley Spring 2020
https://sites.google.com/view/berkeley-cs294-158-sp20/home Instructors: Pieter Abbeel, Peter Chen, Jonathan Ho, Aravind Srinivas, Alex Li, Wilson Yan



2 replies
Last reply 3 months ago
View thread

Wednesday, September 23rd



Yuthika  9:24 AM
https://github.com/earthrover/earth_rover_localization

GitHub
earthrover/earth_rover_localization
Configuration for the EKF of the robot_localization package to use with the Earth Rover Open Agribot. - earthrover/earth_rover_localization



2 replies
Last reply 3 months ago
View thread

Thursday, September 24th



seebq  8:57 PM
Whoa super cool (may have already been mentioned) but panel from ROS agriculture at ROS world?!?!  awesome!  https://roscon.ros.org/world/2020/

roscon.ros.org
ROS World 2020
The annual ROS developer conference.

8:59
Proud sponsor and looking forward to to the conference!

2


Monday, September 28th



ROS-A  11:27 AM
Rowesys stands for Robotic Weeding System. https://rowesys.ethz.ch/

https://youtu.be/awUFYtlXgKc (edited) 


droter  2:18 PM
replied to a thread:
Group discount to this year's virtual International Forum of Agricultural Robotics (FIRA) Conference https://www.fira-agtech.com/en/registration/…
Repost:  Is anyone else interested in attending the FIRA conference?

Group discount to this year's virtual International Forum of Agricultural Robotics (FIRA) Conference https://www.fira-agtech.com/en/registration/

Group rate starts from 5 persons. and it is -20% off from the current rate. So it will be a reduction on our early bird rate if you register now, from October it will be on the normal rate (€150).

We currently have 4, is there anyone else who is interested in attending at a discount rate?  We need to register by the end of the month to get the early bird pricing of (~€95)

FIRA
Registration - FIRA (1 kB)
https://www.fira-agtech.com/wp-content/uploads/2017/04/FIRA-logo-rvb-72dpi-200px.png
View newer replies
Tuesday, September 29th



PollyAPP  12:20 PM
Building a commercial robot?  What is the limiting factor for shipping your robot?
This poll is closed.
Technology  

████████████               |  50% (2)

@Tawanda, @seebq
Customers  

                           |  0% (0)
Safety  

████████████               |  50% (2)

@rje1974, @Walter Gunter
Legal  

                           |  0% (0)
Total Votes: 4
Comments (1 Total)

@droter: Besides assembling atoms with nanotech what technology needs to be improved?
View All Responses


Owner: @Matt Droter (droter)  |   Closed: Oct 2 at 12:20 PM  |   Responses are Non-Anonymous

 Try sending your own polly using one of our templates


ROS-A  7:00 PM
@channel [Meeting Reminder] ROS Agriculture community meeting starts in an hour. Web meeting link: http://meet.ros-a.org Meeting ID is: 143104309 Open discussion / debate review tonight.


ROS-A  9:14 PM
Notes from the community meeting:
18:07:30	From Matt Droter : ESP32 and ROS https://github.com/dabmake/ESPROS
18:47:16	From Juan Riva : https://github.com/rje1974/herbar.io
19:10:45	From Jeff Sampson : Kyler's soil sample machine: https://www.youtube.com/watch?v=KDDUsq_bAEI

GitHub
dabmake/ESPROS
ROS for ESP8266/ESP32. Contribute to dabmake/ESPROS development by creating an account on GitHub.


GitHub
rje1974/herbar.io
Este es un repositorio de un conjunto de datos formado por imágenes de rastrojos y cultivos para aprendizaje automatizado en agricultura - rje1974/herbar.io


YouTube | Kyler Laird
kart:  soil auger test

Thursday, October 1st



Kyler Laird  11:29 AM
I kinda groan when I see that video.  Now I'll have to get the recording to see what was happening.


Javier Epeloa  2:19 PM
Working on a new robot
MPEG 4 Video 

gbot_seeds.mp4
9 MB MPEG 4 Video
Click to view details




2




Walter Gunter

  2:20 PM
Mars Rover?

1




Javier Epeloa  2:23 PM
gbot_seeds.jpeg 





2:24
it's a robot for phenotying crops


Walter Gunter

  2:25 PM
Phenotying?  What's that


Javier Epeloa  2:27 PM
It's for measure differents parameters of the crops

2:27
with cameras (stereo and rgb)


Walter Gunter

  2:27 PM
Nice!!

1




Javier Epeloa  2:28 PM
in the case of the soybean, measure color of the plant, floration and height


Javier Epeloa  2:28 PM
using yoloV5

1



1 reply
3 months ago
View thread



Javier Epeloa  2:29 PM
thanks


Walter Gunter

  2:58 PM
4 wheel drive?   differential drive?


jsampson  3:15 PM
Here is a video of a similar machine. I don't fully understand how that suspension system works. But it does appear to work... https://www.youtube.com/watch?v=tzSqEQOgS4M

YouTube | HMU-CSRL
Development and autonomous navigation of a field robot


1



3:15
Maybe I just need to build one to play with.



jsampson  3:37 PM
Here is another video explaination. https://www.youtube.com/watch?v=hsf21jS3M4Y

YouTube | RCSpacePioneers
Robotic Lunar Rover Suspension

Friday, October 2nd



Javier Epeloa  9:02 AM
This is the cad of the robot. Cann see the suspension system, the robot works with differencial drive
MPEG 4 Video 

robot.mp4
7 MB MPEG 4 Video
Click to view details



Saturday, October 3rd



VKuehn  4:22 PM
@Javier Epeloa looks like brushless motors.are they ok on soil ?


Javier Epeloa  5:17 PM
Hi volker its correct i used a brusshless motor. With a PID works perfect.
Monday, October 5th



droter  11:01 AM
Safety First.

What do you see as the biggest safety concern?  How can this be mitigated?   @Walter Gunter @rje1974


4 replies
Last reply 2 months ago
View thread



Walter Gunter

  11:15 AM
With this robot idea or in general?


droter  6:08 PM
Your choice.  Throw one out there.


Walter Gunter

  8:04 PM
I think it depends on your situation...And how much control you have over the environment... 
One way to mitigate some of these issues is to separate your safety system and tie it to the low level embedded controller that allows for quick response to safety sensors or bumpers for worst case scenario
Tuesday, October 6th



jonathan hughes  12:45 PM
i dont think anyone here needs me to explain how to wire a latching relay for a safety bumper, i'm going to anyway, because it vaguely relevant and it makes me feel important https://www.youtube.com/watch?v=7U9bucsvmDI&feature=youtu.be

YouTube | Jonathan Hughes
safety bumper


4

1




ROS-A  7:00 PM
@channel [Meeting Reminder] ROS Agriculture community meeting starts in an hour. Web meeting link: http://meet.ros-a.org Meeting ID is: 143104309 Open discussion / project review tonight.


droter  9:15 PM
Notes from the community meeting:
18:43:59	From Matt Droter : driver software https://kyrofa.com/posts/your-first-robot-the-driver-4-5
18:44:42	From John Lee : https://shop.4tronix.co.uk/products/4tronix-picocon-motor-robot-controller-for-raspberry-pi-kit

4tronix
4tronix PicoCon Motor Robot Controller for Raspberry Pi - KIT
PicoCon - "No-Frills" Motor Controller Kit for Raspberry Pi Really simple to solder, only 8 components to be soldered PicoCon is a basic motor controller for your Raspberry Pi based mobile robot This board uses a dual H-Bridge chip controlled directly from the GPIO pins on your Raspberry Pi Dual H-Bridge driver to driv

Thursday, October 8th



ROS-A  6:13 PM
University of Bonn - DigiCrop conference http://digicrop.de/program/

1


Saturday, October 10th



droter  11:12 AM
replied to a thread:
Safety First.…
Here is a ROS-A presentation about funtional safety:  https://www.youtube.com/watch?v=s-fSUk30Yhc&feature=youtu.be&t=218
Good refresher while we are builidng our robots.

YouTube | ROS Agriculture
Communitymeeting 09252018


4


Monday, October 12th



droter  12:10 PM
What technology is missing for Ag robots?  @Tawanda @seebq


Tawanda  12:11 PM
Hi Matt, Not missing in the world, missing in my brain

12:11
still doing the ROS course, average 2-4hrs a week on study material to close the gap

3




droter  12:18 PM
That seems to be a never-ending problem :-)


Tawanda  12:18 PM

, Glad to know i'm not alone
Tuesday, October 13th



ROS-A  7:00 PM
@channel [Meeting Reminder] ROS Agriculture community meeting starts in an hour. Web meeting link: http://meet.ros-a.org Meeting ID is: 143104309 Open discussion / project review tonight.


ROS-A  9:05 PM
Notes from the community meeting:
18:21:52	From Matt Droter : ROS2 Tutorials - https://index.ros.org/doc/ros2/Tutorials/
18:28:52	From Juan Riva : No ignition in my life
18:33:35	From Jeremy Adams : https://community.gazebosim.org/t/gsoc-2020-ignition-rviz/626
18:37:32	From Juan Riva : excuse me but I have to leave the meeting. good to see you all well
18:49:08	From Vinny Ruia : https://en.wikipedia.org/wiki/Carcinisation
18:50:02	From Walter Gunter : https://github.com/devrt/ros-devcontainer-vscode
18:50:35	From Vinny Ruia : Rocker: https://github.com/osrf/rocker
18:51:09	From Walter Gunter : https://github.com/athackst/deepracer_ws
18:51:21	From Walter Gunter : https://imjac.in/ta/post/2019/08/02/docker-ros.html
18:52:05	From Walter Gunter : https://erdalpekel.de/?p=219
19:00:48	From Walter Gunter : https://www.lgsvlsimulator.com/docs/create-ros2-ad-stack/
19:01:26	From Walter Gunter : https://github.com/NVIDIA/nvidia-docker

1


Sunday, October 18th



Doug  5:56 PM
I picked up a used "Lawn Chief" riding mower cheap this morning (10/18/2020).  Also, ran across this STrib article about Toro's robotic lawn mower project: https://www.startribune.com/coming-soon-to-a-pasture-near-you-a-tractor-with-a-mind-of-its-own/559697682/


Star Tribune
Coming soon to a pasture near you: A tractor with a mind of its own
University of Minnesota team, Toro researchers are developing a robotic mower for farmers. (102 kB)
https://stmedia.stimg.co/ows_156789355828802.jpg?h=630&w=1200&fit=crop&bg=999&crop=faces

4


Tuesday, October 20th



ROS-A  7:01 PM
@channel [Meeting Reminder] ROS Agriculture community meeting starts in an hour. Web meeting link: http://meet.ros-a.org Meeting ID is: 143104309 Open discussion / project review tonight.
Tuesday, October 27th



ROS-A  7:00 PM
@channel [Meeting Reminder] ROS Agriculture community meeting starts in an hour. Web meeting link: http://meet.ros-a.org Meeting ID is: 143104309 Open discussion / project review tonight.


jsampson  7:04 PM
Note: The November 3rd General meeting and the November 6th Lawn Tractor meeting will be off by 1 hour. We have a Daylight Savings Time change in the US.  We set our clocks back 1 hour on (or about ) October 31st. The general meeting will still be 1 hour from the time that Matt posts the announcement. (he will simply post it one hour earlier) The Lawn Tractor meeting is not announced. But it will also be off by 1 hour.

Quite frankly I can't figure out if it will be earlier or later for other people in the world. I know Denmark does a time change one or two weeks from when we do. Other people in the world are more civilized and don't do a random time change at all. [If I'm wrong about any of this, someone please correct me...] (edited) 


ROS-A  9:34 PM
Notes from the community meeting:
18:30:02	From Jeff Sampson : :39
18:30:09	From Jeff Sampson : :30
18:33:08	From Matt Droter : nvidia xavier https://www.nvidia.com/en-us/autonomous-machines/embedded-systems/jetson-agx-xavier/
18:34:01	From Matt Droter : SocketCAN https://en.wikipedia.org/wiki/SocketCAN
18:35:11	From Vinny Ruia : CAN-UTILShttps://github.com/linux-can/can-utils
18:43:18	From Matt Droter : ROS socketcan_interface http://wiki.ros.org/socketcan_interface
18:54:27	From Matt Droter : ROS socketcan_bridge http://wiki.ros.org/socketcan_bridge
19:05:15	From Juan Riva : Every time I listen to Jeff I would like to try how all that reads the monitors of the sprayers or seeders
19:19:12	From Jeff Sampson : :19
19:26:09	From Matt Droter : CANable USB to CAN Adapter https://www.tindie.com/products/protofusion/canable-pro-isolated-usb-to-can-adapter/
transcription 
I don't know how that works 
for you just note that it's like say right now it's 27 minutes after the hour so we'll get some indication of. If the timestamps are okay check this and started we'll make note of the time. Okay, check, check this out. Oh and I did turned off timestamping the video from the zoom side we'll still get a timestamp from the. 
Can you see that. 
Yes. Is that crazy or what I don't know how it's recording you guys too. 
The robots rule. 
Click to expand inline (122 lines)


Wednesday, October 28th



ROS-A  2:12 PM
Recording from the community meeting:  https://youtu.be/2j4ffqUCgDQ

YouTube | ROS Agriculture
Community Meeting 10272020

Tuesday, November 3rd



ROS-A  7:00 PM
@channel [Meeting Reminder] ROS Agriculture community meeting starts in an hour. Web meeting link: http://meet.ros-a.org Meeting ID is: 143104309 Open discussion / project review tonight.


ROS-A  9:10 PM
Notes from the community meeting:
18:10:04	From Vinny Ruia : https://arxiv.org/abs/1709.00084
18:10:12	From Vinny Ruia : Behavior Tree Book^

arXiv.org
Behavior Trees in Robotics and AI: An Introduction
A Behavior Tree (BT) is a way to structure the switching between different tasks in an autonomous agent, such as a robot or a virtual entity in a computer game. BTs are a very efficient way of...
Wednesday, November 4th



Javier Epeloa  9:51 AM
https://www.youtube.com/watch?v=T3Ho7tjZ2e0

YouTube | Bosch Deepfield Robotics
Deepfield Weeding Robot


2


Sunday, November 8th



droter  8:07 AM
The new ROS-A website is live now.

The content has been moved into the ROS Wiki.  If you would like to add content to the wiki you can signup for an account following the link on the right hand side of the page.  http://wiki.ros.org/agriculture
This file was deleted.



1

2

1



1 reply
1 month ago
View thread



droter  8:09 AM
website.png 




Tuesday, November 10th



ROS-A  6:59 PM
@channel [Meeting Reminder] ROS Agriculture \ meeting starts in an hour. Web meeting link: http://meet.ros-a.org Meeting ID is: 143104309 Open discussion / project review tonight.


ROS-A  9:06 PM
Notes from the ROS-A meeting:
18:16:24	From Matt Droter : Raspberry Pi cooling comparison - https://www.arrow.com/en/research-and-events/articles/raspberry-pi-4-cooling-solutions-comparison
18:18:12	From John : https://www.pishop.us/product/armor-case-with-dual-fan-for-raspberry-pi-4-model-b-grey/
18:35:44	From Matt Droter : ROS World 2020 - https://roscon.ros.org/world/2020/
18:45:10	From Doug Thorpe : ROS World registration is free, but the T-shirt is $28.99  https://teespring.com/new-ros-world-2020-tshirts
18:45:43	From Doug Thorpe : Plus $3.99 shipping
18:55:39	From Matt Droter : ROS Events - https://calendar.google.com/calendar/u/0/embed?src=agf3kajirket8khktupm9go748@group.calendar.google.com

Arrow.com
Raspberry Pi 4 Cooling Solutions & Temperature Testing | Arrow.com | Arrow.com
There is a wide range of cooling solutions for Raspberry Pi - we’ll explore the effectiveness of thermal paste, thermal tape, the ICE tower, & heat sinks. (Not automatically expanded because 2 MB is too large. You can expand it anyway or open it in a new window.)


PiShop.us
Armor Case with Dual Fan for Raspberry Pi 4 Model B - Grey
American Raspberry Pi Shop. One stop shop for all your Pi needs. Raspberry Pi add-ons, HATs, accessories, Starter Kit, Media Center kit, RetroPi Arcade kit, Ultimate Kit, and many other project kits. PiShop.us is approved Raspberry Pi re-seller and carries all official Raspberry Pi boards and products.


roscon.ros.org
ROS World 2020
The annual ROS developer conference.

Teespring
ROS World 2020 Tshirts
Discover Ros World 2020 Tshirts T-Shirt, a custom product made just for you by Teespring. With world-class production and customer support, your satisfaction is guaranteed. - Image Not Opening (75 kB)
https://vangogh.teespring.com/v3/image/yM2SoKLidNOU_itMB8foZfp3VbI/560/560.jpg

1 reply
1 month ago
View thread

Thursday, November 12th



Allan F. Gagnon  9:51 AM
https://aws.amazon.com/blogs/robotics/cloud-robotics-curriculum-students-educators/

Amazon Web Services
AWS Robotics announces an open source Cloud Robotics Curriculum | Amazon Web Services
Amazon Web Services (AWS) Robotics has released an introductory Cloud Robotics Curriculum designed to help students, educators, and entry level developers build robotics applications with Robot Operating System (ROS) and AWS RoboMaker.
Nov 11th (75 kB)
https://d2908q01vomqb2.cloudfront.net/a9334987ece78b6fe8bf130ef00b74847c1d3da6/2020/11/12/Site-Merch_B9_IntegratedDevelopmentEnvironment_SocialMedia_1.png


jsampson  6:34 PM
Was there talk about a new ROS Agriculture web site? A quick search turns up nothing. If there is a new web site, is it easier to update? (edited) 


jsampson  8:25 PM
In an attempt to track this down I see the rosagriculture.org web site is completely broken. Now I forgot what I wanted to add...
Friday, November 13th



droter  9:21 AM
If you would like to add some more links or info to the site here is the link: http://wiki.ros.org/agriculture

9:23
There is a login link on the right hand side of the page.
login.png 






Ilias  11:20 AM
Hello,
It's a bit unrelated to ROS Agriculture, but I think It's very cool and exciting.
Currently, the Augmented olympics are happening, and streamed live !
I wasn't excepting it to be this cool !
https://www.youtube.com/watch?v=HUcLVfZk0HU

YouTube | CYBATHLON
cybathlon-20201113-cybathlonfeed-eng

Tuesday, November 17th



ROS-A  7:00 PM
@channel [Meeting Reminder] ROS Agriculture \ meeting starts in an hour. Web meeting link: http://meet.ros-a.org Meeting ID is: 143104309 Open discussion / project review tonight.

1 reply
1 month ago
View thread



ROS-A  9:00 PM
Notes from the community meeting:
18:24:14	From Juan Riva : https://docs.google.com/spreadsheets/d/1JES0CGYjiFmQXKdtgvr0XBUH5w0qMadhWtDpELFurbQ/edit#gid=1906044958
18:35:16	From Vinny Ruia : https://github.com/ros-agriculture/lawn_tractor/pull/18
18:40:08	From Matt Droter : ROS 2 for the Jeston with docker https://developer.nvidia.com/blog/implementing-robotics-applications-with-ros-2-and-ai-on-jetson-platform-2/
18:46:03	From David Anthony : https://www.producer.com/2019/02/deeres-new-electric-tractor-tosses-the-battery/
18:46:31	From Doug Thorpe : https://www.youtube.com/watch?v=hMOkFqN1tC8
18:49:30	From Matt Droter : Electric tractor https://www.solectrac.com/
18:54:09	From Matt Droter : Simulator presentation https://youtu.be/lq0xQs77Mmc
18:57:51	From Doug Thorpe : https://github.com/ros-agriculture/lawn_tractor/tree/develop is the GitHub for the simulator stuff?

2 replies
Last reply 1 month ago
View thread

Sunday, November 22nd



rje1974

  7:02 AM
Hi, I was planning to have an informal meeting on Thursday this week to work on the simulator. This is for total newbies like me and we are going to start from scratch. The idea is to improve our handling in the SIM, everyone is invited and here it is allowed to "drink and drive"...
Cheers..
Tuesday, November 24th



ROS-A  7:00 PM
@channel [Meeting Reminder] ROS Agriculture meeting starts in an hour. Web meeting link: http://meet.ros-a.org Meeting ID is: 143104309 Open discussion / project review tonight.


ROS-A  9:19 PM
Notes from the community meeting:
18:07:16	From Matt Droter : https://github.com/ros-agriculture/tractor_sim
18:13:28	From Vinny Ruia : https://dev.to/jibinliu/how-to-persist-data-in-docker-container-2m72
18:36:04	From Doug Thorpe : Is this the wiki installation page that the tractor sim page refers to?
18:36:05	From Doug Thorpe : https://github.com/ros-agriculture/tractor_sim/wiki
18:36:48	From Matt Droter : Yes, that one has the servo and joystick.  We have a new docker container for the lawn tractor software.
18:54:12	From Matt Droter : RTK2go® is a community NTRIP Caster created to allow you to publish your GNSS correction streams for others to use with their NTRIP Clients.  http://www.rtk2go.com/

GitHub
ros-agriculture/tractor_sim
ROS Lawn Tractor simulator in docker container. Contribute to ros-agriculture/tractor_sim development by creating an account on GitHub.


DEV Community
How to persist data in docker container
How to persist data in docker container (47 kB)
https://dev.to/social_previews/article/49759.png

GitHub
ros-agriculture/tractor_sim
ROS Lawn Tractor simulator in docker container. Contribute to ros-agriculture/tractor_sim development by creating an account on GitHub.

Tuesday, December 1st



ROS-A  7:00 PM
@channel [Meeting Reminder] ROS Agriculture meeting starts in an hour. Web meeting link: http://meet.ros-a.org Meeting ID is: 143104309 Open discussion / simulator upgrades tonight.


ROS-A  9:35 PM
Notes from the community meeting:
18:01:32	From Vinny Ruia : https://en.wikipedia.org/wiki/Spring-tooth_harrow
18:10:22	From Matt Droter : https://store.dji.com/product/tello?gclid=CjwKCAiA8Jf-BRB-EiwAWDtEGjxdIpE5D2y6Kh5nxRLikylM8JcsZwHI22RY27250U-iGrcqucvf2xoCzxUQAvD_BwE
18:21:24	From Jeff Sampson : CORS correction server in Florida: https://www.fdot.gov/geospatial/fprn.shtm
18:24:26	From Juan Riva : http://rtk2go.com:2101/SNIP::MOUNTPT?NAME=trenquelauquen
18:32:52	From Juan Riva : http://monitor.use-snip.com/map
18:39:23	From Jeff Sampson : The FAQ for Florida CORS Correction server: https://www.fdot.gov/geospatial/fprnfaq.shtm#
18:48:46	From Vinny Ruia : so looks like I just need to create an account
19:03:44	From Juan Riva : https://play.google.com/store/apps/details?id=com.robotca.ControlApp&hl=es&gl=US
19:04:54	From Juan Riva : https://play.google.com/store/apps/details?id=com.schneewittchen.rosandroid&hl=es&gl=US
19:15:41	From Vinny Ruia : https://www.ros.org/reps/rep-0103.html
Thursday, December 3rd



Ilias  10:05 AM
https://www.redhat.com/en/open-source-stories/robots/breaking-the-wheel

redhat.com
How To Start a Robot Revolution: Part 1
Part 1 of our 5-part documentary about ROS (Robot Operating System). How ROS went from a side project to revolutionizing the world of robotics.



Ilias  10:29 AM
THis a very noie serie about ROS and robotics and the open source world


2

1


Monday, December 7th



mjcarroll  1:46 PM
FYI , there will be a Gazebo/Ignition community meeting happening tomorrow: https://community.gazebosim.org/t/ignition-community-meeting-december-2020-docker/742

Gazebo Community
Ignition community meeting: December 2020 (Docker)
Hi, community! We’re happy to announce our 3rd community meeting!

Date: 2020-12-08T19:00:00Z (UTC)

Place: Google Meet

Event: Calendar event

Topic: Ignition within Docker

Agenda: Everyone is welcome to add items to the agenda. As always, the meeting will be recorded and posted to the community meetings playlist on the GazeboSim YouTube channel. Be sure to subscribe to the Ignition community calendar to receive invitation...
Reading time
1 mins

Likes
2

Nov 30th
Tuesday, December 8th



ROS-A  7:00 PM
@channel [Meeting Reminder] ROS Agriculture meeting starts in an hour. Web meeting link: http://meet.ros-a.org Meeting ID is: 143104309 Open discussion / project review tonight.


ROS-A  9:08 PM
Notes from the community meeting:
18:05:45	From Juan Riva : https://github.com/ROS-Mobile/ROS-Mobile-Android
18:20:52	From Matt Droter : Command line visualizer https://www.npmjs.com/package/ros-blessed
19:00:20	From Jeremy Adams : https://rosindustrial.org/events/2020/12/8/ros-industrial-consortium-americas-community-meeting-dec-2020

GitHub
ROS-Mobile/ROS-Mobile-Android
Visualization and controlling application for Android - ROS-Mobile/ROS-Mobile-Android


npm
ros-blessed
A blessed ('curses') toolbox for ROS. Like rqt but for the command line.


ROS-Industrial
ROS-Industrial Consortium Americas Community Meeting - Dec 2020 — ROS-Industrial
A free community meeting for those interested in the latest happening in the ROS-Industrial Consortium Americas.


1 reply
15 days ago
View thread

Thursday, December 10th



rje1974

  7:25 PM
Hi, in 40 minutes we started the rviz meeting for novices by novices .. Luckily my family's farm is raining now, so I may not have electricity or internet; but if we have a little luck we will be able to work .. https://meet.google.com/oac-fjzd-rnw

meet.google.com
Meet
Real-time meetings by Google. Using your browser, share your video, desktop, and presentations with teammates and customers.

Friday, December 11th



rje1974

  1:24 PM
Hello everyone, We believe that writing better documentation and achieving better tutorials is the way to grow as a community. In today's lawn tractor meeting we were talking about this and how to do it. Among the options is readthedocs.org as a platform (used by moveit), does anyone have any opinion on this issue ...?

1


Tuesday, December 15th



ROS-A  7:04 PM
@channel [Meeting Reminder] ROS Agriculture meeting starts in an hour. Web meeting link: http://meet.ros-a.org Meeting ID is: 143104309 Open discussion / project review tonight.


ROS-A  9:03 PM
Notes from the community meeting:
18:34:19	From Matt Droter : -v /home/matt/ros/tractor_ws/:/home/tractor_ws
18:40:00	From Matt Droter : Lawn tractor simulator start files https://github.com/ros-agriculture/lawn_tractor/tree/master/docker
18:59:57	From Matt Droter : Homebrew Robotics Club - https://www.hbrobotics.org
What: Weekly informal ROS discussion
When: Tuesday evenings at 7 pm PST
Where: https://zoom.us/j/92376743464
19:00:27	From Doug Thorpe : https://github.com/ros-agriculture/lawn_tractor/wiki/Links

GitHub
ros-agriculture/lawn_tractor
Software for self driving lawn tractor. Contribute to ros-agriculture/lawn_tractor development by creating an account on GitHub.


GitHub
ros-agriculture/lawn_tractor
Software for self driving lawn tractor. Contribute to ros-agriculture/lawn_tractor development by creating an account on GitHub.

Friday, December 18th



Chouaib  4:39 AM
Here comes an interesting study from our institute (NIBIO) and  the Institute for Energy Technology (IFE) about the "Potential for replacing fossil energy by local PV energy for field and transport work in Norwegian farming". It takes in consideration the comparison of electrical, diesel, and hydrogen tractors, and give an insight about the real potential and possibilities to reduce Green House Gas (GHG) emission in agriculture:
https://nibio.brage.unit.no/nibio-xmlui/handle/11250/2720109

2


Tuesday, December 22nd



ROS-A  7:00 PM
@channel [Meeting Reminder] ROS Agriculture meeting starts in an hour. Web meeting link: http://meet.ros-a.org Meeting ID is: 143104309 Open discussion / project review tonight.


ROS-A  9:15 PM
Notes from the community meeting:
18:06:24	From Doug Thorpe : https://github.com/ros-agriculture/lawn_tractor/wiki
18:07:21	From Juan Riva : git clone https://github.com/ros-agriculture/lawn_tractor.wiki.git
18:07:59	From Doug Thorpe : Robot Builder Wiki https://roboticsknowledgebase.com/
18:18:29	From Matt Droter : https://github.com/ros-agriculture/lawn_tractor/wiki
18:31:53	From Juan Riva : https://drive.google.com/drive/u/0/folders/19LhkZiNeAoyKZX2OiOa8pUr3p2K_fKfV
18:49:21	From Sohin Shah : https://github.com/dting/slack-archive-viewer
18:56:59	From Sohin Shah : https://mikrotik.com/product/RBGroove52HPnr2
19:00:42	From Sohin Shah : You can also use high gain antennas: https://www.amazon.com/2-4Ghz-Antenna-Wireless-Wi-Fi-Router/dp/B077ZCD6VP/ref=sr_1_3?dchild=1&keywords=high+db+antenna&qid=1608692409&sr=8-3

