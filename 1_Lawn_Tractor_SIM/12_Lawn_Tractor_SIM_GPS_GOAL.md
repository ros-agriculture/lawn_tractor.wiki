### Launch

    docker run -p 6080:80 --device=/dev/input/js0 rosagriculture/tractor_sim

![Image](http://i.imgur.com/2GuFGiZ.png)

In the browser we go to

        http://localhost:6080

![Image](http://i.imgur.com/Ahhj4GN.png)

launch ROS Lawn Tractor..

![Image](http://i.imgur.com/wHdGR8P.png)



![Image](http://i.imgur.com/RMf51cI.png)

### gps-goal

Install packages


    $ sudo apt-get install ros-kinetic-gps-goal hugin-tools enblend

    $ sudo apt-get install ros-kinetic-swri-transform-util


We ensure [where we are](https://www.google.com/maps/place/35%C2%B053'07.6%22S+62%C2%B042'30.3%22W/@-35.8855343,-62.7083453,43m/data=!3m1!1e3!4m5!3m4!1s0x0:0x0!8m2!3d-35.885455!4d-62.7084063)..

![image](http://i.imgur.com/KTYkh62.png)

what will be our starting pointand we look for a nearby point where we want to move the tractor, [like this one](https://goo.gl/maps/rxA9w8v4TwbXjH8t8)

![image](http://i.imgur.com/brL5hrw.png)

lat -35.885442 lon -62.707933..

Now we have all the necessary data to execute the code. In this case, we must use TERMINATOR again, because we will have to use multiple windows in the CLI at the same time. So, in the first window we put ..

    $ roslaunch gps_goal gps_goal.launch

![image](http://i.imgur.com/Kd4hppc.png)

in the second window we put


    $ rostopic pub /local_xy_origin geometry_msgs/PoseStamped '{ header: { frame_id: "/map" }, pose: { position: { x: -62.7084063, y: -35.885455 } } }' -1

![image](http://i.imgur.com/9xQWK1K.png)

and in the third window we put...

    $ rostopic pub /gps_goal_fix sensor_msgs/NavSatFix "{latitude: -35.885442, longitude: -62.707933}" -1

and We quickly return to rviz to see the displacement of the tractor

![image](http://i.imgur.com/zbbrRjj.png)


Well, that was nice; but it would be great if it went back to its point of origin .. then in the third window we pu..

    $ rostopic pub /gps_goal_fix sensor_msgs/NavSatFix "{latitude: -35.885455, longitude: -62.7084063}" -1


big success


![image](https://media.giphy.com/media/yJsnOLRuhRTNc4kDaB/giphy.gif)


![image](https://media.giphy.com/media/FU3Ls2S9vo91jWKYLc/giphy.gif)
