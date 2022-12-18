## Video Link
```
https://youtu.be/iS3qJ1RmQNc
```
## Communication between Robot and Ros using rosserial.
For this assignment I used Nox to demonstrate the communication between my components and ROS.
The code for Nox was download from:
```
https://github.com/venki666/CpE476_demos
```
## First Step load nox to the teensy using your pc.

![image](https://user-images.githubusercontent.com/78276655/208322687-09432247-56e5-4d3a-88ac-0307b6d037e9.png)

After a successful upload connect Teensy to one of the USB port on Jetson Nano.
The reason is because now the Teensy will be waiting for a cmd_vel message to start moving the motors.

## Second step start nox bringup

After installing the nox package for ros we need to run it using:
```
roslaunch nox nox_bringup.launch
```
It should display this:

![image](https://user-images.githubusercontent.com/78276655/208322793-7789f75b-9666-4f9b-a651-5bd76af8111d.png)

Now if we do a rostopic list we should see this:

![image](https://user-images.githubusercontent.com/78276655/208322811-6f50ec0a-46ab-49d5-ab33-8aa26ef68a07.png)

As we can see there is a cmd_vel which we can send data to start moving the robot.

