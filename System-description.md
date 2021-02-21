This page gives a high level understanding of how the system works.

## System Diagram
![rover diagram](https://github.com/robotique-udes/rover_udes/blob/master/doc/rover_diagram.jpg)
The system can be separated into 7 different subsystems for simplicity:
* Inputs: this subsystem includes all sensors and controls such as gamepads and joysticks
* Control: this subsystem up manages all commands sent to actuators
* Odometry: this subsystem manages the robots localization and movements
* Autonomous system: this subsystem manages the autonomous driving capability of the robot
* Visualization: this subsystem manages visualization of the robot's telemetry
* Arm: this subsystem manages the manipulation of the robot's arm
* Communication: this subsystem manages communication with the base station

## Inputs
### Gamepad
A [Logitech gamepad](https://www.logitechg.com/en-ca/products/gamepads/f310-gamepad.940-000110.html) is used for manually piloting the rover. The [ROS _joy_ package](http://wiki.ros.org/joy) is used to get the gamepad's button events and publish them to other nodes.

### Camera
USB cameras are used for the pilot to see what is around the robot. It is also used to detect and read markers such as [ArUco markers](https://docs.opencv.org/master/d5/dae/tutorial_aruco_detection.html#:~:text=Markers%20and%20Dictionaries,determines%20its%20identifier%20(id).&text=The%20marker%20size%20determines%20the%20size%20of%20the%20internal%20matrix.) an QR codes. The camera on the PTU (pan and tilt unit) will also be used to generate a panorama.
The ROS package used to stream the video feed is [video_stream_opencv](http://wiki.ros.org/video_stream_opencv)

### RGBD Camera
The [Intel RealSense D455](https://www.intelrealsense.com/depth-camera-d455/) is a depth camera, which means it can see in 3D. This is useful because it can be used to detect obstacles, which is essential for autonomous driving. It also contains an IMU, which can be useful to get rotational information and linear acceleration. The ROS package [_realsense2_](http://wiki.ros.org/realsense2_camera) is used to get the data from the camera and publish it to other nodes.
### Wheel encoders
There is a wheel encoder on each of the four wheel of the rover. Wheel encoders measure the rotation of each wheel. This information is important for the odometry subsystem as the amount of rotation can be converted to linear mouvement if you know the wheel's diameter. There is no node that publishes the encoder data directly. It is instead fetched by our own package [differential_drive](https://github.com/robotique-udes/rover_control/tree/master/differential_drive) which uses it as part of the odometry subsystem.

### IMU
IMU (inertial measurement unit) is a device containing sensors such as a magnetometer, a gyroscope and an accelerometer. It can be used to measure the angular position, angular velocity and linear acceleration. All of these measurements can be used to estimate the robot's odometry. The robot's IMU is the [Adafruit bno055 9-DOF Absolute Orientation IMU](https://www.adafruit.com/product/2472f?hidden=yes&main_page=product_info&products_id=2472&gclid=CjwKCAiAg8OBBhA8EiwAlKw3kve834jKFRUoOPD0YoXdcpFYsspKiAu1eREnT2ymyqxJZPfIpC1jWBoCU6sQAvD_BwE)

### GPS
The GPS makes it possible for the robot to localize itself in the world. It is essential to travel to a WGS84 coordinate. The GPS used is the [USGLOBALSAT BU-353-S4](https://www.amazon.ca/-/fr/USGlobalsat-BU-353-S4-USB-Receiver-Black/dp/B008200LHW/ref=dp_ob_title_wld) and the ROS package used to publish the data is the [nmea_navsat_driver](http://wiki.ros.org/nmea_navsat_driver).

## Control
This subsystem manages the commands sent to the actuators, i.e. the wheels and the PTU. <br/>
First of all, our ROS node [teleop_joystick](https://github.com/robotique-udes/rover_control/blob/master/rover_control/src/teleop_joystick.py) subscribes to the gampad's joy topic and published [twist](https://docs.ros.org/en/api/geometry_msgs/html/msg/Twist.html) velocity commands for both the wheels and the PTU. Both of these topics are subscribed by our ROS node [cmd_mux](https://github.com/robotique-udes/rover_control/blob/master/rover_control/src/cmd_mux.py) which also subscribes to other command sources such as the autonomous system and the GUI. Which source to output is decided based on the sources priority. The priority list is the following (a lower number is a higher priority):
1. manual commands (gamepad)
2. GUI commands
3. autonomous commands.

This ensures that if the autonomous system fails or the GUI fails or gives bad commands, the pilot can instantly do a manual override with the gamepad. After _cmd_mux_ publishes the commands, they will be executed by the our [PTU controller](https://github.com/robotique-udes/rover_drivers/blob/master/rover_arduino/src/main.cpp) node and our base velocity controller [differential_drive](https://github.com/robotique-udes/rover_control/tree/master/differential_drive)

## Odometry

## Autonomous system
The autonomous system is what enables the rover to drive to a destination on it's own while avoiding obstacles on it's path. Do do this, the [ROS navigation stack](http://wiki.ros.org/navigation) is used, which is comprised of these packages:
* move_base http://wiki.ros.org/move_base
* Cost Map costmap_2d http://wiki.ros.org/costmap_2d
* Cost Map Obstacle Layer http://wiki.ros.org/costmap_2d/hydro/obstacles
* Cost Map Static Layer http://wiki.ros.org/costmap_2d/hydro/staticmap
* Global Planner Navfn http://wiki.ros.org/navfn
* Local Planner base_local_planner http://wiki.ros.org/base_local_planner

All configurations specific to our robot can be found in our [rover_nav](https://github.com/robotique-udes/rover_control/tree/master/rover_nav) package.
Basically the inputs needed are it's local odometry message and frame to know where the robot is located, the point cloud from the RealSense camera to detect obstacles and a goal to reach. The output is a velocity command for the base velocity controller.

## Visualization

## Arm


