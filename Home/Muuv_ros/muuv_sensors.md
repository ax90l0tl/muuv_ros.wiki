# Overview
This package has nodes for the imu and the bar30 (the lps sensor hasn't been implemented yet).

# Imu_node

### Launch
```
ros2 launch muuv_sensors imu_node.launch.py
```

### Publisher
- [sensor_msgs/msg/Imu](https://docs.ros2.org/latest/api/sensor_msgs/msg/Imu.html)

### Parameters
- **`pi_address` (string)**: IP address of the Raspberry Pi where pigpio is running. `Default: "192.168.8.157"`
- **`pi_port` (string)**: Port for pigpio communication. `Default: "8888"`
- **`pub_topic` (string)**: ROS topic where IMU data will be published. `Default: "imu_data"`
- **`rate` (integer)**: Rate at which IMU data is published in Hz. `Default: 30`

You can modify these parameters in the `imu_node.cpp` file, pass them as command-line arguments when launching the node, or change them in a launch file/config file.


# Bar30_node

### Launch
```
ros2 launch muuv_sensors bar30_node.launch.py
```

#### Publisher
- [geometry_msgs/msg/PoseWithCovarianceStamped](https://docs.ros2.org/latest/api/geometry_msgs/msg/PoseWithCovarianceStamped.html)

**The pose message is mainly for the robot localization ekf node. A lighter message such as float64 can be used instead if all you need is depth.

### Parameters
- **`pi_address` (string)**: IP address of the Raspberry Pi where pigpio is running. Default: "192.168.8.157"
- **`pi_port` (string)**: Port for pigpio communication. `Default: "8888"`
- **`rate` (integer)**: Rate at which sensor data is published in Hz. `Default: 30`
- **`fluid_density` (double)**: Fluid density used for depth calculations. `Default: 1029.0`
- **`pub_topic` (string)**: ROS topic where sensor data will be published. `Default: "depth_sensor"`

You can modify these parameters in the `bar30_node.cpp` file, pass them as command-line arguments when launching the node, or change them in a launch file/config file.
