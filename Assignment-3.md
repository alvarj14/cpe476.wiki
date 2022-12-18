## Link to Demo
```
https://www.youtube.com/watch?v=RzMDYs7h_28
```
##PID and Pi comparison
For this assignment we modified a file to control turtlesim with a PI and PID algorithm.

## My code link
```
https://github.com/alvarj14/cpe476/tree/main/assignments/assignment3
```
From the file name we can see I modified go_to_goal_x_y.cpp for this assignment.

This were the main changes:
```
void setVelocity() {

 ros :: Rate loop_rate(10);
   
     double linear_error = 0;
     double angular_error = 0;
     double derivative = 0;
     double old_error = 0;
 /*
  double distanceToWaypoint = getDistanceToWaypoint();
  double headingError = getHeadingError();
  linear += (distanceToWaypoint*dt);
  proportional = kp*linear;
  
  integral = integral + linear;
  
  derivative = ((linear - old_error)/dt)*kd;
  
  old_error = linear;
  
  double r = proportional + integral + derivative;
  */
 
  // If we are not yet at the waypoint
  while (ros :: ok() && (abs(getDistanceToWaypoint()) > distanceTolerance)) {
      double dist = getDistanceToWaypoint();
      derivative = (dist - old_error)/dt;
      derivative *= kd;
      linear_error += (dist * dt);
      
      double speed = dist + (ki * linear_error)+derivative;
      double ang = atan2(waypointGoal.y - current.y, waypointGoal.x - current.x);
      
      angular_error += (ang * dt);
      
      double angular_speed = kp * ang + ((1 / 100) * angular_error);
      velCommand.linear.x = speed;
      velCommand.angular.z = angular_speed;
	loop_rate.sleep();
          ros :: spinOnce();
  }
}
```
## Changes made:
The setVelocity function now has a PID algorithm in it. 
To compare it with a PI algorithm I change the D constant value to 0 so that it does not contribute.

##Testing PI

I needed 3 terminals for this

First terminal used for:

```

roscore
```

Second terminal to start turtlesim node:
```
rosrun turtlesim turtlesim_node  
```

Third terminal to start our code:
```
rosrun turtlesim_cleaner go_to_goal_x_y  
```
It should look like this:

![assignment3_4_terminals](https://user-images.githubusercontent.com/78276655/208270562-2e72ca8e-cd51-471e-8a51-116996f70912.png)

and the turtle should have moved like this:

![image](https://user-images.githubusercontent.com/78276655/208270611-d784dd07-0dc1-4eb6-8cc9-271f52378a7b.png)

## Repeat the previous but for PID 
Set the D of PID values to a non zero value.
It is line 33.
```
double kd = 0;
```



