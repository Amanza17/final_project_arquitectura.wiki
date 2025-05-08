# 🗣️ Communication between the computers.

## Specifications
Both computers have to be on the same network and should have the same ROS_DOMAIN_ID
```bash
export ROS_DOMAIN_ID=17
```

## Topics

### /arrival
When the Robot arrives to the destination, sends '0', then it will wait a few seconds and will return to base. When it arrives back to base, it will send another '0', that will indicate the main PC that the Robot is available again.

### /exit
When the Robot leaves the base position, it publishes '0' in this topic. That indicates the main PC that the robot has started the navigation to the classroom.

### /real_destination
The main pc publishes the real destination in this topic (with parser) and then, the navigation client in the other (Kobuki) is subscribed to this topic. This topic is type std_msgs/msg/Int32, depending on the number received (1 to 7) it would go to one position or another.
