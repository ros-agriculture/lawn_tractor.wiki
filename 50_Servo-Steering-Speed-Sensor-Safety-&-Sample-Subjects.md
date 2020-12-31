Safe Servo Steering Speed Sensors Subjects from Slack 2018-2019 Archive.

Featured Content:

2019-04-17 20:13 = Who?s in charge of Mooseproofing?[![](https://files.slack.com/files-pri/T676UDNG3-FHN6LQ551/impracticalgentleislandwhistler-size_restricted.gif?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FHN6LQ551/impracticalgentleislandwhistler-size_restricted.gif?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

Note: In the below messages, which are in chronological order, I attempted to edit out banter, meeting notes, etc...  If one desires more context, the complete 2018-2019 archive is at https://github.com/ros-agriculture/lawn_tractor/wiki/40_Lawn_Tractor_Slack_7-15-2018_to_10-1-2019


2018-07-13 18:05 = Here is a variable speed library for servo motors. Haven't tried it yet <https://github.com/netlabtoolkit/VarSpeedServo>

2018-07-13 19:41 = Wheel encoder installation. <https://youtu.be/x86Nblft_n8>

2018-07-14 16:52 = Mounting the super servo for steering. <https://youtu.be/43mNTbJDsFk>

2018-07-14 17:36 = @ I don't have any secret. I would start with fabricating something out of wood or wire to get a basic model. Google returned a set of brackets that at least show how the servo can be connected to brackets (i.e. one angle at a time) <https://www.banggood.com/Universal-CNC-Mount-Holder-Bracket-For-Super200300500-Servo-p-1301367.html>?


2018-07-15 13:18 = @ I'm not sure if this was the book mentioned in the 1st <#CBQDL2GFP|lawntractor> meeting but if not it looks like a good ROS specific resource... "ROS Robotics Projects" by Lentin Joseph. Free for the next ~9 hrs. <https://www.packtpub.com//packt/offers/free-learning>

2018-07-15 21:11 = Step 1 and 2 instructions listed here are ready for review and edit. <https://drive.google.com/open?id=1G6VALYQ8-3vcwAyXlfypZ8CHbUbxiEgI>

2018-07-16 20:27 = First test of the steering servo: <https://youtu.be/-p37Jj6Jefg>

2018-07-16 20:30 = Will it still turn the wheels if the tractor is sitting on the ground?

2018-07-16 20:50 = Yes, it will turn. Sitting on the ground. Seems slower when it is on the ground.

2018-07-16 20:52 = I also assume you are running the servo on the tractor 12v battery. Maybe you said, but I don't recall.

2018-07-16 20:52 = Yes, it is running on 12v.

2018-07-16 23:02 = Had to find the right connector.[![](https://files.slack.com/files-pri/T676UDNG3-FBSK1GYH5/img_20180716_160109.jpg?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FBSK1GYH5/img_20180716_160109.jpg?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2018-07-17 21:10 = Great! What modifications are you carrying out?


2018-07-25 22:52 = New tutorial on how to read the reverse switch on a lawn tractor. <https://youtu.be/0oj1SRCK2XY>

2018-07-26 00:10 = Tutorial on testing a proximity sensor using a teensy. <https://youtu.be/X46IvMFlyTo>

2018-07-26 00:27 = Tutorial for controlling a linear actuator or motor with a L298N <https://youtu.be/764u6xBeG3g>

2018-07-26 00:28 = Tutorial for controlling a servo motor: <https://youtu.be/0uVjq88WQ6k>

2018-07-26 21:14 = Example of connecting a Teensy to a RaspberryPi and subscribing to /cmd_vel topic running on the RPi. <https://youtu.be/kuduS0S3wO0>

2018-07-27 10:09 = Installing Ros on Windows: 1) Download VMware Workstation, 2) Install VMware Workstation on Windows, mine is Wondows 10, 64bit OS, 3) Create Virtual Machine using VMware Workstation, 4) Download Ubuntu Operating Systemimage disc, 5) Install Ubuntu Operating System in the Virtual Machine and, finally, Download and install Ros.

2018-07-27 10:34 = Reminder... There is a weekly call at Noon (US ET) on the normal Zoom line <http://meet.ros-a.org/>

2018-07-27 14:15 = @ Have you already installed this? I found that I can use VirtualBox instead of VMWare. VirtualBox is a free license. I thought VMware required a paid license. We have installed both here but I was handed the license key for VMware.

2018-07-27 15:29 = Thanks Matt for the video. Is there any way of improving on the font size?

2018-07-27 15:31 = Yes, I have already installed but on a 30-trial. I was not aware of VirtualBox. Thanks for the Hint, I will cross over later

2018-07-27 15:38 = Thanks Matt for the servo motor tutorial. Thereis also one on: <https://dronebotworkshop.com/servo-motors-with-arduino/>. Your one is better.


2018-07-27 21:22 = Safety moment - Moose detector <https://www.youtube.com/watch?v=Ho8o92Ro-Ig>


2018-07-28 01:57 = If anybody is interested in the 1810-1001 Smartec EA50 Hydro Gear actuator, I search and found them from $156 to $370 if you don't look on eBay. I found a sheet with some info. <https://www.google.com/url?sa=i&rct=j&q=&esrc=s&source=images&cd=&cad=rja&uact=8&ved=2ahUKEwjWibbC2MDcAhXrrVQKHZwQBlAQ5TV6BAgBEAs&url=https%3A%2F%2Fwww.bibus.pt%2Ffileadmin%2Fproduct_data%2Fhydro-gear%2Fdocuments%2FHydro-Gear_Smartec_EDA-EDC_Brochure.pdf&psig=AOvVaw3ObaRqQR_Flap0ljuflJUh&ust=1532829261515883>

2018-07-28 15:24 = ~$150 - $200 range for the hydro gear seems like a great price. I didn't find them under $350.

2018-07-28 16:20 = Video on connecting the Delphi steering sensor to a Teensy using a voltage divider. The sensor output is 0-5 volts and we need to reduce the voltage to 0-3.3 volts. <https://youtu.be/tr7fDgb6tdE>

2018-08-03 16:00 = Steering test with joystick: <https://drive.google.com/file/d/13hljV8UF3h52sHSYjpBtIX3yI8M-N3u-/view?usp=sharing>[![](https://drive.google.com/file/d/13hljV8UF3h52sHSYjpBtIX3yI8M-N3u-/view?usp=sharing)](https://drive.google.com/file/d/13hljV8UF3h52sHSYjpBtIX3yI8M-N3u-/view?usp=sharing)

2018-08-03 17:16 = Hi guys! The name of the eDX MIT is: eDX MIT 6.302.0x - Introduction to Control System Design - A First Look. I will post the link in few minutes.

2018-08-03 17:17 = I meant MIT course...

2018-08-03 17:19 = Here is the link for the course: <https://courses.edx.org/courses/course-v1:MITx+6.302.0x+2T2016/course/>

2018-08-03 22:50 = As mentioned earlier in our weekly <#CBQDL2GFP|lawntractor> call. A potential use case for a small robot platform is to help move electric fences to support ?mob? (a.k.a . intensive) grazing. More info on intensive grazing in the attached videos: 1. Allan Savory Ted Talk: <https://www.ted.com/talks/allan_savory_how_to_green_the_world_s_deserts_and_reverse_climate_change> 2. New Zealand Video (?birthplace?): <https://www.youtube.com/watch?v=zymjPcYnadA> 3. Joe Salatin and Alan Savory <https://www.youtube.com/watch?v=iPOF9ijyhvM>

2018-08-04 18:23 = Joystick control of speed and steering:. <https://youtu.be/cBYSn6YIePU>

