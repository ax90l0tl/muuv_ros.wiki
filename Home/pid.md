# Overview #
Includes a C++ pid implementation based on the ROS1 [**library**](http://wiki.ros.org/pid) and a pid component node. More info about ROS2 components [**here**](https://docs.ros.org/en/foxy/Concepts/About-Composition.html) and [**here**](https://roscon.ros.org/2019/talks/roscon2019_composablenodes.pdf).

- [Launch Files](https://git.whoi.edu/mural/muuv_tests/ros2_ws/-/wikis/Home/pid#launch-files)
- [Nodes](https://git.whoi.edu/mural/muuv_tests/ros2_ws/-/wikis/Home/pid#nodes)
- [Import](https://git.whoi.edu/mural/muuv_tests/ros2_ws/-/wikis/Home/pid#import)

# Launch Files #
1. `muuv.pid.launch.py`
    - Launches 4 pid controllers for x, roll, pitch, and yaw axes, rates can be configured in this file
2. `pid.launch.py`
    - Launches 6 pid controllers for x, y, z, roll, pitch, yaw axes, rates can be configured in this file
3. `single_node.launch.py`
    - Launches a single pid node, rates can be configured in this file

# Nodes #

# pid_component

## Parameters

Before running the PID Component node, you can configure its behavior by editing the node's parameters. The following parameters are available:

- **`ctrl_effort_name` (string)**: The name of the topic where the control effort output will be published. `Default: "ctrl_effort"`
- **`setpoint_name` (string)**: The name of the topic where the setpoint values will be received. `Default: "setpoint"`
- **`state_name` (string)**: The name of the topic where the state values will be received. `Default: "state"`

### PID Controller Gains

You can also configure the PID controller gains for your specific control application:

- **`P_gain` (double)**: Proportional gain (P) for the PID controller. `Default: 1.0`
- **`I_gain` (double)**: Integral gain (I) for the PID controller. `Default: 1.0`
- **`D_gain` (double)**: Derivative gain (D) for the PID controller. `Default: 1.0`
- **`I_lim` (double)**: Integral windup limit. `Default: 5.0`
- **`Out_lim` (double)**: Output limit for the PID controller. `Default: 10.0`
- **`antiwindup` (double)**: Anti-windup coefficient. `Default: 100.0`
- **`pid_enable` (boolean)**: Enable or disable the PID controller. `Default: true`
- **`angle_wrap_compensation` (boolean)**: Enable or disable angle wrap compensation. `Default: false`
- **`cutoff_frequency` (double)**: Cutoff frequency for the PID controller. `Default: 10.0`

### Rate and Quality of Service

- **`rate` (integer)**: The rate at which the PID controller is executed in Hz. `Default: 20`
- **`enableQOS` (boolean)**: Enable or disable Quality of Service (QoS) settings for message filtering. `Default: false`

### Publisher
- ctrl_effort - [custom_msg_srv/msg/Float64Stamped.msg](https://git.whoi.edu/mural/muuv_tests/ros2_ws/-/wikis/uploads/29b89a52b31a83f4c686519acba1470e/Float64Stamped.msg)

### Subscribers
- setpoint - [custom_msg_srv/msg/Float64Stamped.msg](https://git.whoi.edu/mural/muuv_tests/ros2_ws/-/wikis/uploads/29b89a52b31a83f4c686519acba1470e/Float64Stamped.msg)
- state - [custom_msg_srv/msg/Float64Stamped.msg](https://git.whoi.edu/mural/muuv_tests/ros2_ws/-/wikis/uploads/29b89a52b31a83f4c686519acba1470e/Float64Stamped.msg)



# Import #
The pid.cpp file is ROS-independent. TO use it in other packages, add the following to your packages `CMakeLists.txt` and `package.xml`:

`CMakeLists.txt`
```
find_package(pid REQUIRED)

# add your executables here
# add_executable()

# replace example_executable with the executable above
target_link_libraries(example_executable pid::pid)
```
`package.xml`
```
<depend>pid</depend>
```

Then add the following to your node file/header file:
```
#include "pid/pid.hpp"
```