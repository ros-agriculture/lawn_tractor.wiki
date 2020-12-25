### Launch

    docker run -p 6080:80 --device=/dev/input/js0 rosagriculture/tractor_sim

![Image](https://i.imgur.com/2GuFGiZ.png)

we type in the address bar of the browser

        http://localhost:6080


![Image](https://i.imgur.com/Ahhj4GN.png)

we open the ROS Lawn Tractor shortcut

![Image](https://i.imgur.com/wHdGR8P.png)

and we should be seen this..


![Image](https://i.imgur.com/RMf51cI.png)

and we took a look at RobotModel and GPS

![Image](https://i.imgur.com/sIjSmzl.png)

open terminator

![Image](https://i.imgur.com/eeiFg2V.png)

and we are going to find our false gps position ..


    $ rostopic echo /false_gps

![Image](https://i.imgur.com/swPE5ML.png)

remember that my values are false .. I live in Argentina, South America and that is why all the positioning values are negative ..
Obviously if you want to use your own values, you can do so by modifying the following file.


    nano /root/tractor_ws/src/ros_lawn_tractor/lawn_tractor_sim/scripts/odom_to_lla.py



![Image](https://i.imgur.com/bEfPsC7.png)

that in my case take it out from [here](https://goo.gl/maps/XzWZTHsk2JTm6S7r8)..

![image](https://i.imgur.com/0pxlARC.png)

olat = -35.885455
olon = -62.708406

## Cardinal points within rviz

Inside r-viz the tractor is cardinally positioned like this. E = East, O = West = West. therefore and as seen in the image, the tractor is looking with its trunk to the east and with its tail to the west.

![Image](https://i.imgur.com/vYrIQwt.png)
