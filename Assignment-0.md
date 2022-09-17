## ROS Node Example

### Hello world Package
Open a terminal and use the following codes in your terminal:
#### To create catkin workspace
```

mkdir -p ros_ws/src
```
#### Go to the directory we just created
```

cd ros_ws/src
```
#### To initialize catkin workspace
```
catkin init --workspace 
```
#### To create ROS package (hello_world)
```
catkin_create_pkg hello_world std_msgs roscpp
```
Using the text editor of your choice you can edit the package.xml and CmakeLists.txt files to fix any errors you did when creating the package.

#### Go to the hello_world/src directory created
```
cd hello_world/src
```
#### Create a file named hello_world_node.cpp and Copy and Paste the following:
```
// Include the ROS C++ APIs
#include <ros/ros.h>

// Standard C++ entry point
int main(int argc, char** argv) {
  // Announce this program to the ROS master as a "node" called "hello_world_node"
  ros::init(argc, argv, "hello_world_node");
  // Start the node resource managers (communication, time, etc)
  ros::start();
  // Broadcast a simple log message
  ROS_INFO_STREAM("Hello, world!");
  // Process ROS callbacks until receiving a SIGINT (ctrl-c)
  ros::spin();
  // Stop the node's resources
  ros::shutdown();
  // Exit tranquilly
  return 0;
}
```
#### Go back to ros_ws directory
```
cd
cd ros_ws
```
#### To build your code use:
```
catkin_make
```
If errors occurs check inside package.xml and CmakeLists.txt files.
#### Use the following command:
```
source `/.zshrc
```
#### Open two new terminals on one start ROS with:
```
roscore
```
#### On the second terminal run our program with:
```
source `/.zshrc
rosrun hello_world hello world_node
```
#### Expected output should be:
![assignment0](https://user-images.githubusercontent.com/78276655/190875235-9e1ec4ce-9010-487d-b1c6-46f1a737820c.png)



