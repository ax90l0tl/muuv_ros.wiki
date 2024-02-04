# Overview 

Nothing much here. This package was made in case there were several different muuv_sim packages. You can build all the muuv_sim packages with:
```
colcon build --packages-up-to muuv_sim
```
This will build muuv_sim_control and muuv_sim description.

# Launch Files

1. `muuv_sim.launch.py`
    - This launches the gazebo world, a robot spawner, and the thruster manager for Plankton