2018-08-06 17:15 = Some new tires for the lawn tractor?[![](https://files.slack.com/files-pri/T676UDNG3-FC4K5T2EB/tires.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FC4K5T2EB/tires.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2018-08-06 22:25 = Aggressive traction for undriven (front) wheels?

2018-08-12 02:04 = First walk of shame on the second teleop test.[![](https://files.slack.com/files-pri/T676UDNG3-FC6QZH68L/img_20180811_185703.jpg?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FC6QZH68L/img_20180811_185703.jpg?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2018-08-12 02:10 = That Super200 servo must have a lot more torque than I thought. If it can break your steering linkage... Just be thankful you didn't modify your car and have this happen at 70MPH. :slightly_smiling_face:

2018-08-12 02:10 = True. A bolt fell out causing the wheel to be free.

2018-08-12 02:11 = Locktite?

2018-08-12 02:31 = Yes, use the blue Locktite. If you have Harbor Freight it will cost ~$2. If not, it will cost ~$8 for REAL Locktite. <https://www.harborfreight.com/02-oz-removable-threadlock-96059.html>

2018-08-12 02:36 = Or just use lock washers, depending on the situation.

2018-08-12 23:04 = Adventures in bringing up a robot. There is a built in switch that lets the lawnmower know it is in reverse. The switch goes to ground when connected. I use that switch to set the sign on my encoder speed. Out testing today and suddenly the robot thinks it is going negative speed and goes full forward to try to match the cmd_vel. Installed a pullup resistor to the input line and it is working better. Side note: maybe a good idea to test the estop before each run.

2018-08-12 23:05 = Link to a good pullup resistor tutorial: <https://learn.sparkfun.com/tutorials/pull-up-resistors>

2018-08-13 00:38 = Floating Input Fiasco

2018-08-13 01:21 = You might also look into INPUT_PULLUP, which may or may not work on all variations of Arduinos. <https://www.arduino.cc/reference/en/language/functions/digital-io/pinmode/>

2018-08-14 20:35 = Anyone have a good way to tell if the motor is running. I start the motor with a relay but I have turned the motor off only to find that the starter is still running. A feedback sensor would be nice. Something like this sensor but for DC <https://www.sparkfun.com/products/11005> seems like it would work. Any ideas?

2018-08-14 20:35 = One article on reading the spark plug wire for RPM <https://kokoraskostas.blogspot.com/2013/12/arduino-inductive-spark-plug-sensor.html>

2018-08-15 11:25 = Yes, wrap a wire around the spark cable...and then condition its output.

2018-08-15 11:25 = Depending on the charging system, you might be able to infer it from battery voltage, too.

2018-08-15 11:27 = And you already know about putting an inductive sensor on an ouput shaft.

2018-08-15 14:47 = My John Deere Saber mower has an extra output from the alternator that should put out a low voltage AC waveform. I just looked at your wiring diagram, it only seems to have a single wire labeled "DC". You may be able to find the AC signals in front of the rectifier diodes. But you would have to dig into the engine. You can also glue a Hall effect next to your flywheel. The magneto magnets activate that as the flywheel turns. That is logic level and completely isolated from the rest of the electrical system.

2018-08-15 14:49 = You can also monitor the low voltage side of the mageto. But keep in mind that "low voltage" is a relative term. It will still have several hundred volts on it. And too much loading could affect your spark output.

2018-08-15 20:33 = Necessary?[![](https://files.slack.com/files-pri/T676UDNG3-FC9A0LFRQ/lawntractor.jpg?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FC9A0LFRQ/lawntractor.jpg?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2018-08-17 16:08 = Steer angle sensor installation: <https://www.youtube.com/watch?v=txrqMuz_Amk>

2018-08-17 16:18 = Steering motor <https://photos.app.goo.gl/7DAjzm4MFZVBxM7y9>

2018-08-17 19:56 = This week's lawn tractor meeting: <https://youtu.be/worz5Pvq6IA> You can view previous meetings on the youtube playlist: <https://www.youtube.com/watch?v=pfBVL7-ACHE&list=PL1VB67GrqH6yzzBiTXEttdoY954G64nuc&index=1> 00:13:59 Matt Droter : Steer angle sensor installation: <https://www.youtube.com/watch?v=txrqMuz_Amk> 00:40:48 Matt Droter : <https://www.amazon.com/gp/product/B01J5KZU8M/ref=oh_aui_detailpage_o00_s01?ie=UTF8&psc=1> 00:46:29 Jeff Sampson: <https://www.youtube.com/watch?v=cmOplaq8cHc> 00:58:08 Jeff Sampson: csgshop m8t - <https://www.csgshop.com/product.php?id_product=205> 01:02:41 Jeff Sampson: <https://www.u-blox.com/en/product/c94-m8p>

2018-08-18 01:16 = Here is a good tutorial for the ultrasonic sensor: <https://www.youtube.com/watch?v=wb0sTy_26XM>

2018-08-18 06:00 = That led me to another video where the guy claims the 2.0 version does not work as well as the original version. I ordered a couple and it turns out they are the 2.0 version. So I will find out when they show up... <https://www.youtube.com/watch?v=N42Y-QOqwtA>

2018-08-20 19:49 = First teleop test with new steer motor. Still have some bugs to work through and calibration. <https://youtu.be/Bh_9d-UHlOE>

2018-08-22 18:00 = New steer sensor using a potentiometer <https://drive.google.com/file/d/15E4DaWjHFEbbc8tKI0qYBFPAOLaleauK/view?usp=sharing>[![](https://drive.google.com/file/d/15E4DaWjHFEbbc8tKI0qYBFPAOLaleauK/view?usp=sharing)](https://drive.google.com/file/d/15E4DaWjHFEbbc8tKI0qYBFPAOLaleauK/view?usp=sharing)

2018-08-22 18:00 = <https://drive.google.com/file/d/1Ey6X9L_6ZI98awpEJ4npB1aL_7SIh598/view?usp=sharing>[![](https://drive.google.com/file/d/1Ey6X9L_6ZI98awpEJ4npB1aL_7SIh598/view?usp=sharing)](https://drive.google.com/file/d/1Ey6X9L_6ZI98awpEJ4npB1aL_7SIh598/view?usp=sharing)

2018-08-22 18:01 = Learning to drive with a joystick <https://youtu.be/-RF8hOKg6WU>

2018-08-22 19:26 = That works great! But most people wouldn't immediately attach a trailer for initial testing. Or are you planning to ride in the trailer to control it?

2018-08-22 19:29 = I see your rubber hose is taking a beating. Maybe try for better alignment. Or maybe find a metal u-joint to couple the two. <https://www.ebay.com/sch/i.html?_from=R40&_trksid=p2380057.m570.l1311.R2.TR2.TRC0.A0.H0.X3%2F4%22+univesal+.TRS0&_nkw=3%2F4+universal+steering+joint&_sacat=0>[![](https://drive.google.com/file/d/1Ey6X9L_6ZI98awpEJ4npB1aL_7SIh598/view?usp=sharing)](https://drive.google.com/file/d/1Ey6X9L_6ZI98awpEJ4npB1aL_7SIh598/view?usp=sharing)

2018-08-22 21:11 = Here is your next trailer: <https://www.youtube.com/watch?v=XGWVRDu3r9c>

2018-08-23 02:37 = <https://www.mowersdirect.com/stories/217-How-to-Pick-the-Perfect-Tow-Behind-Mower.html>

2018-08-23 03:36 = Here is an interesting site I found today: <https://www.mowbotix.com/> And I was watching this video and thought that they need better low speed control. <https://www.youtube.com/watch?time_continue=3&v=WfH2YJvONDw> Maybe it is hader than I think. I guess I better get a lawn tractor (or a mini-tractor) running to find out.

2018-08-23 20:31 = I tried my version 2.0 sensor. It doesn't work reliably. (Just like the video said.) After much digging I found the solution where a guy said he managed to decipher the Chinese data sheet. <https://forum.arduino.cc/index.php?topic=474759.15> He said you need to have the trigger pulse wider than 10us. He set his to 20us. I set mine to 30us. It works now. I also found these cheaper here: <https://www.makerfabs.com/index.php?route=product/product&product_id=408> <https://www.makerfabs.com/index.php?route=product/product&product_id=185> I don't know anything about this company, or if they even exist...

2018-08-27 01:28 = I have been working on getting GPS waypoint navigation running on my local machine by trying to build the same packages used in <https://www.youtube.com/watch?v=cmOplaq8cHc> ROS Extra Class: How to use GPS to do autonomous robot navigation? Key commands that work: $ roslaunch husky_gazebo husky_playpen.launch # launches husky in gazebo $ roslaunch outdoor_waypoint_nav outdoor_nav_sim.launch # launches the navigation system $ rosrun keyboard_control key_teleop.py # launches special teleop which save gps coordinates function. This works without issue. Waypoints are saved in points_sim.txt The problem occurs when I try to reproduce the recorded trajectory using $ roslaunch outdoor_waypoint_nav send_goals_sim.launch The error I get is: process[outdoor_waypoint_nav/gps_waypoint-1]: started with pid [10148] [ INFO] [1535332843.228875640]: Initiated gps_waypoint node [ INFO] [1535332848.833419213, 4059.350000000]: Waiting for the move_base action server to come up [ INFO] [1535332854.115008851, 4064.350000000]: Waiting for the move_base action server to come up [ INFO] [1535332859.466676734, 4069.350000000]: Waiting for the move_base action server to come up [ERROR] [1535332864.850713289, 4074.350000000]: move_base action server did not come up, killing gps_waypoint node... Not sure what is going on here. My suspicion is part of the total set of packages used in Robot Ignite Academy has not been replicated completely on my local machine. It was not a simply git clone to replicate that environment. Any thoughts?

2018-08-27 05:59 = Is there something you can point me to? Is there a git hub? Or is it only through Construct?

2018-08-27 11:04 = Thx @, it is not ideal, but I copied my catkin_ws and put it here: <https://drive.google.com/open?id=1Sl62wvuraKJXg75un6jaN6V6m-P_Xgp3> The rough instructions I wrote to get to this point are here: <https://drive.google.com/open?id=190pGznpTlkff7ueTal10SqezChD0P6RssSFPbEpFjmw> The Construct project does not seem available any longer so I am trying to piece together the example from previously copied files.[![](https://drive.google.com/open?id=1Sl62wvuraKJXg75un6jaN6V6m-P_Xgp3)](https://drive.google.com/open?id=1Sl62wvuraKJXg75un6jaN6V6m-P_Xgp3)[![](https://drive.google.com/open?id=190pGznpTlkff7ueTal10SqezChD0P6RssSFPbEpFjmw)](https://drive.google.com/open?id=190pGznpTlkff7ueTal10SqezChD0P6RssSFPbEpFjmw)

2018-08-27 15:44 = @ I can access both references. I will take a look at this tonight.

2018-08-29 16:28 = Front end loader for lawn tractor <https://www.youtube.com/watch?v=ArWZ9emL550>


2018-09-12 16:12 = Big thanks to @ for stopping by the ROS-A community meeting. Check out his robotic lawn mower project: <https://sites.google.com/view/power-chair-robot-lawnmower/home>

2018-09-12 16:27 = @ I looked through your lawn mower project. Do you have any details (or suggestions) as to how you connected your encoders to the back of your wheel chair motors?

2018-09-12 18:03 = @ Oh, I see on this page you have details about the encoders. <https://sites.google.com/view/power-chair-robot-lawnmower/home> I will read through that and get back to you if I can't figure it out.

2018-09-12 18:11 = I would be happy to help where I can.

2018-09-14 15:15 = Updated workspace for the RDS outdoor simulation class from the Robot Ignite Acadamy (<https://www.youtube.com/watch?v=cmOplaq8cHc>). <https://rds.theconstructsim.com/tc_projects/use_project_share_link/81605b29-4f1c-4c6f-9d3d-7a0647f8215c>

2018-09-14 15:37 = Here is a video tutorial on how to install a ROSject on your local machine: <https://www.youtube.com/watch?v=cxKotvnteUs>


2018-10-12 22:55 = The horizon sensor looks interesting. The results from these gyro's seem to be pretty good for holding a heading <https://www.amazon.com/FUTABA-GYRO-GYC440-00107112-1-steering/dp/B01G81JS70>

2018-10-19 17:19 = I used the same harness connector to tie into the OEM harness: <https://drive.google.com/file/d/1DukosNzjYtgAMJQrumDiCKa8J1VHnSwP/view?usp=sharing>[![](https://drive.google.com/file/d/1DukosNzjYtgAMJQrumDiCKa8J1VHnSwP/view?usp=sharing)](https://drive.google.com/file/d/1DukosNzjYtgAMJQrumDiCKa8J1VHnSwP/view?usp=sharing)

2018-10-19 17:20 = <https://drive.google.com/file/d/178ldXn8O7HqgmGkuNzec7NL9DkRWOzBv/view?usp=sharing>[![](https://drive.google.com/file/d/178ldXn8O7HqgmGkuNzec7NL9DkRWOzBv/view?usp=sharing)](https://drive.google.com/file/d/178ldXn8O7HqgmGkuNzec7NL9DkRWOzBv/view?usp=sharing)

2018-10-19 17:20 = <https://drive.google.com/file/d/10TGBXgLiGA7aRnQnVTfYORV74Pndf-I5/view?usp=sharing>[![](https://drive.google.com/file/d/10TGBXgLiGA7aRnQnVTfYORV74Pndf-I5/view?usp=sharing)](https://drive.google.com/file/d/10TGBXgLiGA7aRnQnVTfYORV74Pndf-I5/view?usp=sharing)


2018-10-23 16:20 = Here is a tutorial on the wheel encoder setup. <https://youtu.be/X46IvMFlyTo>

2018-10-25 14:00 = My second mini-tractor. I have decided to call it "Sammy". It is a smaller version of our DAVIS project. "Danfoss Autonomous Vehicle Integration System" So it will henceforth be called "Sammy Davis Jr."[![](https://files.slack.com/files-pri/T676UDNG3-FDN9U641Y/dscn0347.jpg?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FDN9U641Y/dscn0347.jpg?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2018-10-25 14:02 = Steering detail.[![](https://files.slack.com/files-pri/T676UDNG3-FDN9WRDV0/dscn0351.jpg?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FDN9WRDV0/dscn0351.jpg?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2018-10-25 16:56 = @ Cool, are you planning to use rack-pinion set to steer or just a simple links to steer knuckle joint (sort of) at one of ends?

2018-10-25 17:52 = It will probably end up with some kind of linear actuator driving a single side. The biggest problem will be getting it to turn the wheels fast enough.


2018-12-07 23:11 = Tutorial for the lawn tractor disassembly: <https://youtu.be/iB0HFUru0Gk>

2018-12-08 17:37 = Installed the new Ujoint today.

2018-12-08 18:01 = @ very cool. How did you connect the steering gear to the u-joint?

2018-12-08 18:02 = Right now it is a friction fit. Going to test it out then weld.

2018-12-08 18:03 = The shaft is a bit bigger than the hole so I had to grind down the shaft. I made a little bit of a taper then hammered it in.

2018-12-08 18:04 = Motor just barely fits under the top plate

2018-12-08 19:04 = Ok @ Now what?[![](https://files.slack.com/files-pri/T676UDNG3-FEQCZ5XPG/image_from_ios.jpg?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FEQCZ5XPG/image_from_ios.jpg?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2018-12-08 19:26 = Awesome! There is a bolt on the bottom of the mower to release the shaft.

2018-12-08 19:27 = I have also removed the brake lock piece.

2018-12-08 19:35 = Also, check the motor and u-joint spacing and where you are going to attach the mounting bracket.

2018-12-08 20:32 = The disassembly tutorial is quite handy. Thanks Matt.

2018-12-08 23:57 = I was playing around in the electrical box today and the USB connector for the Teensy broke off. This will need to be reinforced or solder the USB cable to the back of the Teensy.[![](https://files.slack.com/files-pri/T676UDNG3-FEQESKP38/teensy_usb_connector.jpg?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FEQESKP38/teensy_usb_connector.jpg?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2018-12-09 03:04 = @ - this might be helpful. <http://www.revrobotics.com/rev-41-1214/>

2018-12-10 20:31 = There is another (better?) way to solve that problem. Don't just wad up your cables and cram everything in a box that is too small. :slightly_smiling_face: If you would mount your Raspberry Pi and your Teensie to a plate then you won't have the stress on your USB connectors. (Unless you then cram that into a rats nest in a box.) You could mount your motor driver board to another plate and stack that above or below your RPi/Teensie plate with standoffs.


2019-01-03 23:45 = Getting closer on modelling a steering motor mount. Bottom brackets are a few mm's off.[![](https://files.slack.com/files-pri/T676UDNG3-FF63D2L0K/image.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FF63D2L0K/image.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)


2019-01-07 17:06 = Here is the first user video I have seen with the F9P Ardusimple board. He is not always right about what he says, but it is good to watch the device in action: <https://www.youtube.com/watch?v=xwdITpjvuoA>

2019-01-10 01:46 = Finally burned up the linear actuator for throttle on the lawn tractor today. Would be nice to have an aftermarket motor to bolt on. Something like this <https://flipmfg.com/products/204013?CATARGETID=120037430000009755&CADevice=c&gclid=EAIaIQobChMI8fOCmYvi3wIVWFuGCh2w_gYVEAQYAiABEgLMzPD_BwE> @ did you have a prototype of a unit?

2019-01-10 03:20 = What do you mean "prototype of a unit"?

2019-01-10 03:39 = Are you sure you burned up the motor and not the driver board?

2019-01-10 16:01 = Good question. The speed control has been getting worse. If I command full forward the actuator will only go about 3/4 of the way. It takes about 5kg to start moving the throttle lever then goes up to 20kg at the end. It has been degrading over time.

2019-01-10 16:07 = A quick way to test the actuator would be to connect it directly to the battery. Speaking of batteries, have you been keeping track of your battery? If you have the cheap lawn tractor battery it may not be up to the task. Also the charging system may not be keeping the battery charged. I assume they didn't expect a lot of add on electrical gadgets. Maybe check the battery voltage with the tractor not running. Then start the tractor and check the voltage. Then activate the linear actuator and see if the battery voltage drops.

2019-01-10 16:31 = Found the part number: hydro-gear ea50 part number 1810-1001 <https://www.bibus.es/fileadmin/product_data/hydro-gear/documents/Hydro-Gear_Smartec_EDA-EDC_Brochure.pdf>

2019-01-10 16:43 = Oh, that is what you were looking for?:slightly_smiling_face:

2019-01-10 17:06 = Haha, it looks like a rugged solution. Might last longer than an actuator.

2019-01-11 18:43 = There are two pots that can be adjusted on the SuperServo's. One is for range and one is for speed. <https://www.youtube.com/watch?v=_f3m2cNWxoY> It doesn't look like there is a way to adjust the default center position.

2019-01-12 18:49 = One thought on a fail-safe for the servo is to use a Arduino Pro Mini to read the incoming PWM signal and then pass it though if it exists. If not, then send in the Neutral position for the transmission.[![](https://files.slack.com/files-pri/T676UDNG3-FFC69QC20/superservo200.jpg?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FFC69QC20/superservo200.jpg?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-01-12 19:02 = That would work. But how is that better than depending on your main Teensy board to provide the signal? I guess the extra board is less likely to to get confused since it has less software on it. You do need to guarantee that the connection (from whichever board you chose) to the servo can't come loose. Also, adding the Arduino Pro Mini will give you level translation from 3.3V to 5V if that helps. You could also power the Pro Mini from the same supply as the servo. That guarantees if the servo is powered that it will always have the neutral position if no input exists. I was originally thinking of some kind of 555 timer solution, but the Arduino is much more flexible. They might even sell an off-the-shelf solution if you know what to search for. But... You should verify the servo can mechanically do the job first. I'm curious, I will check...

2019-01-12 19:05 = There is apparently something similar. But I didn't research any of them: <https://www.google.com/search?q=servo+fail+safe>

2019-01-12 19:48 = Have you removed the linear actuator yet? I was really hoping to hear how the actuator works if connected directly to the battery.

2019-01-12 20:31 = Here is a video of the test results. <https://youtu.be/ib1498VKeJ4>

2019-01-12 20:51 = I assume the first part is direct to the battery. It appears to be working okay (other than a slight misalignment problem). Assuming the second part is the motor driver, I see it is doing lots of chattering and randomly quits completely. That could be due to the logic level of 3.3V from the Teensy and the L298 may want 5V logic level. Or the L298 may have an over current and/or over temp. I don't remeber if the L298 is that smart. But I recall it is only rated at 2A continuous.

2019-01-12 21:55 = When I first installed the actuator it would go full forward and full back. The other day it would only go about 60%. It could be requiring more amps than the L298 can provide now.

2019-01-13 01:08 = I tested this layout powering the Mini from the Servo 5 volt line. If the servo is powered up before an input signal it will go to the default position defined here: <https://gist.github.com/droter/50cd4e0affc4a6071945a8c68b975629> Otherwise it will just pass the input signal along to the servo.[![](https://files.slack.com/files-pri/T676UDNG3-FFBM1604Q/superservo.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FFBM1604Q/superservo.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-01-13 01:29 = I don't want to be too picky, but "I tested this layout powering the Mini from the Servo 5 volt line" doesn't match your diagram. Or is that little rectangular thing the connector on your giant servo?

2019-01-13 01:32 = +1 I tried to get the image of the servo electronics into Fritzing but it is a bit more complicated than adding the jpg. Yes, the three pin is actually on the servo board inside. The mini goes inside of the servo case.

2019-01-13 01:34 = I used the 5 volt and ground from the "Analog input voltage interface" holes on the servo board picture

2019-01-13 01:36 = Then inside of the servo case I cut the White signal line and connected the input to in 2 and the output to pin 5.

2019-01-13 01:37 = That is sweet if the Arduino fits inside of the servo case. One less thing that has to be mounted somewhere.

2019-01-13 01:40 = You may want to put a pull-up or pull-down resistor on the servo input to the Arduino. Then you won't have a noisy floating input if it is not connected to the Teensy. Or maybe you can figure out how to enable pull-up or pull-down on the Arduino pin in the setup function.

2019-01-13 01:45 = Great point about the pull-down resistor.

2019-01-13 02:10 = Added a 10K ohm pull-down resistor to the input line.[![](https://files.slack.com/files-pri/T676UDNG3-FFC8P7X4L/safeservo.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FFC8P7X4L/safeservo.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-01-13 02:15 = How do you plan to set the centering? Do you plan to reprogram the board after everything is mounted? Or is the threaded rod going to allow adjusting the centering. Another option is to add a pot to an analog input and then you can turn the pot to set it.

2019-01-13 02:23 = Reprogram after mounting for the major adjustment. Right now you have to tear open the case to reprogram. Not the easiest. The neutral position is relatively large.

2019-01-14 21:29 = RTK Fix with <https://www.ardusimple.com> base and rover.[![](https://files.slack.com/files-pri/T676UDNG3-FFDEX85U2/rtk_fix.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FFDEX85U2/rtk_fix.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-01-14 21:29 = It looks like it drops out of RTK a few times over 15-20 min of testing.[![](https://files.slack.com/files-pri/T676UDNG3-FFESSR9JS/rtk_fix_overtime.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FFESSR9JS/rtk_fix_overtime.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-01-14 21:30 = Both the base and rover are stationary.

2019-01-14 21:33 = so strange

2019-01-14 21:36 = What is your distance between your base and rover?

2019-01-14 21:38 = A few inches less than 12. The plot in the top left is Alt. Should have used Lon

2019-01-14 21:40 = Also I don't have a ground plane under the antenna.

2019-01-14 21:44 = I don't know what HAE is. I was using the chart selections for "Position ECEF X", for example.

2019-01-14 21:52 = Reset the database and changed to ECEF X Was able to hold fixed and float over the last 15 min.[![](https://files.slack.com/files-pri/T676UDNG3-FFEH2JH55/rtk_fixed_float.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FFEH2JH55/rtk_fixed_float.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-01-14 22:02 = It seems like there be a chart type for "Fix". But I don't see one. Either that or there may another way to plot fix type over time.

2019-01-14 22:09 = It held to within about 5 cm then switched to float and started to drift. The gps hop.[![](https://files.slack.com/files-pri/T676UDNG3-FFCPNHQPJ/gps_hop.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FFCPNHQPJ/gps_hop.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-01-14 22:13 = You may want to try Al's big antennas. Assuming they terminate in an SMA connector. I was getting more gain with the bigger antenna than the OEM antenna that came with my F9P.

2019-01-14 22:15 = Good idea. It will be interesting to see if there is a difference. Ordered a TNC to SMA connector today.

2019-01-14 22:32 = An hour of data and only one hop. Most of the time it holds to within 5cm. Hopefully, Robot_Localization will help take out the hops.[![](https://files.slack.com/files-pri/T676UDNG3-FFEJ0S90X/one_hour.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FFEJ0S90X/one_hour.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-01-14 22:34 = Did you get the polarities right? I found way more wrong ones that right ones.

2019-01-15 01:24 = For anyone interesting in simulation of lawn tractor, pl use this repo - <https://github.com/ros-agriculture/ros_lawn_tractor>

2019-01-15 01:28 = Agree, I have to look at the ends multiple times to figure out which one is which. Figure male/female would be clear enough.

2019-01-15 01:30 = For reference: <https://www.amazon.com/gp/product/B06ZZG3N5N>

2019-01-15 01:36 = Also wanted to share - as a part of next steps on this repo, we are working on a use case where we can navigate lawn-tractor from point A to point B in a straight line

2019-01-15 01:42 = in Matt's words -- _One approach we have talked about is sending the A/B line waypoints to a path planner then we take in the line and use a pure pursuit algorithm with look ahead to pick points along the line and then send them into move_base until we reach the final waypoint. Dubins Paths were mentioned as the way to generate the line_

2019-01-15 01:45 = so as a part of poc, i tried following steps

2019-01-15 01:45 = workflow - get starting point pose and end point pose and turning radius pass to dubin's path method retrieve list of x, y and yaw create list of lists, enumerate if needed use list as waypoints generated

2019-01-15 01:48 = waypoints generated via Dubins path algorithm[![](https://files.slack.com/files-pri/T676UDNG3-FFDM7NRC7/waypoint_generated.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FFDM7NRC7/waypoint_generated.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-01-15 01:49 = x, y plotted[![](https://files.slack.com/files-pri/T676UDNG3-FFE23B8AJ/x_y_plotted.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FFE23B8AJ/x_y_plotted.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-01-15 01:50 = find python program at <https://github.com/AtsushiSakai/PythonRobotics/tree/master/PathPlanning/DubinsPath>

2019-01-15 01:57 = however when these waypoints are fed to move_base (SimpleActionServer implmentation - <http://wiki.ros.org/move_base>), it will not produce continuous movement as lawntractor will stop at each waypoint along the way - this is not a desired outcome

2019-01-15 02:01 = we are looking for options here, for example, one option is to use pure pursuit planner - please chime in if you have other options in mind or know any ROS library that can be utilized/leveraged or know of any Python implementation at github/bitbucket (open source)

2019-01-15 02:06 = I believe if you switch way points before you get to it then it won't stop. So drive towards the second closest waypoint and switch waypoints when you get to the closest one.

2019-01-15 02:14 = Yes, that can be a one of the options by switching it prior to reaching it

2019-01-15 02:15 = also, Matt mentioned of using two controllers, i guess to produce continuous movement

2019-01-15 15:37 = Robotnik has a pure_pursuit planner. Here is a script file using their planner <https://github.com/RobotnikAutomation/agvs/blob/hydro-devel/purepursuit_planner/scripts/purepursuit_planner/purepursuit_client.py> There may be others.

2019-01-16 22:06 = I used the survey grade antenna on the base station. I let the base station run for 30 min before connecting the rover. Results after 15 min. Note the outside circle is 2.5cm.[![](https://files.slack.com/files-pri/T676UDNG3-FFFF6105R/survey_grade_ant.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FFFF6105R/survey_grade_ant.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-01-16 22:09 = @ How did you get the deviation window to zoom in past 1m? I need that right now (for my Novatel)

2019-01-16 22:10 = Lower left corner of the deviation map window there is a property box that lets you put in a number.

2019-01-16 22:13 = Hah! he says. That is exactly what I needed. This is what the Novatel Smart7 looks like after I zoom in. This is using there satellite based correction service.[![](https://files.slack.com/files-pri/T676UDNG3-FFES83W2C/2019-01-16_16_11_12-greenshot.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FFES83W2C/2019-01-16_16_11_12-greenshot.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-01-16 22:17 = are you getting data at 20hz?

2019-01-16 22:21 = I have it set to 10hz. But it says it will go to 20hz. I think it may have taken about an hour to become that accurate. It got better the longer I let it sit.

2019-01-16 22:29 = Dropped into float for about 5 min. The big jump is when it dropped to 3d and back to fixed.[![](https://files.slack.com/files-pri/T676UDNG3-FFESMU1FS/hop.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FFESMU1FS/hop.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-01-16 22:29 = If you order more antennas, keep in mind that other link I found appears to be basically the same antenna and comes with a cable and a magnetic base and is $3 cheaper. <https://www.ebay.com/itm/GPS-Beidou-GLONASS-Mushroom-Head-GPS-Antenna-BT290/372406093341?hash=item56b522061d:g:n74AAOSw89JbeAUO:rk:1:pf:0>

2019-01-16 22:41 = I also added the two radio transceivers from the SwiftNav eval kit to my Novatel setup. My receiver is on top of my car with one radio. I am at my desk with the other radio and I am running uBlox ucenter software to watch it run. And the temperature outside is currently 20F outside.:slightly_smiling_face:

2019-01-16 22:57 = Reported float and drifted almost 5 meters from the fixed position.[![](https://files.slack.com/files-pri/T676UDNG3-FFF1T7CDP/float.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FFF1T7CDP/float.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-01-16 23:07 = You may want to run your data logger (the red button). Turn it on for about a minute and view the file to see what is in it. I thing it dumps everything the GNSS receiver is sending. Then you can go back and see what was happening when it drops to float. Also note if you hear airplanes going over. And note if anything blocks the view between your two xbee radios. Like a person or a deer. It could be either satellite reception or radio reception that is causing problems.


2019-01-18 18:19 = servo hardware[![](https://files.slack.com/files-pri/T676UDNG3-FFHGHEM18/img_20190118_121635.jpg?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FFHGHEM18/img_20190118_121635.jpg?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)


2019-01-22 22:06 = There appear to be other ROS drivers. Here is one for instance: <http://wiki.ros.org/ublox>

2019-01-22 23:02 = If you are running the standard driver, try going to this code: <https://github.com/ros-drivers/nmea_navsat_driver/blob/master/src/libnmea_navsat_driver/checksum_utils.py> and where it says if len(split_sentence) != 2: #No checksum bytes were found... improperly formatted/incomplete NMEA data? return False try printing out the length. If it is 3 then it is probably counting an extra CR character.


2019-01-23 01:02 = Thanks for your help Jeff[![](https://files.slack.com/files-pri/T676UDNG3-FFLBUJRV1/easy.gif?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FFLBUJRV1/easy.gif?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)


2019-01-24 02:37 = Sharing Pure Pursuit repos that i found useful -

2019-01-24 02:37 = <https://github.com/larics/pure_pursuit>

2019-01-24 02:38 = <https://github.com/arimb/PurePursuit>

2019-01-24 02:39 = <https://github.com/Singh-sid930/a_stars_pure_pursuit>

2019-01-24 02:41 = <https://github.com/swatbotics/pure_pursuit_inclass>

2019-01-24 02:42 = <https://github.com/maxwellpettit/PythonRobot>

2019-01-24 02:42 = <https://github.com/russellmsilva/KUKA-robot-optimization-and-navigation>

2019-01-24 02:56 = *larics/pure_pursuit* and *Singh-sid930/a_stars_pure_pursuit* - noteworthy repos (and ROS package) although I recommend going through all


2019-01-25 13:55 = Interesting read addressing requirements for a navigation system <https://github.com/ros-planning/navigation2/blob/master/doc/requirements/requirements.md>

2019-01-25 17:45 = Notes from the lawn tractor meeting: 11:20:06 From Matt Droter : ROS 2 Navigation <https://github.com/ros-planning/navigation2/blob/master/doc/requirements/requirements.md> 11:21:27 From Jeff Sampson : Other comments on updating the standard navigation stack: <https://roscon.ros.org/2018/presentations/ROSCon2018_PlanningToPlan.pdf> 11:22:27 From Jeff Sampson : <https://vimeo.com/293314190> 11:24:02 From Jeff Sampson : <https://vimeo.com/292702885> 11:31:08 From Jeff Sampson : Integrating GPS and IMU to form INS:<https://vimeo.com/293538067> 11:31:36 From Jeff Sampson : <https://vimeo.com/293538067> 11:31:46 From Jeff Sampson : <https://roscon.ros.org/2018/presentations/ROSCon2018_INSNavstack.pdf>


2019-01-26 00:49 = Hey, I just found something. On this page: <https://www.ardusimple.com/simplertk2b/> It says: "Ready for SSR correction services Get worldwide coverage over the air corrections to achieve amazing centimeter level accuracy without the need of a base station". I think this is what SwiftNavs Skylark service will broadcast. If you can find an Internet site publishing this for free you may able to use this instead of RTK corrections. But it would have to be tracked down to see if my speculations are true. Here is some more info on the technique: <https://rtklibexplorer.wordpress.com/2018/05/08/using-ssr-corrections-with-rtklib-for-ppp-solutions/>

2019-01-26 01:05 = Although this PDF says "The module can be upgraded to support future SSR-type correction services suitable for mass market penetration.". So maybe it is not available yet. <https://www.u-blox.com/.../ZED-F9P_ProductSummary_%28UBX-17005151%29.pdf>

2019-01-26 21:05 = Pro Mini reading in transmission control signal. I am getting jumps on the input control signal causing the servo to move. This test is just showing a steady output from the tractor controller to the servo. Three states neutral, full forward and reverse.[![](https://files.slack.com/files-pri/T676UDNG3-FFPTEGN68/jumps.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FFPTEGN68/jumps.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-01-26 21:17 = Also, getting them with the engine off.[![](https://files.slack.com/files-pri/T676UDNG3-FFPAKTEL8/jumps_engine_off.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FFPAKTEL8/jumps_engine_off.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-01-26 21:28 = First, make sure your servo control wires are not bundled together with the servo power wires. You may have to put a level translator between the Teensy (3.3v) and the Pro Mini (5v). If you have parts lying around, you can use a 74ls or 74hc part to convert from 3.3v to 5v. I don't know how well the Pro Mini does with 3.3V inputs. You may have to play with the grounds in your circuitry on case you have ground loops causing the noise. Is your big steering motor connected? If so you may want to disable that to see if that is causing noise in your electrical system. Oh, I just looked at your plots. I see it is pulse width value vs. time. Maybe disconnect both servo power and steering power and do the same test with the engine off. This should eliminate all electrical noise sources. If you are still getting those drop outs I would question your Teensy code.

2019-01-26 21:31 = Good thoughts. I have the 3.3v version of the Pro Mini. I did disconnect the steering motor but haven't tried with the servo power off.

2019-01-26 21:38 = Looking at your plots again it looks like your pulse width measurment code has a problem. Maybe you are missing interrupts. Or more likely the interrupt is triggering from electrical noise and the code is not doing what you want. I'd have to look at the code again to see how you are handling the width counting. (Let me go track back through the posts to find your code...)

2019-01-26 21:39 = No jumps with the servo motor and steering motor off.[![](https://files.slack.com/files-pri/T676UDNG3-FFPTN5U5A/servo_off.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FFPTN5U5A/servo_off.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-01-26 21:47 = As far as code. You may have a problem with reading micros() and subtracting the previous value. If you get a rollover on micros then you mat get a massively large or small number. But as clean as this plot looks that may not be a problem. At least not your immediate problem.

2019-01-26 21:52 = So try separating the servo control and power leads. You might try putting a big capacitor on your main electrical power. Maybe in several places. Probably close to the servo where you have it wired in. If you can't calm it down that way you may need to put a low pass filter on your servo control signal between the Teensy and the Pro Mini.

2019-01-26 22:01 = Agree, need to separate the motor power from the circuit power.

2019-01-26 22:44 = Maybe some Ferrite Core Cord Rings for the motor power lines? <https://www.amazon.com/Ferrite-Noise-Filter-Cable-3-5mm/dp/B01N0AV746/>


2019-01-29 22:19 = Reran separate power to the motors. Same noise on all sensors. Found this article on ground loops. Going to try to separate out the grounds next. <http://robotsforroboticists.com/grounding-avoiding-ground-loops/>

2019-02-01 03:45 = Call to collaborate -- ROS package *ros_lawn_tractor* github repo - planning for release 0.2.0, pl find further detail in attached pdf document

2019-02-01 03:47 = ros_lawn_tractor package, planning release of version 0.2.0 [![](https://files.slack.com/files-pri/T676UDNG3-FFUFNL81W/ros-a_planning_01312019.pdf?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FFUFNL81W/ros-a_planning_01312019.pdf?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)



2019-02-02 17:59 = Added document to GDrive as Doc so we can edit and add comments. <https://docs.google.com/document/d/1xEv5cN9efXUHNtAEJnFgKFeGHnYWLcsFHTCI6nQKX8g/edit?usp=sharing>[![](https://docs.google.com/document/d/1xEv5cN9efXUHNtAEJnFgKFeGHnYWLcsFHTCI6nQKX8g/edit?usp=sharing)](https://docs.google.com/document/d/1xEv5cN9efXUHNtAEJnFgKFeGHnYWLcsFHTCI6nQKX8g/edit?usp=sharing)

2019-02-02 18:22 = Added tracking sheet for Risks and Hazards for the lawn tractor. If you think of any please add them to the list. <https://docs.google.com/spreadsheets/d/1RvFk6FW-q0q8g9VHkWCMJwznVZEE5CR_VzM7WM_32kA/edit#gid=0>[![](https://docs.google.com/spreadsheets/d/1RvFk6FW-q0q8g9VHkWCMJwznVZEE5CR_VzM7WM_32kA/edit#gid=0)](https://docs.google.com/spreadsheets/d/1RvFk6FW-q0q8g9VHkWCMJwznVZEE5CR_VzM7WM_32kA/edit#gid=0)

2019-02-05 19:08 = This person has already done it with teb_local_planner, It looks like a differential drive robot, I wonder how teb would handle a car like robot. <https://www.youtube.com/watch?v=8A9Dcxl0EAU&feature=youtu.be>

2019-02-06 01:14 = This looks similar to the Auburn Automow planner Here is a demo. <https://youtu.be/Nt59FJ8Haz4?t=2667>

2019-02-06 01:19 = This planner will return the start and stop point for each row. These are move_base goals. The local planner will drive your vehicle to reach each of these goals. If your planner is setup for a carlike vehicle then it will try to plan a path to each of these goals using a carlike model.

2019-02-06 16:29 = My Super200 servo finally showed up. It certainly is a cute little thing.

2019-02-06 16:35 = You don't need to power the red wire on the pwm input. Not sure why but that is connected to 5 volts already.

2019-02-06 16:38 = That is a "battery eliminator" feature. So you can plug the servo directly into an R/C receiver and it powers the receiver. No need for extra batteries. But it is good to be aware of.


2019-02-08 18:35 = Here is a video on putting diodes on relays: <https://www.youtube.com/watch?v=LXGtE3X2k7Y> This article has the same pictures as the meeting post but may just be discussing RF emission: <http://www.recentscientific.com/sites/default/files/2485.pdf> Another simple tutorial on small motors: <https://www.pololu.com/docs/0J15/9> I expected to find better info, maybe I just need to look harder.

2019-02-08 19:01 = Various places mention that you should twist the motor leads between the motor driver and the motor. I believe that is to reduce radiated noise from those wires. So if the two wires are separate you can try twisting them. It may also help to twist the supply lines to the motor drivers.

2019-02-09 14:49 = Here?s their repo: <https://github.com/inuex3/robot_mower_2dnav>

2019-02-09 15:30 = Just need to be bold and cut the steering shaft down to size. I started a hole in the u-joint just to make sure I can get through it.[![](https://files.slack.com/files-pri/T676UDNG3-FG20N3TC0/image_from_ios.jpg?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FG20N3TC0/image_from_ios.jpg?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-02-09 15:37 = Big step. It will feel good to have it mounted.

2019-02-09 15:41 = Recording from the lawn tractor meeting: <https://youtu.be/8JCm18w91o0>

2019-02-13 12:02 = @ You raised the idea of streamlining the motor placement and I thought what I would do is ask the fabricator to make 2 configurations. Call one the straight version and one the angled version. So just to be on the same page both versions we would rotate the motor clockwise to the back of the vehicle and the angled version would bend the shaft to the back of the vehicle. Is that what you were thinking?[![](https://files.slack.com/files-pri/T676UDNG3-FG52J016U/file-59.jpeg?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FG52J016U/file-59.jpeg?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-02-13 14:52 = Yes, instead of keeping the same angle as the steering wheel. Just make it as compact as possible. Not sure what the best configuration would be.

2019-02-13 15:00 = The motor barely fits in this configuration if you keep the OEM shroud on.

2019-02-13 15:01 = Without the shroud maybe there is a better way to position the motor.

2019-02-13 17:55 = There is about a 10 unit backlash in the steering. Full left to right is about 760 units.[![](https://files.slack.com/files-pri/T676UDNG3-FG5JX5LHX/backlash.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FG5JX5LHX/backlash.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-02-13 17:56 = Raw steer sensor with motors disconnected.[![](https://files.slack.com/files-pri/T676UDNG3-FG62VE9SP/raw_steer_sensor_no_servo.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FG62VE9SP/raw_steer_sensor_no_servo.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-02-13 17:57 = Raw steer sensor and steering motor powered. Moved left to right and center.[![](https://files.slack.com/files-pri/T676UDNG3-FG64G1BL4/steer_sensor_and_motor_only.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FG64G1BL4/steer_sensor_and_motor_only.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-02-13 17:59 = Red line is raw steer sensor with servo motor powered and PWM control line connected. Green line is a software filter on the raw steer sensor.[![](https://files.slack.com/files-pri/T676UDNG3-FG5E2A9DW/software_filter.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FG5E2A9DW/software_filter.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-02-13 19:06 = Noise on the output line to the forward/reverse servo. These spikes cause the servo motor to move. Red line is kalman filter output.[![](https://files.slack.com/files-pri/T676UDNG3-FG5GDFU6L/servo_input_with_kalman_filter.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FG5GDFU6L/servo_input_with_kalman_filter.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-02-13 20:10 = <https://github.com/denyssene/SimpleKalmanFilter>

2019-02-13 20:48 = Check to see if your ARM CPU has output control. Look for "high speed" and "drive level". Set it for the highest speed and the highest drive level they offer.


2019-03-02 01:54 = Laying out my electronics board.[![](https://files.slack.com/files-pri/T676UDNG3-FGNMRHET0/image_from_ios.jpg?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FGNMRHET0/image_from_ios.jpg?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-03-02 02:07 = Game of tetris. As Jeff would say.... get a bigger box :-

2019-03-02 02:28 = :thumbsup:

2019-03-04 13:45 = @

2019-03-04 13:45 = has joined #lawntractor

2019-03-06 03:33 = Last Friday we briefly talked about using an electric power steering unit with its own controller. I spent several hours researching it. I came up with "maybe". The biggest catch is the you need a "fail safe" version. The ones that people already have need the adapter that you can but on eBay for about $50. I found no one explaining what is in the box. I have a good idea but it would take some work (once it warms up outside). Another guy says Japanese units work in fail safe mode. <https://www.stangnet.com/mustang-forums/threads/35-electric-power-steering-with-fail-safe-no-ebay-module-and-no-caster-issues.894051/> Beyond that it would require faking out the torque sensors with a voltage. So it may be possible. Maybe a different model would also have a built-in steering angle sensor.


2019-03-15 02:37 = Can somebody tell me how many wires are on your Chevy/Saturn electric power steering unit? I found this page which looks like it might be correct. But I don't know about model year and what differences are. And I can't really read this schematic. But it looks like power, ground, 2 torque sensors, motor, ignition, 4 wires that say communication. I'm still trying to figure out what the serial bus is... <https://www.autocats.ws/manuals/chevrolet/tis0409/en/Documents_2008/HHR/SM-A/1887480.en.html#>

2019-03-15 05:04 = I can't find it now. But I found a page that said the Saturn Vue of the 2005ish vintage has 2 power wires, maybe an ignition wire and 2 data wires. Another page says the data lines are Class 2 Serial Bus. That might be one of the buses that is on the ODBII connector under the dash board. So I might be getting closer.

2019-03-16 14:54 = @ I added the steer sensor wiring diagram to the steer motor setup page: <https://github.com/ros-agriculture/ros_lawn_tractor/wiki/Steering-Motor-Controller>

2019-03-16 15:01 = I have the same connections as Matt. Here is a photo of the cover.[![](https://files.slack.com/files-pri/T676UDNG3-FH12ED94L/image_from_ios.jpg?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FH12ED94L/image_from_ios.jpg?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-03-18 01:07 = I looked at the "Open Source Car Control" link that Matt posted (above). They are using the Kia Soul vehicle. I dug into their documentation. The Kia Soul electric power steering puts out analog voltage from the torque sensor. And they have complete circuitry and software to run the steering from software. So I just ordered one on eBay. The Saturn/Chevy torque sensors are variable reluctance. I think they drive one coil with a sign wave. And I think the other coil produces a sign wave with a phase difference that is proportional to the torque. It "may" be possible to generate a fake sign wave with the appropriate phase shift. But I think the analog voltage will be easier to deal with.

2019-03-18 22:18 = I don't need any controllers in the mail at the moment. Hopefully my steering unit will show up this week. I'm hoping it comes with the controller, they didn't specify. It is interesting, somewhere it said this (some external controller) doesn't work with the black controllers, find one with a silver controller. I wonder if they changed color and design when they changed the model year.

2019-03-18 22:23 = I hope my steering unit comes with a controller. It looks like it has a 3-phase brushless motor, which is useless to me if I don't have the controller. Not totally, but I don't want to screw around with it.

2019-03-20 01:51 = Can you share the URL for what you ordered on ebay? I was interested in what it looked like.

2019-03-20 01:58 = Well, I took a big chance. It looks like a wrecked car. <https://www.ebay.com/itm/183708599646> But other auctions showed pictures of actual units: <https://www.ebay.com/itm/Power-Steering-Pump-Column-Mounted-Electric-Fits-16-VELOSTER-8329342/113617990976?fits=Make%3AKia&hash=item1a7428f540:g:pGsAAOSwhr9cWeG6> <https://www.ebay.com/itm/Power-Steering-Pump-Column-Mounted-Electric-Fits-16-VELOSTER-184083/132893728080?hash=item1ef1155d50> So I am anxious to see what I get. I hope I get a controller. I hope I get some cables and connectors.

2019-03-20 02:02 = Something didn't work here. It is showing a Cobalt HHR, which I don't think I posted... So I may get something totally wrong.

2019-03-20 02:06 = So it looks just like the ones that you have. But from a different car and a different manufacturer.

2019-03-21 16:19 = My Kia Soul power steering unit showed up today. But it did not come with a controller. So I can't do much with it.

2019-03-22 16:19 = Bottom of Teensy holder[![](https://files.slack.com/files-pri/T676UDNG3-FH7HXJGAZ/3_22_19__6_36_am_office_lens.jpg?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FH7HXJGAZ/3_22_19__6_36_am_office_lens.jpg?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-03-22 16:20 = Top of Teensy holder[![](https://files.slack.com/files-pri/T676UDNG3-FH74WSN9H/3_22_19__6_34_am_office_lens_1.jpg?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FH74WSN9H/3_22_19__6_34_am_office_lens_1.jpg?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)


2019-03-24 06:34 = I made some progress today (Saturday). I got a bracket welded onto my front axle. And I made brackets to mount the Super Servo 200 onto that. The servo is part of the axle assembly so as the axle tilts back and forth the servo follows it.[![](https://files.slack.com/files-pri/T676UDNG3-FH953TU9M/dscn0431.jpg?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FH953TU9M/dscn0431.jpg?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-03-25 01:19 = Hi @ Here is a demo of the lawn tractor simulator with ultrasonic sensors. <https://youtu.be/JuZ8gpx9oO4> Note: this simulator and docker only works with ubuntu 16.04. We are running into errors with 18.04

2019-03-25 13:45 = @ This is the gear and hub I used for wheel encoder on the lawn tractor.

2019-03-25 15:42 = I got it this far. This is a bottom view. I am having clearance problems between the connecting rods and the frame. So back to the drawing board and more playing around.[![](https://files.slack.com/files-pri/T676UDNG3-FH6GPU0UQ/dscn0451.jpg?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FH6GPU0UQ/dscn0451.jpg?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-03-25 15:47 = This is my initial sketch for the servo for steering control.[![](https://files.slack.com/files-pri/T676UDNG3-FH8UZEW9Y/sketch.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FH8UZEW9Y/sketch.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-03-25 20:28 = Sorry to hear. Looks clean and a good approach. Bigger hammer?

2019-03-25 22:38 = If I can find a big enough hammer I will use that. If not, I think I can bolt some aluminum angle to the sides of the steering arms. (The red things in the picture.) That will move the current ball joint location (the green circles) up to the holes in the red angle brackets. But I will play with it and see. If I run out places to drill holes I will have to buy new parts. :slightly_smiling_face: Or weld steel to my swiss cheese plates.[![](https://files.slack.com/files-pri/T676UDNG3-FH72DFYJC/steering_fix.jpg?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FH72DFYJC/steering_fix.jpg?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-03-26 03:21 = I couldn't find a bigger hammer. But I did find a hacksaw, file and drill. It turned out relatively well for a prototype. And here is a short video, also. <https://youtu.be/l7Ps-Q_GHLE>[![](https://files.slack.com/files-pri/T676UDNG3-FH9KD8FU4/dscn0459.jpg?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FH9KD8FU4/dscn0459.jpg?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)


2019-04-06 14:59 = I think I have my measurements worked out for the AS5600 sensor. Now to implement....[![](https://files.slack.com/files-pri/T676UDNG3-FHRJQNXPZ/image.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FHRJQNXPZ/image.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-04-06 18:00 = Too high. Need to adjust...[![](https://files.slack.com/files-pri/T676UDNG3-FHAJZELSF/image.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FHAJZELSF/image.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)


2019-04-13 23:18 = @ Hi Jeff, have you found an EPS that uses a 5 volt torque sensor. This guy is controlling his EPS with an arduino <https://electronics.stackexchange.com/questions/187506/controlling-electric-power-steering-using-an-arduino-to-emulate-torque-sensor>


2019-04-14 02:25 = I have come to the conclusion that the Chevy type uses a transformer/phase type sensor. And the "Japanese" type has a voltage output. But the "Japanese" type that I ordered that I ordered from eBay did not come with a controller. When my Chevy type unit shows up I can see which methos it uses (since it should have a controller with it). I don't beleive the page that claims you can adjust the transformer type with potentiometers is correct. But again, I can put a scope on my Chevy type unit and see what is going on.

2019-04-14 02:26 = Also, I think it depends on the year of the component.

2019-04-14 12:58 = This is the driver <https://github.com/droter/em7180_imu/> Connect the em7180 to your Raspberry Pi For the RPi SDA and SCL should have external pull-up resistors (to 3.3V). (4.7 k) Hardware setup: EM7180 __________ RPi 3 3V3 _____________ 1 (3.3V) SDA _____________ 3 (SDA) SCL _____________ 5 (SCL) GND _____________ 9 GND INT _____________ ???


2019-04-17 20:13 = Who?s in charge of Mooseproofing?[![](https://files.slack.com/files-pri/T676UDNG3-FHN6LQ551/impracticalgentleislandwhistler-size_restricted.gif?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FHN6LQ551/impracticalgentleislandwhistler-size_restricted.gif?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-04-19 15:31 = Too funny. What sensor is available to signal, "I'm under attack!"?


2019-04-22 19:02 = Another localization package: <https://github.com/locusrobotics/fuse>

2019-04-23 15:34 = This looks promising. Interesting approach.

2019-04-23 19:15 = He got back to me. He said he would cancel my order. Which I assume means that it is not the same price.

2019-04-23 22:31 = I ordered ( from Ebay) an electric power steering unit salvaged from a 2005 Chevy Cobalt. The Ebay photo shows it with an attached controller, so I figure there will be an output device in there if I just wanted to make a servo motor out of it. In a different application, (not robotic) I already have a 2007 Saturn Vue EPS with the Electronic Control Box from Portugal, so I?m curious how similar it might be. No other hardware came with this 2005 unit, it?s a $50 gamble to see if it an be hacked. When I bought the 2007 from my local junkyard, I made sure to get all of the electrical connectors as well as both shafts, the shafts are nice to have for having the correct splines to connect to the unit. The local junkyard sold the 2007 EPS with everything attached for $80.


2019-04-26 15:21 = I just now went through a VLC tutorial again. If you follow it exactly it works. Its not obvious and it is quite tedious, but I think I have it mastered. I used this tutorial: <https://www.youtube.com/watch?v=w7KW3PtUWJc> I also noticed that if you have dual screen that it records both. I had to unplug the second monitor to prevent it from recording. Now I will have to try recording GNSS videos...

2019-04-26 17:02 = Notes from the lawn tractor meeting: 11:20:00 From Matt Droter : Battery monitor 11:21:21 From Matt Droter : Dual GPS ublox M8T heading 11:23:54 From Matt Droter : Ublox F9P RTK 11:34:35 From Jeff Sampson : Battery monitor: <https://www.mpja.com/Universal-Battery-Charge-Monitor-with-Temperature/productinfo/35670+ME> 11:36:55 From Jeff Sampson : ublox f9p dual antenna: <https://www.youtube.com/watch?v=W1JhgKakhBE> 11:37:50 From Jeff Sampson : ublox f9p dual antenna on tractor: <https://www.youtube.com/watch?v=s9PXJoKMSZI> 11:43:14 From Jeff Sampson : Adafruit PWM board: <https://www.adafruit.com/product/815> 11:44:33 From Jeff Sampson : The same PWM board on eBay: <https://www.ebay.com/itm/PCA9685-16-Channel-12-bit-PWM-Servo-motor-Driver-I2C-Module-For-Servo-Arduino-US/222487276915?epid=16020431891&hash=item33cd466d73:g:gsIAAOSwls5Y6xXj> 11:45:22 From Jeff Sampson : Small ARM board: <https://wiki.stm32duino.com/index.php?title=Blue_Pill> 11:46:33 From Jeff Sampson : Random Blue Pill on eBay: <https://www.ebay.com/itm/2pcs-STM32F103C8T6-ARM-STM32-Development-Board-Module-Blue-Pill-ST-Link-V2-USA/292168190439?hash=item440694c9e7:g:OLIAAOSwKoRZatNr> 11:59:51 From Jeff Sampson : Tindie em7180 IMU

2019-04-26 17:36 = Here is a link to the servo tutorial that Collen posted on 7/27/2018 that uses the PCA9685 PWM board: <https://dronebotworkshop.com/servo-motors-with-arduino/> (or search for PWM in Slack)

2019-04-26 19:22 = I just found this: <https://github.com/u-blox/ublox-C099_F9P-uCS> And in the "C99 quick configuration Moving Base.pdf" file it documents setting up Moving Baseline. And a comment at the end of that document says: "If you send RTCM3 corrections into the Base ZED-F9P direct USB port (Using u-center NTRIP client) it will go to RTK Fixed mode ? This provides ultimate base and rover accuracy. But it must be continually supplied for a moving base application." So this may actually work to get an RTK fixed location and the static heading.

2019-04-26 19:32 = This is the diagram they show. It looks to me like it will work...[![](https://files.slack.com/files-pri/T676UDNG3-FJ1KDGD5F/2019-04-26_14_30_05-c99_quick_configuration_moving_base.pdf_-_adobe_reader.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FJ1KDGD5F/2019-04-26_14_30_05-c99_quick_configuration_moving_base.pdf_-_adobe_reader.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-04-26 21:53 = I loaded new firmware on my existing board. I loaded the configuration as the base for my Moving Baseline. It still works for an RTK receiver. So that all looks very promising. Supposedly it is also putting out RTCM3 correction data on UART1, but I haven't verified that. I will load my new rover board on Monday and take it for a spin. I should figure out some clever way to display everything so that I will be immediately impressed!

2019-04-26 22:16 = Here is my VLC recording test: <https://youtu.be/XgWLDCEWF0M>

2019-04-26 22:19 = I just watched it. Looks like it is a usable technique. There is a description below the video on the YouTube page.

2019-04-27 07:23 = Do you know which Lora we can use to send RTCM correction ?

2019-04-27 07:25 = I think this one is ok but I don?t try it yet

2019-04-27 07:25 = <https://www.microchip.com/rn2483>

2019-04-27 07:27 = I use two neo m8p-2 and I succed to have fix rtk but with wires not by the air

2019-04-27 07:34 = @ You could one of these engines on your garden tractor. But it does seem a little finicky. <https://www.youtube.com/watch?v=8SymuVAkF0k>

2019-04-27 07:51 = @ I haven't actually tried that. But you will need a radio that can send the data at the required data rate. And you will have to have a radio with the acceptable range. The only reference I have access to immediately is to start my ntrip client and view the data rate it is reporting. So just now it says this. Looks like it is 2Kbps to 3Kbps. Doesn't seem very fast.[![](https://files.slack.com/files-pri/T676UDNG3-FJ88F9ANL/mn_dot_cors_data__realtime.txt?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FJ88F9ANL/mn_dot_cors_data__realtime.txt?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-04-27 07:54 = Ok thank you. I will try the RN2483, it can send 10 kbps thrue Lora, I will tell you if it?s ok then.

2019-04-27 07:56 = Sparkfun says we need at least 500 Bps but usually Lora system is 180 Bps or 250 Bps

2019-04-27 07:56 = The Emlid GNSS is now using some kind of LORA radio to send correction data. You might look at their forums for discussions on which radios they are using. The ArduSimple people are using the Xbee modules. You can get medium range or long range Xbee modules. The medium range has a chip antenna. The long range has a connector for an external antenna.

2019-04-27 07:57 = Ok thank you I will watch

2019-04-27 08:10 = This type of radio may work. <https://www.ebay.com/sch/i.html?_from=R40&_trksid=p4712.m570.l1313.TR1.TRC0.A0.H0.X3dr+radio.TRS0&_nkw=3dr+radio&_sacat=0> They seem quite popular and they are quite cheap. I bought a couple pair of these but I don't recall what I tested. But they use these with the PixHawk systems to talk from the ground to the flying drones. So there is a lot of information about these.

2019-04-27 08:16 = RTKlibExplorer talks about the 3DR radios with uBlox modules. <https://rtklibexplorer.wordpress.com/2016/09/08/adding-a-radio-link/> Maybe this has adequate info.

2019-04-27 08:19 = I forgot to include the link to the ArduSimple page: <https://www.ardusimple.com/simplertk2b/>


2019-04-29 11:04 = My status is I have the motor and magnetic sensor mounted. I have passed a "hello world" message from the Teensy to RPi and echoed the rostopic publishing the message via PuTTy on my laptop connected on another network.[![](https://files.slack.com/files-pri/T676UDNG3-FJ8HR3C76/image.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FJ8HR3C76/image.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-04-29 11:07 = At the moment my problem statement is I have not successfully read the magnetic sensor on the lawn tractor. A deskcheck using an Arduino worked. My working theory is I have to install pullup resistors to get the I2C communications working on the Teensy. My current error message is: [ERROR] [1556493541.408804]: Unable to sync with device; possible link problem or link software version mismatch such as hydro rosserial python with groovy Arduino

2019-04-29 15:32 = @ Here is another example of the 3Dr radios used for corrections. I didn't watch the video to see if he mentions the range he is getting. <https://www.youtube.com/watch?v=YqljIDxuGWY> Here is another video talking about frequencies in Europe. I am not suggesting that you retune a radio. Just buy one that is the correct frequency. <https://www.youtube.com/watch?v=RQWZr4vw-zs>

2019-04-29 16:58 = thank you ! it looks good :slightly_smiling_face:

2019-04-29 17:40 = I got some more construction done. I added a roll bar, shelf for the electronics and the side panels. The side panels are to support the shelf and provide space for advertising. I painted the pieces but they need to dry. I will remove the extra Cytron controller from the plastic box. I may use the space for a Raspberry Pi 3B.[![](https://files.slack.com/files-pri/T676UDNG3-FJ9FYR5GV/dscn0486.jpg?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FJ9FYR5GV/dscn0486.jpg?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)


2019-04-30 22:40 = Here is a video on the Blue Pill board: <https://www.youtube.com/watch?v=EaZuKRSvwdo> He says it is supported by the Arduino IDE. And he is programming it through a serial port and he didn't use the external programming module. I don't know if this board offers any advantages over, say, a Tennsy 3.2 or 3.5 board. Other than it is real cheap.

2019-05-01 21:12 = I found more reference for the YouTube video where he is using two uBlox F9P receivers to generate heading for his tractor. He is not using moving baseline. He is simply running both receivers as RTK rovers and then he compares the the two resulting points to get his heading angle. I found his post on the combine forum: <https://www.thecombineforum.com/forums/31-technology/278810-agopengps-352.html#post3330369> He also has a github with his code.

2019-05-02 22:08 = This is what it looks like with a little paint on it. (and my first advertising sponsor) Now I have to make some clips to hold the plastic box down. And make some clips to hold the roll bar down in the back.[![](https://files.slack.com/files-pri/T676UDNG3-FJD32BT88/painted.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FJD32BT88/painted.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-05-03 12:23 = I needed to put pull-up resistors on my Teensy and as things go I decided to make the Teensy removable from a protoboard and use different screw terminal blocks. Not done, but we can discuss on the call today at Noon (ET).[![](https://files.slack.com/files-pri/T676UDNG3-FJ762GV89/image.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FJ762GV89/image.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)


2019-05-05 01:50 = [It just deleted all of my text. Abbreviated second attempt.][![](https://files.slack.com/files-pri/T676UDNG3-FJEFR9EDT/dscn0505.jpg?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FJEFR9EDT/dscn0505.jpg?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)


2019-05-07 02:13 = I uploaded a couple of .cpp programs to run on the Teensy to test the AS5600 magnetic rotation sensor. I have desk checked both and tested on my lawn tractor without the steering motor power being on. I'll make that final test with more sleep. One program publishes the angle on a ros topic. The other takes a hardcoded position and moves the steering to that position. <https://drive.google.com/open?id=1lSRyP-KepZ7GlOLQVzvLeYqy869oS7rH>

2019-05-07 14:47 = Hello everybody, I just wanted to tell you that I succeed to send RTCM 3.1 corrections from a Neo M8P-2 to another Neo M8P-2 thrue Xbee with the S2C module. The roover gooes into DGNSS/Float and sometimes I have fixe mode. I tryed with lots of buildings around me but I will tell you as soon as I test in the nature. Thank you for your help.

2019-05-08 21:59 = Here is a video for installing a vacuum fuel pump. But I don't understand why you have a vacuum (or pulsation) in the valve cover. <https://www.youtube.com/watch?v=4WbgU74i_lY>

2019-05-08 22:02 = Here is another one: <https://www.youtube.com/watch?v=SXrEOufWUqs>


2019-05-10 19:37 = Has anybody used the ESP32 chips? I am going to stop at Microcenter and see if they have this one in stock: <https://www.microcenter.com/search/search_results.aspx?N=4294822457+4294819101&Ntt=huzzah32> I think this is the same one the guy used for his dual F9P heading system. It may be possible to just compile it on any random Arduino, but it may be quicker to use the same board.

2019-05-11 05:37 = I picked up the ESP32 tonight. I need to solder pins on it. I got my STM32F4-Discovery board to generate a usable PWM for the servo control. I have it running at ~61Hz. It does control the Super Servo200. I need to add a computer controlled relay to the servo power. Because it does want to smash things when I attempt to download new code. :slightly_smiling_face: I played with the pots inside of the Super Servo. The one they claim is speed seems to act as a gain control in position mode. I had it set to minimum. Setting it to maximum seems to make the servo track better. I played with the range pot. It does seem to control the span of movement. But it seems to affect my centering somewhat. Setting the span to a smaller range my prevent smashing of my control rods...

2019-05-12 01:46 = @ can brag that he has two AS5600 sensors on his garden tractor. The Super Servo200 also has one. And notice the MOSFETs aren't adequately covered with thermal compound.[![](https://files.slack.com/files-pri/T676UDNG3-FJ9GT20SX/ss200_back.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FJ9GT20SX/ss200_back.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)


2019-05-20 11:13 = Blue items are done. Need to do the solder work and remount the servo to test on lawn tractor.[![](https://files.slack.com/files-pri/T676UDNG3-FJN1K7MND/image.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FJN1K7MND/image.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-05-22 13:27 = Some feedback from the AgBot challenge on the lawn tractor electrical box...... get a bigger box :slightly_smiling_face: Another suggestion is to use a printed circuit board to eliminate some of the wiring between components. Does anyone have experience laying out electrical boards? We can get them made at <https://oshpark.com/> 3 - 2 layer boards for $5 per sq inch.

2019-05-22 15:03 = I have done PC boards. I have used Eagle, but it is a real pain. People recommend Kicad. I get my boards from China. They are getting real cheap. Something like 10 boards for $4. Let me check... Here is a picture and here is a link: <https://www.seeedstudio.com/fusion_pcb.html>[![](https://files.slack.com/files-pri/T676UDNG3-FJKJXGM35/2019-05-22_10_00_08-seeed_studio_bazaar__the_iot_hardware_enabler..png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FJKJXGM35/2019-05-22_10_00_08-seeed_studio_bazaar__the_iot_hardware_enabler..png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)


2019-05-25 23:19 = Tip for bypassing seat switch - remove metal piece by pushing it up; Jump yellow wires together; Jump green wires together. Lawn tractor will start with OEM starter if you hold down the brake safety switch.[![](https://files.slack.com/files-pri/T676UDNG3-FJZPPG0BE/image.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FJZPPG0BE/image.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)


2019-06-11 14:51 = EPS as a servo alternative: Materials list, so far: 2005 Chevy Colbalt EPS unit, (this is the "black box" cover over the control module )for $50 on Ebay, Hall effect angle sensor (<https://www.ebay.com/itm/Hall-angle-sensor-0-360-degrees-0-5V-output-full-circle-no-dead-12bit/172404191434?ssPageName=STRK%3AMEBIDX%3AIT&_trksid=p2057872.m2749.l2649>) under $20, Arduino Uno clone, about $5 on Ebay, and a Cytron 30A Bi-directional DC Motor Driver, 5v-30v, 80A peak, $36 from Amozon. While researching EPS units, this is the best document I ran across for this type of unit, and it has a good explanation on how a two coil torque sensor works (page 14) <https://pdfs.semanticscholar.org/854d/e4576e282b9abf8649302ff8cdfe044cf4f3.pdf> . This is an unconfirmed observation regarding this application, but the torque sensor wiring is just two coils, each with one blue and one white wire, and ohm out at 5.8 ohms each. The micro controller sends each coil a fixed amplitude AC signal, and the torque tube twists the relationship of the magnetic induction between the coils to give a difference in the voltage or phase shift that is converted within the micro controller as a torque signal. To me, that seems like a challenging task for an Arduino to handle, but maybe someone with some better EE skills can figure it out. The torque sensor might be applicable if it's desired to actually utilize the unit as an EPS that could be manually steered, as well as digitally controlled.

2019-06-11 16:39 = Did you have any issues getting the Hall sensor from China? (Tarrifs?) I looked on eBay and found these: <https://www.ebay.com/itm/Vishay-Industrial-Servo-Mount-Hall-Effect-Sensor-in-Size-09-22-2-mm-151-HE/132728346720?_trkparms=aid%3D555018%26algo%3DPL.SIM%26ao%3D1%26asc%3D20190212102350%26meid%3D7e63862442c84e148554602ae0fccade%26pid%3D100012%26rk%3D1%26rkt%3D12%26sd%3D293096396535%26itm%3D132728346720&_trksid=p2047675.c100012.m1985> - The "9" in the part number "151HE1A9TA2Z130001" indicates "user specified angle" as opposed to 90 or 180 or 270 or 360. So I will be surprised when I get them .


2019-06-11 17:44 = After looking at those hall sensors I see linear sensors turning up. I'll have to keep an eye on those. <https://www.ebay.com/itm/KTC-50-800MM-Linear-Displacement-Sensor-Position-Transducer-Scale-Injection/123769568420?_trkparms=aid%3D888008%26algo%3DDISC.CARDS%26ao%3D1%26asc%3D20140109134348%26meid%3D74fad6fc9731462880e507afe8094c77%26pid%3D100042%26rk%3D1%26rkt%3D1%26sd%3D172404191434%26itm%3D123769568420&_trksid=p5713.c100042.m2062>


2019-06-11 23:30 = For future reference, I was able to find the LM2596S board file for eagle on the diy-modules website. Here's the link: <https://www.diymodules.org/eagle>

2019-06-11 23:57 = <https://www.imaging.org/site/IST/Conferences/EI/EI_2020/Conference/WFA.aspx>

2019-06-12 03:01 = My new wheel encoder mount.[![](https://files.slack.com/files-pri/T676UDNG3-FKJFTMYAJ/wheel_encoder.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FKJFTMYAJ/wheel_encoder.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-06-13 13:48 = Electric Power Steering as a Servo Alternative: More info, after many hours of searching, I found this site that has components for the Koyo EPS found on many GM and Saturn cars. They sell the power connector, the spline adapters, as well as complete EPS kits that include an aftermarket control module. (unconfirmed note: I did not see that the after market controller would take any digital information for computer control) They have a short video on an EPS unit running on their test bench, with amp draw. This video says the EPS can draw 50A at 14V. Their controller will limit the current if the motor is bumped against a stop. That's a feature that might be a good idea to incorporate into software for this project. Test bench video link: <https://youtu.be/F6tgqnbAx3U> Here's their home page link <https://www.epowersteering.com/index.html>


2019-06-15 18:21 = Working on circuit for the proximity sensor (odometry input) using STM32. If anyone sees an issue before I smoke something let me know. (Updated diagram in the thread with models and new values for resistors.)[![](https://files.slack.com/files-pri/T676UDNG3-FKN63GZFH/image.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FKN63GZFH/image.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-06-15 18:24 = What is this?[![](https://files.slack.com/files-pri/T676UDNG3-FKKRZDW9J/image.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FKKRZDW9J/image.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)


2019-06-15 20:30 = sensor: Proximity Switch; Model : LJ18A3-8-Z/BX; small board: Pololu 12V Step-Up Voltage Regulator U3V12F12; Re: power via usb, yes. That is the hope.

2019-06-15 20:53 = I can't seem to find data sheet for the LJ18A3-8-Z/BX. Can you point me to one?

2019-06-15 21:07 = lemme look; not sure I've seen one off the top of my head

2019-06-15 21:21 = All I could find so far. The version "A" diagram is the diagram printed very small on the side of the device.[![](https://files.slack.com/files-pri/T676UDNG3-FKNFWJVNJ/lj18a3-8-z_bz_info_sheet.jpg?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FKNFWJVNJ/lj18a3-8-z_bz_info_sheet.jpg?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-06-16 01:42 = Not sure why, but a 4.48K resistor for R1 and 9.95K for R2 gives me exactly 5V out from the proximity sensor. cc: @ @[![](https://files.slack.com/files-pri/T676UDNG3-FKN8X8FB9/image.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FKN8X8FB9/image.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-06-16 01:54 = Bummer, looks like all the ADC's are only 3.3V tolerant.[![](https://files.slack.com/files-pri/T676UDNG3-FK915EBM0/image.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FK915EBM0/image.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-06-16 02:00 = It is probably because some random person claims there is an internal 10K resistor. <https://img.imagesia.com/fichiers/yd/lj18a3-8-z-bx-inductive-proximity-sensor_imagesia-com_ydh2_large.png>

2019-06-16 02:00 = Just recalcuate for 3.3V instead.

2019-06-16 02:03 = You can also add your own diode between the input and your supply voltage to prevent the voltage from going too high. If you do that make sure you have a resistor in series with the input. Which you do if you are uisng a voltage diver to drop the sensor voltage.

2019-06-16 10:34 = Updated diagram.[![](https://files.slack.com/files-pri/T676UDNG3-FKNLRFSFQ/image.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FKNLRFSFQ/image.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-06-16 14:35 = Looks like there are a number of pins that can be configured as an interrupt that are 5 volt tolerant. Maybe better to drop it down to 3.3 volts.

2019-06-16 21:55 = Able to get a working model programming the STM32 via USB and Arduino IDE. Link is to video. You may have to download to watch. <https://1drv.ms/v/s!AlSRhxzgYnAlg7513OfjIknEq8G0PQ?e=esYmIg> fyi. @ @

2019-06-17 02:04 = Looks great Al!

2019-06-17 13:54 = I got my other encoder mounted. The black thing is the main motor encoder. The yellow wire is the new encoder cable.[![](https://files.slack.com/files-pri/T676UDNG3-FKEUKUDGR/left_ecoder.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FKEUKUDGR/left_ecoder.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-06-17 14:06 = Another view of the encoder.[![](https://files.slack.com/files-pri/T676UDNG3-FKMABAJUD/left_ecoder_top.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FKMABAJUD/left_ecoder_top.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-06-17 14:09 = This is how it fits with the wheel mounted.[![](https://files.slack.com/files-pri/T676UDNG3-FKLRPAD8C/with_wheel.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FKLRPAD8C/with_wheel.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-06-17 14:11 = The three encoders plug into the control box.[![](https://files.slack.com/files-pri/T676UDNG3-FK9TW20RH/encoder_connectors.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FK9TW20RH/encoder_connectors.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-06-17 14:11 = This is my control panel that I added. It has an eStop switch and a battery monitor.[![](https://files.slack.com/files-pri/T676UDNG3-FKEVADD25/control_panel.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FKEVADD25/control_panel.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-06-17 14:19 = This is the main power panel. It has a bus bar for the ground connections. I added a 6 position fuse block. I didn't have room for the 10 position block that has the LEDs. I still need to add relays for the eStop circuit.[![](https://files.slack.com/files-pri/T676UDNG3-FKLS4BZ4L/power_panel.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FKLS4BZ4L/power_panel.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-06-17 15:19 = Amazing craftsmanship! Is the power panel where the battery sits? Are you planning to cover the panel at a later stage?

2019-06-17 15:24 = The battery is inside of the box. This panel actually forms the end of the box so the battery can't slide out. It is a little too early to decide if I am going to cover it. Probably not. I think the relays will go inside of the box.

2019-06-17 15:40 = EPS as a servo alternative project: torque test. <https://youtu.be/44ISMaNA7kQ> The torque arm is 17-5/16" long so multiply the scale reading by 1.4427 to get ft.lbs. of torque.


2019-06-18 01:45 = Add another $41.50 to the parts list. I have received these parts and confirmed that the coupler is the correct one for the KOYO EPS output end (the short end)[![](https://files.slack.com/files-pri/T676UDNG3-FKN1KHY48/20190617_192712.jpg?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FKN1KHY48/20190617_192712.jpg?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-06-18 01:52 = They shipped the ?Maxi-Fuse Holder? and not the ACC-10 Power plug that is on the shipping paper. Either item is $5.

2019-06-18 02:20 = @ I was going through that info you posted. In the eSteering video he keeps going on about that relay clicking. I had a thought that forcing that relay on may make the controller work. But it still might need the speed input... Then I was thinking about that magnetic torque sensor. It does seem that decoding or simulating the AC may be hard. But, the controller is able to decode the AC and probably create a DC voltage from that. If you could find that resulting DC voltage you could read that with an Arduino type processor. And better yet, if you can find that point, you may be able to inject your own DC to make the motor move.

2019-06-18 13:40 = The OEM controller that is part of the KOYO EPS (the black cover one) is a layered board, 4 layers thick. That makes is difficult to reverse engineer. The more I read about the roll of data BUS on all types of vehicles, the more I believe that OEMs should be required to release that sort of proprietary coding after some time, maybe 5 years or so?.. For example, the adaptive cruse control radar would be very cheap and robust, but , as of now, nobody has cracked the CAN-BUS coding to get it to work with any other systems. Look at how many vehicles have self parking mode where steering and braking are computer controlled, but how few aftermarket systems are now available. Not to mention the cost of them. OEMs certainly need to protect their investment in technology and software, but the flip side of the equation of the life cycle of the parts, and also the innovation and development of systems for the betterment of mankind, there needs to be some middle ground. Oh, did I mention the liability issues?


2019-06-27 00:33 = Working on getting the dimensions correct for gears on the rear axle to drive an AS5600 encoder for odom data.[![](https://files.slack.com/files-pri/T676UDNG3-FKL9NUWN7/image_from_ios.jpg?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FKL9NUWN7/image_from_ios.jpg?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)



2019-06-28 16:50 = Looks like the Intelligent Marking robot "is" using ROS. Youtube video showing how to create ROS bag file to send in to aid in debugging. <https://www.youtube.com/watch?v=jZJHkmBY4Rw>

2019-06-28 17:11 = Diagram of Hardware/Software[![](https://files.slack.com/files-pri/T676UDNG3-FKZNAEWNR/lawn_tractor_mvp.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FKZNAEWNR/lawn_tractor_mvp.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-06-28 17:35 = I also found out that they supply the robot with its own RTK Base

2019-06-28 20:58 = This page has a slightly different view of the Raspberry Pi 4 board over previous versions: <https://medium.com/@ghalfacree/benchmarking-the-raspberry-pi-4-73e5afbcd54b>

2019-07-01 12:50 = Making progress switching to magnetic rotation sensor for odometry. Hoping to mount the STM32 (blue pill) next to the sensor to eliminate I2C transmission issues and publish straight from the point of capture. Resolution is 65K per revolution of the magnet. Gears are configured for 3 revolutions per revolution of the tire. Will need help some day converting to aluminum gears. cc: @ @[![](https://files.slack.com/files-pri/T676UDNG3-FL0PE66FN/image.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FL0PE66FN/image.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-07-05 15:05 = I'm pretty happy with the updated form of soldering the AS5048 and the STM32 on the same protoboard. My next obstacle is to get the STM32 board to talk I2C. It seems the wire.h library that works for Arduino and Teensy is not working on the STM32. I'm getting an error on the "Wire.setSDA(PB11);" statement. cc: @ @[![](https://files.slack.com/files-pri/T676UDNG3-FL84TAS30/image.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FL84TAS30/image.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)


2019-07-17 00:39 = Diagram of the electrical components to automate the lawn tractor.[![](https://files.slack.com/files-pri/T676UDNG3-FLGN8KQ3S/electrical.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FLGN8KQ3S/electrical.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-07-25 18:57 = I'm hoping to get input tomorrow at the weekly call (Noon ET) on the ROS messages for steering and speed control so I can improve this documentation.[![](https://files.slack.com/files-pri/T676UDNG3-FLKT5LQFK/image.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FLKT5LQFK/image.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-07-26 00:36 = I did a quick test of my mini-tractor beacon. Instead of wasting my time with cardboard and electrical tape I should have just soldered everything down to a perf board. <https://youtu.be/vkBnj7TBhc4>

2019-07-28 01:44 = 12pm EST is 4am down here. I"m still in the land of nod (asleep) I keep up to date by watching the recording

2019-07-29 16:49 = Project update?I have installed a Teensy 3.2 inside of my SuperServo and can now control it using cmd_vel. I also crafted a DIY joystick using two potentiometers to make it easier to adjust the values and to test my transmission. The program for the servo is ?Superservo_control_simple_map.cpp?. The program for the DIY joystick is ?Pot_to_cmd_vel_publisher_2.cpp?. Both are stored here: <https://drive.google.com/open?id=1nbOcpiNXdP3RHp7nlieUDrc5kAtMV30Y> I have notes in my research folder as well, but they are not polished. My current next step is to debug my speed sensor that is based on a Teensy and AS5048B magnetic rotational sensor. It is not giving me the m/s reading I was expecting when I was testing the transmission control with my wheels on jack stands.[![](https://files.slack.com/files-pri/T676UDNG3-FLHRSV1RQ/image.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FLHRSV1RQ/image.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-07-31 16:29 = Not sure we will need to helicopter in to do field tests anytime soon, but I thought there were a lot of practical tips that could be used as we test our lawn tractors. <https://clearpathrobotics.com/blog/2019/06/our-top-tips-for-conducting-robotics-field-research/?utm_source=newsletter&utm_medium=email&utm_campaign=july>


2019-08-12 21:40 = Lawn tractor project in Argentina[![](https://files.slack.com/files-pri/T676UDNG3-FMC2P49GX/tractor1.jpg?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FMC2P49GX/tractor1.jpg?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-08-12 21:40 = <https://github.com/rje1974/Proyecto-Pochito/wiki>

2019-08-14 20:31 = Argentina Project - Toyota electric power steering unit mounted onto the lawn tractor.[![](https://files.slack.com/files-pri/T676UDNG3-FMCQK7CP7/steering_motor_mount.jpeg?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FMCQK7CP7/steering_motor_mount.jpeg?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)




2019-08-18 20:46 = Steering test. Using Robot_Steering in RQT <http://wiki.ros.org/rqt_robot_steering> Steering controller and sensor <https://github.com/ros-agriculture/ros_lawn_tractor/wiki/Steering-Motor-Controller> Teensy software for controlling motor from ROS cmd_vel topic <https://gist.github.com/droter/77108f3d12a21b577b90c588d7d09f8b>[![](https://files.slack.com/files-pri/T676UDNG3-FM4M1F90B/img_20190818_174156.jpg?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FM4M1F90B/img_20190818_174156.jpg?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-08-18 22:30 = Steering test[![](https://files.slack.com/files-pri/T676UDNG3-FM4MQ05BL/vid_20190818_174229.mp4?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FM4MQ05BL/vid_20190818_174229.mp4?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-08-19 16:34 = Transmission on the lawn tractor <https://drive.google.com/open?id=1-SyC9JgGcaBRKcsKGL7379vIG5IqQs5n>[![](https://drive.google.com/open?id=1-SyC9JgGcaBRKcsKGL7379vIG5IqQs5n)](https://drive.google.com/open?id=1-SyC9JgGcaBRKcsKGL7379vIG5IqQs5n)

2019-08-19 16:35 = <https://drive.google.com/open?id=1-bJhZ08OyX8jvBM-7RGB2n8LlQ1JQnUP>[![](https://drive.google.com/open?id=1-bJhZ08OyX8jvBM-7RGB2n8LlQ1JQnUP)](https://drive.google.com/open?id=1-bJhZ08OyX8jvBM-7RGB2n8LlQ1JQnUP)

2019-08-19 16:35 = <https://drive.google.com/open?id=1-XxPARut5CrGkWMv_7Ld9pWxHZdwdgpB>[![](https://drive.google.com/open?id=1-XxPARut5CrGkWMv_7Ld9pWxHZdwdgpB)](https://drive.google.com/open?id=1-XxPARut5CrGkWMv_7Ld9pWxHZdwdgpB)

2019-08-20 21:13 = Mounting the encoder <https://drive.google.com/open?id=10M6cmqa5f2yFCZpyJUv_wh202wX8Xz0L>[![](https://drive.google.com/open?id=10M6cmqa5f2yFCZpyJUv_wh202wX8Xz0L)](https://drive.google.com/open?id=10M6cmqa5f2yFCZpyJUv_wh202wX8Xz0L)

2019-08-20 21:14 = Forward and reverse actuator test <https://drive.google.com/open?id=10ehJwKXAgB56N1TT2kXRpk5xNfXwwGcX>[![](https://drive.google.com/open?id=10ehJwKXAgB56N1TT2kXRpk5xNfXwwGcX)](https://drive.google.com/open?id=10ehJwKXAgB56N1TT2kXRpk5xNfXwwGcX)

2019-08-21 15:40 = Working on soldering up the electronics to go for a test drive. <https://drive.google.com/open?id=110H751aprLsNbqD_AEPAD4Ntxc2c3lKL>[![](https://drive.google.com/open?id=110H751aprLsNbqD_AEPAD4Ntxc2c3lKL)](https://drive.google.com/open?id=110H751aprLsNbqD_AEPAD4Ntxc2c3lKL)

2019-08-21 20:13 = Vehicle estop installed and tested <https://drive.google.com/open?id=11A4sUNByCfAZcNcN4JExkG2aZEyEEo1F>[![](https://drive.google.com/open?id=11A4sUNByCfAZcNcN4JExkG2aZEyEEo1F)](https://drive.google.com/open?id=11A4sUNByCfAZcNcN4JExkG2aZEyEEo1F)

2019-08-21 20:14 = Remote estop testing <https://drive.google.com/open?id=11H2sro47LRniIIgj-szaVuq9vJMi8t2n>[![](https://drive.google.com/open?id=11H2sro47LRniIIgj-szaVuq9vJMi8t2n)](https://drive.google.com/open?id=11H2sro47LRniIIgj-szaVuq9vJMi8t2n)

2019-08-21 20:16 = Vehicle wiring into electronic box <https://drive.google.com/open?id=11Qfwho6Q3TEUcKIvTGwi6gaWi2NJYXWy>[![](https://drive.google.com/open?id=11Qfwho6Q3TEUcKIvTGwi6gaWi2NJYXWy)](https://drive.google.com/open?id=11Qfwho6Q3TEUcKIvTGwi6gaWi2NJYXWy)

2019-08-22 23:34 = If you are using a TimerOne or TimerThree on your Teensy be sure to stay off of these pins if you are using them as PWM's. Lesson learned. <https://www.pjrc.com/teensy/td_libs_TimerOne.html>[![](https://files.slack.com/files-pri/T676UDNG3-FMF7X31MF/timer.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FMF7X31MF/timer.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)


2019-08-24 15:19 = Test path with pure_pursut package ( <https://github.com/larics/pure_pursuit/>) and off path error display in rviz <https://drive.google.com/open?id=1YcYaTNSHWw2HDuP6HsFxNisBag7b-2-N>[![](https://drive.google.com/open?id=1YcYaTNSHWw2HDuP6HsFxNisBag7b-2-N)](https://drive.google.com/open?id=1YcYaTNSHWw2HDuP6HsFxNisBag7b-2-N)

2019-08-25 11:52 = First teleop test.

2019-08-25 11:54 = Working on getting heading from Piksi GPS. We tested without RTK base station but the GPS was moving around too much.

2019-08-25 14:21 = Looks like fantastic progress.

2019-08-25 21:07 = Teleop test today <https://youtu.be/bQoep7JVkPg>

2019-08-25 21:37 = #droter, why is there an offset during the simulation when the tractor is turning? Is that related to the planner ?

2019-08-26 12:47 = I think the error comes from here <https://github.com/larics/pure_pursuit/blob/master/src/pure_pursuit.cpp#L224> We could weight the off path error more? We are working on a new pure pursuit controller based off of <https://github.com/AtsushiSakai/PythonRobotics/tree/master/PathTracking/pure_pursuit> It isn't finished yet so we are using the one from larics.

2019-08-26 16:32 = Has anyone tried Model Predictive Control? The results look really good in this video: <https://www.youtube.com/watch?v=4IO1zxsY4wU> Here is an explanation that I haven't watched yet: <https://www.mathworks.com/videos/understanding-model-predictive-control-part-1-why-use-mpc--1526484715269.html>

2019-08-26 16:40 = I was a little concerned that my results were not symmetric. As seen in the screen shots on August 9. (Oh, those weren't public. I'll post them here...) But I see my results are far superior to what you are getting. The big curves at 10 M radius look quite close. But the smaller curves at 3 m radius are starting to be distorted. Both of these have a 3 m look-ahead distance. The path follower is our proprietary Bezier based Pure Pursuit follower.

2019-08-26 16:48 = These are the two examples I was just talking about.[![](https://files.slack.com/files-pri/T676UDNG3-FMJ4FR865/three_rows.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FMJ4FR865/three_rows.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)[![](https://files.slack.com/files-pri/T676UDNG3-FMJ4FR8KB/0-0-0_to_0-0-180.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FMJ4FR8KB/0-0-0_to_0-0-180.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-08-26 17:01 = This was not my problem (exactly). It was caused by the fact that setup tool was overwriting the CAN init function. But in addition to my baud rate numbers it wiped out a couple of extra lines that I got from the original tutorial. I put them back in and it worked again. Then I figured out how to put those lines in my protected area so they don't get overwritten again.

2019-08-28 13:22 = Updated AgBot diagram[![](https://files.slack.com/files-pri/T676UDNG3-FMV5T97SA/agbot_lawn_tractor.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FMV5T97SA/agbot_lawn_tractor.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-08-28 13:23 = @

2019-08-28 16:14 = You could do your eStop circuit like this. (PS: Don't try to make wiring diagrams in Microsoft Paint...)[![](https://files.slack.com/files-pri/T676UDNG3-FMV45ULB1/image.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FMV45ULB1/image.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-08-28 16:50 = My eStop circuit on my Mini-Tractor looks something like this. The manual eStop must be on, the remote eStop relay must be on. The sense output lets me monitor that condition. The microcontroller enables also get a vote if either or both motors get power.[![](https://files.slack.com/files-pri/T676UDNG3-FMLTTJJKT/image.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FMLTTJJKT/image.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)


2019-09-01 21:10 = Steering angle sensor installed on the front axle and publishing raw position, and angular.z value 1.0 (left) to -1.0 (right). Code here: <https://drive.google.com/open?id=1H9ip4MGZyUVsJ-UBA7pz8caqeUk8vfbP>[![](https://files.slack.com/files-pri/T676UDNG3-FMZFNMJR4/screenshot_from_2019-09-01_06-54-26.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FMZFNMJR4/screenshot_from_2019-09-01_06-54-26.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-09-07 13:58 = Recording from the lawn tractor meeting: <https://youtu.be/OkiRQByQnxo>

2019-09-08 19:36 = Joystick node for the lawn tractor <https://github.com/ros-agriculture/tractor_teleop>


2019-09-16 16:23 = When I was ordering my replacement misalignment coupling I noticed they have a giant servo that is similar to the Super200 Servo. I had been looking at these on eBay but this one was right in front of me... It showed up this morning. I'll have to play with it and see if it performs any better the Super200. Hopefully it will. It does not come with the round adapter plate. Someone in California also has these cheaper, but they are labeled 380kg/cm instead of 180kg/cm. I would have to get one to test the speed. So I will probably order there if I get another one. <https://www.mpja.com/High-Torque-DC-Servo-Motor_Driver-180g_cm/productinfo/34108+MD> <https://www.mpja.com/High-Torque-DC-Servo-Motor_Driver-380kg_cm/productinfo/34109+MD> <https://www.ebay.com/itm/High-Torque-Servo-DC12V-24V-380kg-cm-Steel-Gear-for-Robot-Mechanical-Arm-USA/113876019425>


2019-09-17 15:02 = In the last couple of days I was thinking of making another pitch to people that are running their eStop through a microcontroller. I was envisioning some kind of switch that gives you normally closed contacts. You could insert "something" into the jaws of the switch to hold it open. You could have a cord attached to this "thing" so you could pull it out and the switch would close. So you could connect this to a gas engine magneto and kill the engine if you yank the "thing" out. This is probably similar to jet skis and ATVs that have lanyards so they don't get away from you when you fall off. To explain it I was thinking of a spring clothes pin for the switch and something like a popsicle stick that would get wedged between it. In real life you would probably want something more elaborate. But I figured this explanation would get the point across. And then I just found a picture of one! <http://www.hessmer.org/blog/wp-content/uploads/2010/07/2010-06-12-16-20-16-073.jpg> On this page: <http://www.hessmer.org/blog/page/3/>

2019-09-17 16:17 = I see from this post <https://rosagriculture.slack.com/archives/C9GQ188D9/p1532483079000187> that kyler is using a similar giant R/C servo.

2019-09-17 23:38 = I finally got my mini-tractor off the bench. I drove it 10 meters and updated the scale factor. After driving 10 meters (eye-balling it) it said 10.01 meters. Then I crank the steering to the left hard stop and drove in a circle a couple of times. I see the Ackermann odometry is smaller than the differential odometry. But I expected that.[![](https://files.slack.com/files-pri/T676UDNG3-FNFB2ESA0/2019-09-17_18_31_11-odomw09.ods_-_excel.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FNFB2ESA0/2019-09-17_18_31_11-odomw09.ods_-_excel.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)[![](https://files.slack.com/files-pri/T676UDNG3-FNHLN1JTZ/2019-09-17_18_32_10-odoma09.ods_-_excel.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FNHLN1JTZ/2019-09-17_18_32_10-odoma09.ods_-_excel.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-09-17 23:40 = Then I drove around a loop in the office to see what it would do. You can see the differential odometry came out fairly close to where it should be. It is not parallel by the end, but it is very encouraging. The Ackermann odometry failed miserably... But I expected it to not work. Now to figure out why.[![](https://files.slack.com/files-pri/T676UDNG3-FNFQV5YC8/2019-09-17_18_32_50-odomw11.txt_-_openoffice_calc.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FNFQV5YC8/2019-09-17_18_32_50-odomw11.txt_-_openoffice_calc.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)[![](https://files.slack.com/files-pri/T676UDNG3-FNFB4C8GL/2019-09-17_18_33_34-odoma11.txt_-_openoffice_calc.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FNFB4C8GL/2019-09-17_18_33_34-odoma11.txt_-_openoffice_calc.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-09-19 02:43 = I played with my odometry some more today. I decided my Ackermann algorithm was deficient and I added to it. But it still gives me the same kind of plot when I follow the same counter-clockwise pattern as before. But if I go the other direction I get a real cute flower pattern. But I am going to give up on it for the moment. I'll try it again after I replace the giant R/C servo.[![](https://files.slack.com/files-pri/T676UDNG3-FN60U5543/2019-09-18_21_37_06-odoma13.ods_-_excel.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FN60U5543/2019-09-18_21_37_06-odoma13.ods_-_excel.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)[![](https://files.slack.com/files-pri/T676UDNG3-FNB2MFX5X/2019-09-18_21_36_07-odoma12.ods_-_excel.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FNB2MFX5X/2019-09-18_21_36_07-odoma12.ods_-_excel.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)


2019-09-22 12:09 = PID tuning for steering using only Ki is about as far as I'm going to take it for right now. I am hopeful it will be good enough for testing. Out of the dozens of tests, these were the closest. The notes were to identify the obvious differences. `//float steer_Ki = 0.0034; // ok, but not great -1350 left gap, 1450 right gap - settles straight from left .75 - error -414 from right` `//float steer_Ki = 0.0033; //ok, but not great -1300 left gap, 1200 right gap - settles straight from left .75 - error -419 from right` `//float steer_Ki = 0.0032; // ok, but not great -1300 left gap, 1300 right gap - settles straight from left .75 - error -424 from right` `float steer_Ki = 0.0031; // ok, but not great -1370 left gap, 1485 right gap - settles straight from left .75 - settles straight from left .75 (~-390)` `//float steer_Ki = 0.0030; // ok, but not great -1600 left gap, 1700 right gap - settles straight from left .75 - settles straight from left .75 (-390)`[![](https://files.slack.com/files-pri/T676UDNG3-FNM08KWPJ/steer_ki___0.0031.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FNM08KWPJ/steer_ki___0.0031.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)


2019-09-23 19:04 = My other giant servos showed up today. They claim it is almost twice the torque but they list the same speed. So I assumed the gearbox had extra reduction. But when I tried the new ones they seem to be about the same speed. So maybe it just has a different motor that allows more current, which accounts for more torque. The $69 one has the most gain and starts and stops fairly abruptly. The new one has sufficient gain to track. The original Super200 has low gain and does not track well. The boards on the $69 unit and the $48 unit look very close, if not identical. But I assume the Chinese are quick to copy Chinese products just like they copy US products. <https://www.ebay.com/itm/High-Torque-Servo-DC12V-24V-380kg-cm-Steel-Gear-for-Robot-Mechanical-Arm-USA/113876019425>

2019-09-23 21:58 = Last Thursday night my robot "Blowed Up, Real Good". I just pulled it out of my car and checked it. All I did was blow a 10-amp fuse. I replaced that and all seems to be working again.

2019-09-25 15:07 = A few weeks ago, I was looking into what types of positioning systems might be viable for lawn mowers and smaller ag environments, especially those that have some challenges for consistent GPS coverage. One of the systems I sent an inquire to was Pozyx, located in Belgium. They have ultra wideband technology (UMB) that is accurate from 1 to 10 cm. Their Creator Kit includes 2 ?tags? that do not need an Arduino to work, but they are configured to work as an Arduino shield. The kit includes 4 ?anchor points?, the transmitters, that will cover 400-800m2. With the current regulations on signal strength, the anchor points are spaced around 55ft apart.

2019-09-25 15:08 = <https://www.pozyx.io/shop/product/creator-kit-lite-67>

2019-09-25 15:12 = I was shocked to get a phone call from Belgium! Michael, their VP of Sales and Marketing, called. He was very informative and easy to talk to. He forwarded this link about who is using this technology in the US.

2019-09-25 15:13 = <https://www.totallandscapecare.com/landscaping-equipment/irobot-enters-the-robotic-mower-market-with-terra/>

2019-09-25 15:13 = UWB is BOSS!! let me check this out

2019-09-25 15:20 = Michael?s email, he says it possible to get ranges of 250 to 300 ft. spacing on anchors.[![](https://files.slack.com/files-pri/T676UDNG3-FNC678Y6N/screen_shot_2019-09-25_at_8.42.17_am.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FNC678Y6N/screen_shot_2019-09-25_at_8.42.17_am.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-09-25 15:26 = The ?Creator Kit Light? sells for about $770 USD.

2019-09-25 19:51 = @ This is the system for the agbot robot.

2019-09-26 09:28 = Hey we try pozyx for and hight accuracy task, and it was quite a disappointment

2019-09-26 09:30 = Is really hard to get the configuration right :disappointed: and they where perturbation if you have any metal or something like that in the middle

2019-09-26 09:35 = If you only track one vehicle is possible <https://youtu.be/j8yC1El4Wjc?t=2426>

2019-09-26 09:36 = right now we are trying the t265

2019-09-26 13:20 = If you don't speak French here is a translation workaround. <http://translate.google.com> and use the voice input (mic) option. Then play the video. Not the best but does get some of the words.[![](https://files.slack.com/files-pri/T676UDNG3-FNKRUEDQ9/translation.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FNKRUEDQ9/translation.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-09-26 15:51 = cool:+1: Is there a part list somewhere available for update?

2019-09-26 16:09 = They have these on sale through 10-3-2019: <https://www.mpja.com/High-Torque-DC-Servo-Motor_Driver-180g_cm/productinfo/34108+MD/> Here are the other things on this particular sale: <https://www.mpja.com/Email-Special-12/products/588/>

2019-09-26 18:51 = I drove my vehicle around with the F9P RTK GPS. It looks like right hand circles really are a different size than left hand circles. There is no odometry here. Just the ecefx and ecefy values from the F9P. So they are in meters or centimeters or something like that. The image on the left is driving around the building. The image on the right is the initial driving in circles. It has a weird initial arc that does not line up with anything...[![](https://files.slack.com/files-pri/T676UDNG3-FNE1J0MU2/image.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FNE1J0MU2/image.png?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-09-26 19:15 = If I zoom in and look at the numbers... It looks like the big circle is 2.0 meters and the small circle is 1.5 meters. Which is what my odometry was telling me before I started trying to calibrate it away... So now I have to figure out why my mechanical system has two different turning diameters. It may not be fixable, but I need to know why.

2019-09-27 06:43 = There is an alternative to the Pozyx which is cheaper, and more accurete according to the specification. I have tried it, and was quite satisfied with it (to a certain extent). I have used for a recently published paper (<https://www.mdpi.com/1424-8220/19/16/3606>), and the video is now available online: <https://www.youtube.com/watch?v=G79w3trSPQM>. The system is called Marvelmind (<https://marvelmind.com>). And it has already a ROS package for it.


2019-09-27 18:16 = I took the board off one of the new servos. Partly I wanted to see what the pot connections looked like. Also it looked like it had a solder glob around the pot shaft that needed removed. When I got it apart it looks like they wedged that piece of aluminum foil between the shaft and the hole in the pot. So it wasn't solder. I didn't put it back in. It also looks like I can solder a wire onto the center terminal of the pot to get position feedback voltage.[![](https://files.slack.com/files-pri/T676UDNG3-FNFCSC274/dscn0757.jpg?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)](https://files.slack.com/files-pri/T676UDNG3-FNFCSC274/dscn0757.jpg?t=xoxe-211232464547-782899836837-782901771344-f69564514ae15f5ea225519857146990)

2019-09-27 18:52 = On my lawn tractor the Reverse Switch goes to ground when closed. // setup reverse switch pinMode(reverseSwitch, INPUT_PULLUP); I also added an external pullup resistor (10K ohm) between the teensy pin and 5 volts.

2019-09-28 12:10 = Given the conversation yesterday I thought you would find this interesting. <https://www.youtube.com/watch?v=GwRxrp4nzDA>

2019-09-28 12:14 = Also, there seems to be a version out there with a different pot installed. <https://www.ebay.com/itm/High-Torque-Servo-DC-12V-24V-380kg-cm-Steel-Gear-3600A-for-Large-Robot-ASME-MXB/264430489015?hash=item3d91490db7:g:4uQAAOSwKzVdU64Z>

2019-09-28 12:15 = @ When you get a chance, can you share which bracket you bought on ebay to hold this servo? I ordered the one on sale at MPJA.

2019-09-28 13:22 = I found one on Aliexpress <https://www.aliexpress.com/item/32810561810.html?spm=a2g0o.cart.0.0.2d163c0013McxY&mp=1>

2019-09-28 15:14 = I didn't find a bracket to mount the servo. I was just going to get a flat plate and drill 5 holes to screw the serrvo to. It was the shaft adapter that I ordered. If you search eBay for "ASMC Servo Motor Metal Gear Arm Plate" you can see them. Or you can use a pulley or sprocket which has a 8mm hole to put on the shaft.

2019-09-28 15:16 = The servo with the big pot is a special case. They used a 10-turn pot so the servo actually has a full 10 turns instead of a single turn.


<p>Converted from archives using a version of slack2html modified to include files such as images and then from html to wiki markdown using https://foliovision.com/seo-tools/pandoc-online and then edited.
