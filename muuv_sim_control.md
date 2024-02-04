# Overview
Thruster manager allocator for Plankton from the [**UUV sim docs**](https://uuvsimulator.github.io/packages/uuv_simulator/docs/tutorials/config_thruster_manager/).

# Run
1. Launch the gazebo world:
```
ros2 launch uuv_gazebo_worlds empty_underwater_world.launch
```
2. Spawn a robot named muuv_sim:
```
ros2 launch <ROBOT_NAME>_description upload.launch.py
```

3. Launch the thruster manager node: 
```
ros2 launch <ROBOT_NAME>_control start_thruster_manager.launch.py
```
4. Publish a [**Wrench**](https://docs.ros2.org/latest/api/geometry_msgs/msg/Wrench.html) message to `muuv_sim/thruster_manager/input`

