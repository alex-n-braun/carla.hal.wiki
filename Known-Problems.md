### (open) lesson 24 part 12, the arm isnt moving at all after the instructions

- Problem: there is a race condition between look away node and arm mover node
- Solution / Workaround: 
- Background: [here](https://github.com/udacity/robotics-nanodegree-issues/issues/104)


** update 8-Sep-2017
Unfortunately the only way to overcome this seems to be to introduce a delay before the look_away service is initiated. To run the service use "rosservice args /service_name" or simply "./look_away" (as described in the script below)

[safe_spawner.sh](https://github.com/udacity/simple_arm/blob/master/scripts/safe_spawner.sh)

The way I ran this in the end was to remove the two lines 

`  <!-- The look away node -->`

 `<node name="look_away" type="look_away" pkg="simple_arm"/>`

from ~/catkin_ws/src/simple_arm/launch/robot_spawn.launch
and then do:

>$ cd ~/catkin_ws

>$ catkin_make

>$ source devel/setup.bash

>$ cd src/simple_arm/scripts

>$ ./safe_spawner.sh

The contents of this are the ones above ofcourse.
