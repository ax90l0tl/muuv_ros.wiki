# Overview #
This package contains submodules to the drivers [here](https://git.whoi.edu/mural/drivers). Each driver will have its own wiki page and README.md with information on the API and how to use.

- [Adding New Drivers](https://git.whoi.edu/mural/muuv_tests/ros2_ws/-/wikis/Home/Muuv_ros/drivers#adding-new-drivers)
- [Using Drivers in Other Packages](https://git.whoi.edu/mural/muuv_tests/ros2_ws/-/wikis/Home/Muuv_ros/drivers#using-drivers-in-other-packages)

# Guide #

### Adding New Drivers ###
All external drivers have been placed into the src folder. The header files haven't been separated in order to link the drivers as git submodules.

ex) new driver called `cool_new_sensor` with the files `cool_new_sensor.h` and `cool_new_sensor.cpp` with a directory structure of:
```
├── cool_new_sensor
│   ├── examples
│   │   └── test.cpp
│   ├── cool_new_sensor.cpp
│   ├── cool_new_sensor.h
│   └── README.md
```

1. In the `drivers/CMakeLists.txt` file include the path to the drivers after your `find_package()`:
```
include_directories(src/cool_new_sensor)
```
2. Link your header files then add the library:
```
set(HEADER_FILES src/cool_new_sensor/cool_new_sensor.h)
add_library(cool_new_sensor SHARED src/cool_new_sensor/cool_new_sensor.cpp ${HEADER_FILES})
```
3. Target the include directories
```
target_include_directories(cool_new_sensor PUBLIC $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include> $<INSTALL_INTERFACE:include/cool_new_sensor>)
```
4. Export targets
```
ament_export_targets(cool_new_sensorTargets HAS_LIBRARY_TARGET)
```

5. Link to external C++ libraries
```
target_link_libraries(cool_new_sensor pigpiod_if2)
```
6. Install
```
install(
  TARGETS cool_new_sensor
  EXPORT cool_new_sensorTargets
  LIBRARY DESTINATION lib
  ARCHIVE DESTINATION lib
  RUNTIME DESTINATION bin
  INCLUDES
  DESTINATION include)
```

### Using Drivers in Other Packages ###

In the `package.xml` file of your package, include this line:
```
<depend>drivers</depend>
```

In the `CMakeLists.txt` file of your package, include this line after the `find_package(ament_cmake REQUIRED)`:
```
find_package(drivers REQUIRED)
```
When creating executables in the `CMakeLists.txt` file of your package, you have to link the exact driver to the executable.

ex) executable called `imu_node` that depends on the xsens_mti_i2c driver
```
target_link_libraries(imu_node drivers::xsens_mti_i2c)
```

In your ROS node, just include the name of the header file of the driver that you want to use:

ex) for the `imu_node`
```
#include "MTi.h"
```