## Video link
```
https://youtu.be/3ZiykXCUxdA
```
## We will start by using the example provided in the following link:
```
https://github.com/venki666/CpE476_demos/tree/master/2022/AdafruitDriver
```
## Colins test
This test is a modified version which uses our components.

### Visual Studio and Platformio
Create a new project from platformio in visual studio. Select the right board.
Make sure the file platformio.ino contains the following lines
```
[env:teensy41]
platform = teensy
board = teensy41
framework = arduino
lib_deps = adafruit/Adafruit Motor Shield V2 Library@^1.1.0
```
### Running the program
After compiling make sure you have your teensy connected. Upload the program to your teensy.

To test the code change the values at the last function called loop.

Line 134
```
colin.drive(2, 0.0);
```
The first value is for linear velocity and the second for angular.
By changing those values the robot should move forward or backwards or at different angles.

For example:
```
colin.drive(-2, 0.0);
```

This will result of a linear speed of 2 but since it has a negative sign it is moving counterclockwise.

 
