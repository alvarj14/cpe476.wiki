## Video link:
```
https://youtu.be/ZueCaqsbFBM
```

## Final project

This mainly consist of making sure the components work and are able to be used to map.

## First check communication to Teensy

As previously done in other assignment Teensy should be waiting for a cmd_vel to start moving.

start Now using:
```
roslaunch nox nox_bringup.launch
```

After this you should use rostopic to confiorm cmd_vel is in the list

![image](https://user-images.githubusercontent.com/78276655/208324216-580a70c4-8d34-47aa-9de2-dd71799a7503.png)

The next step would be to test is sending a value to cmd_vel. For this we used:
```
rostopic pub /cmd_vel geometry_msgs/Twist -r 10 -- '[2.0, 0.0, 0.0]' '[0.0, 0.0, 0.0]'
```
This makes the robot move forward.

## Testing LiDAR scan

For this we make sure to have the lidar connected use the following command:
```
sudo chmod a+rw /dev/ttyUSB0
```

Start RpLidar package using:
```
roslaunch rplidar_ros rplidar.launch
```

Check rostopic list and look for scan:

![image](https://user-images.githubusercontent.com/78276655/208324414-52b40964-4ae1-42d3-a76d-e6d9038cc7f0.png)

Now start Rviz using:
```
rviz
```

After that command a window should open where we need to add our laserscan, change the map to laser and select the topic /scan.
If done right we see this:

![rviz](https://user-images.githubusercontent.com/78276655/208324527-3da1e49b-61bc-4fab-bea7-790939538018.png)

## Putting everything together.

Make sure to have fully built robot.

![image](https://user-images.githubusercontent.com/78276655/208324574-1c849fe7-6894-407d-8a51-987d90995313.png)

### Start Nox bringup

As previusly done use:
```
roslaunch nox nox_bringup.launch
```

### Start Hector slam

Use the command:
```
roslaunch hector_slam_launch tutorial.launch  
```

A window should open showing you the map created.

![image](https://user-images.githubusercontent.com/78276655/208324771-ef9ac5a7-1372-40b0-a377-e357ad167bda.png)

### Movement control

We can use a ps4 control or teleop. In this case I used teleop

Use the command:
```
rosrun teleop_twist_keyboard teleop_twist_keyboard.py
```

We see the following:

![image](https://user-images.githubusercontent.com/78276655/208324808-db48f192-e173-4161-8f23-c3bd63b4e67b.png)

And now we can use the keyboard to move around.

### Saving the map

After moving a map we can save the map created using:
```
rosrun map_server map_saver -f my_map 
```
