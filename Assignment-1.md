## Create a new ROS package similar to simple node example
```

catkin_create_pkg minimal_simulator geometry_msgs roscpp
```

## Use geometry_msgs::Twist to create a subscriber to topic:cmd_vel.
```

ros::Subscriber my_subscriber_object = nh.subscribe("cmd_vel", 1, myCallback);
```
###Twist has both the linear and angular velocities and from a callback function obtain the values
```

void myCallback(const geometry_msgs::Twist::ConstPtr& message_holder) 
{
    //Getting values for linear
    msg.linear.x = message_holder->linear.x;
    msg.linear.y = message_holder->linear.y;
    msg.linear.z = message_holder->linear.z;
    
    //gettinfg values for angular
    msg.angular.x = message_holder->angular.x;
    msg.angular.y = message_holder->angular.y;'
    msg.angular.z = message_holder->angular.z;    
}
```
##Work in progress