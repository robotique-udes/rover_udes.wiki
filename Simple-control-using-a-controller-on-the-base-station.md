# Driving the rover remotely using a controller on the base station
## Rover setup
Plug the jetson to its 5V USB battery pack.
The green LED should turn on and stay on.

Plug the antenna to the jetson. Make sure that you don't plug the POE in the jetson, at this could cause problems.
The POE should be plugged in the antenna radio.

Plug the CANbus to USB converter to the jetson using a micro-USB to USB cable.

```
!!! Important !!!
Make sure that the CANbus to USB converter is NOT plugged in to the jetson when it boots, as it can't boot if the CANbus to USB converter is plugged in.
```

## Base station setup
Power up the second antenna.
On any base station computer, execute the following commands:
```
export ROS_MASTER_URI=http://192.168.1.254:11311
```
In the following command, make sure to replace the `<your ip number here>` placeholder with your actual IP last number.
```
export ROS_IP=192.168.1.<your ip number here>
```
```
ssh rover@192.168.1.254
```
The password is `roverudes`.
Move to the `rover_control` folder.
```
roscd rover_control/..
```
Initialize the canbus interface (the CANbus to USB adapter needs to be plugged in the jetson, and the drives need to be powered on.
```
./modprobe-setup.sh
```
Launch the drives node:
```
roslaunch rover_control motor_drivers.launch
```
If the nodes spits a lot of red, kill it, and try again. If it works, it should display something like this:
```
[ WARN] [1646267758.107408992]: Motor ID 1 : 1
[ WARN] [1646267758.127789545]: Motor ID 2 : 2
[ WARN] [1646267758.129881211]: Motor ID 3 : 3
[ WARN] [1646267758.140614027]: Motor ID 4 : 4
```
Plug the gamepad controller to the base station computer.
In another terminal, launch the teleoperation node
```
roslaunch rover_base simple_teleoperation.launch
```
## Controlling the rover
The gamepad has two deadman: the two shoulder buttons. Press them both at the same time, and then control the rover using the left joystick.
