# Overview #
Also nothing much here. This package was made in case there were several different muuv packages. You can build all the muuv packages with:

```
colcon build --packages-up-to muuv_ros
```

This will build muuv_control, muuv_msgs, muuv_sensors, etc.

# Launch Files #
1. `test.launch.py` (**GIVES ERRORS**)
    - Launches the imu node and the [`full_system.launch.py`](https://git.whoi.edu/mural/muuv_tests/ros2_ws/-/wikis/Home/Muuv_ros/muuv_control/#launch-files) from muuv_control

# Nodes #
There are a couple nodes which I wrote in the beginning, but are useless now. 

# imu_repub

Performs Euler conversion of imu and setpoint messages and republishes to individual [custom_msg_srv/msg/Float64Stamped.msg](uploads/29b89a52b31a83f4c686519acba1470e/Float64Stamped.msg). This was meant to be used with the [pid_component](https://git.whoi.edu/mural/muuv_tests/ros2_ws/-/wikis/Home/pid#pid_component)

## Parameters
- **`imu.x` (string)**: The name of the topic where imu x-acceleration information is received. `Default: "imu_x"`
- **`imu.y` (string)**: The name of the topic where imu y-acceleration information is received. `Default: "imu_y"`
- **`imu.z` (string)**: The name of the topic where imu z-acceleration information is received. `Default: "imu_z"`
- **`imu.rx` (string)**: The name of the topic where imu x-rotation information is received. `Default: "imu_rx"`
- **`imu.ry` (string)**: The name of the topic where imu y-rotation information is received. `Default: "imu_ry"`
- **`imu.rz` (string)**: The name of the topic where imu z-rotation information is received. `Default: "imu_rz"`
- **`setpoint.x` (string)**: The name of the topic where setpoint x-acceleration information is received. `Default: "setpoint_x"`
- **`setpoint.y` (string)**: The name of the topic where setpoint y-acceleration information is received. `Default: "setpoint_y"`
- **`setpoint.z` (string)**: The name of the topic where setpoint z-acceleration information is received. `Default: "setpoint_z"`
- **`setpoint.rx` (string)**: The name of the topic where setpoint x-rotation information is received. `Default: "setpoint_rx"`
- **`setpoint.ry` (string)**: The name of the topic where setpoint y-rotation information is received. `Default: "setpoint_ry"`
- **`setpoint.rz` (string)**: The name of the topic where setpoint z-rotation information is received. `Default: "setpoint_rz"`

## Subscribers
- **`imu_data`**: [sensor_msgs/msg/Imu](http://docs.ros2.org/galactic/api/sensor_msgs/msg/Imu.html).
- **`setpoint`**:[geometry_msgs/msg/TransformStamped](http://docs.ros2.org/galactic/api/geometry_msgs/msg/TransformStamped.html).

## Publishers
- **`imu_x`**: [custom_msg_srv/msg/Float64Stamped.msg](uploads/29b89a52b31a83f4c686519acba1470e/Float64Stamped.msg).
- **`imu_y`**: [custom_msg_srv/msg/Float64Stamped.msg](uploads/29b89a52b31a83f4c686519acba1470e/Float64Stamped.msg).
- **`imu_z`**: [custom_msg_srv/msg/Float64Stamped.msg](uploads/29b89a52b31a83f4c686519acba1470e/Float64Stamped.msg).
- **`imu_rx`**: [custom_msg_srv/msg/Float64Stamped.msg](uploads/29b89a52b31a83f4c686519acba1470e/Float64Stamped.msg).
- **`imu_ry`**: [custom_msg_srv/msg/Float64Stamped.msg](uploads/29b89a52b31a83f4c686519acba1470e/Float64Stamped.msg).
- **`imu_rz`**: [custom_msg_srv/msg/Float64Stamped.msg](uploads/29b89a52b31a83f4c686519acba1470e/Float64Stamped.msg).
- **`setpoint_x`**: [custom_msg_srv/msg/Float64Stamped.msg](uploads/29b89a52b31a83f4c686519acba1470e/Float64Stamped.msg).
- **`setpoint_y`**: [custom_msg_srv/msg/Float64Stamped.msg](uploads/29b89a52b31a83f4c686519acba1470e/Float64Stamped.msg).
- **`setpoint_z`**: [custom_msg_srv/msg/Float64Stamped.msg](uploads/29b89a52b31a83f4c686519acba1470e/Float64Stamped.msg).
- **`setpoint_rx`**: [custom_msg_srv/msg/Float64Stamped.msg](uploads/29b89a52b31a83f4c686519acba1470e/Float64Stamped.msg).
- **`setpoint_ry`**: [custom_msg_srv/msg/Float64Stamped.msg](uploads/29b89a52b31a83f4c686519acba1470e/Float64Stamped.msg).
- **`setpoint_rz`**: [custom_msg_srv/msg/Float64Stamped.msg](uploads/29b89a52b31a83f4c686519acba1470e/Float64Stamped.msg).


# pid_recombiner
Recombines all the individual pid messages after imu_repub split up all the data to the pid components

## Parameters
- **`ctrl_effort.x` (string)**: The name of the topic where ctrl_effort x-acceleration information is received. `Default: "ctrl_effort_x"`
- **`ctrl_effort.y` (string)**: The name of the topic where ctrl_effort y-acceleration information is received. `Default: "ctrl_effort_y"`
- **`ctrl_effort.z` (string)**: The name of the topic where ctrl_effort z-acceleration information is received. `Default: "ctrl_effort_z"`
- **`ctrl_effort.rx` (string)**: The name of the topic where ctrl_effort x-rotation information is received. `Default: "ctrl_effort_rx"`
- **`ctrl_effort.ry` (string)**: The name of the topic where ctrl_effort y-rotation information is received. `Default: "ctrl_effort_ry"`
- **`ctrl_effort.rz` (string)**: The name of the topic where ctrl_effort z-rotation information is received. `Default: "ctrl_effort_rz"`

## Subscribers
- **`ctrl_effort_x`**: [custom_msg_srv/msg/Float64Stamped.msg](uploads/29b89a52b31a83f4c686519acba1470e/Float64Stamped.msg).
- **`ctrl_effort_y`**: [custom_msg_srv/msg/Float64Stamped.msg](uploads/29b89a52b31a83f4c686519acba1470e/Float64Stamped.msg).
- **`ctrl_effort_z`**: [custom_msg_srv/msg/Float64Stamped.msg](uploads/29b89a52b31a83f4c686519acba1470e/Float64Stamped.msg).
- **`ctrl_effort_rx`**: [custom_msg_srv/msg/Float64Stamped.msg](uploads/29b89a52b31a83f4c686519acba1470e/Float64Stamped.msg).
- **`ctrl_effort_ry`**: [custom_msg_srv/msg/Float64Stamped.msg](uploads/29b89a52b31a83f4c686519acba1470e/Float64Stamped.msg).
- **`ctrl_effort_rz`**: [custom_msg_srv/msg/Float64Stamped.msg](uploads/29b89a52b31a83f4c686519acba1470e/Float64Stamped.msg).

## Publishers
- **`target`**: [geometry_msg/msg/Twist.msg](https://docs.ros2.org/galactic/api/geometry_msgs/msg/Twist.html).



# pid_recombiner_sync
Does the same thing as pid_recombiner but syncs up all the messages so that the node only outputs when it has all the ctrl_effort messages. Requires the [enableQOS](https://git.whoi.edu/mural/muuv_tests/ros2_ws/-/wikis/Home/pid#parameters) setting for pid_components to be `true`.

All the parameters, subscribers, and publishers are the same as pid_recombiner