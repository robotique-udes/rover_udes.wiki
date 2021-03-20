When using the robot simulation, all the ROS master and all of the nodes are run locally on one machine. However, when using the real robot, it is necessary to distribute the nodes over multiple machines (on the robot and on the base station computers).<br><br>
Luckily, ROS enables any number of slaves (base station computers) of connecting seamlessly to a master (robot). With this multi-machine setup, it is possible to connect to any topic, no matter where it is run, which means the nodes can be distributed in any fashion, as long as the network bandwith alows it.<br><br>
In our case, since the bandwith is limited, we want to run as many nodes as possible on the robot and only run the ones thath <i>can't</i> be run on the robot on the base station. Those nodes inclue teleoperation, telemetry, visualization, etc.

## Finding the IP adresses
If you connect to the robot by connecting to it's wifi hotspot you can find the slave IP with the following command:
```bash
ifconfig
```
You will find the IP after the `inet` tag of your wifi interface. To find the robot's IP adresse use the following command:
```bash
ip r
```
The master IP is the one written after `default via`

## Before connecting to the robot
Before you can connect to the robot, you need to setup some parameters.<br>
Open the file `.bashrc` which is located in your home folder. It is a hidden file so you'll need to make hidden files visible to see it.
At the end of the file add the following lines and make sure to change the IP adresses to the correct ones.
```bash
alias rover_multi_machine='export ROS_MASTER_URI=http://<master_ip>:11311
export ROS_HOSTNAME=<slave_ip>
export ROS_IP=<master_ip>'
```
This creates an alias (function) that will export the connection parameters easily instead of always writing the whole thing everytime. Note that if one of the IP adresses changes, you'll need to edit the alias.

**Note:** A similar process needs to be done on the master, but this should already have been done automatically on startup. In this case, all of the IP adresses need to be set to the master IP adress

## Connecting to the robot
In order to connect to the robot you need to know the robot's IP adress as well as your computer's. We'll refer to the robot as the master since that's where the ROS master is run and your computer as the slave. All following commands are done from your computer.<br><br>

First we'll launch the ROS master on the robot. Open a terminal and connect to the robot via SSH. Remember to change `<user>` to the robot computer's user and `<master_ip>` to th robot's IP adress.
```bash 
ssh -X <user>@<master_ip>
```
You will be prompted for the robot's password and then you will be connected to the robot as if the terminal was opened on the robot. Start a  ROS master.
```bash
roscore
```
Keep that terminal open, if you close it the ROS master will also close. The same is true for any other process opened in SSH.<br>
Now, open a new terminal
```bash
rover_multi_machine
rostopic list
```
The first line exports the connection parameters and the second line will list all the topics, confirming that you have successfully connected to the ROS master. If it says that it is unable to find a ROS master, verify that the master is running on the robot and that the IP adresses are correct.<br>
**Note:** For any new terminal you open that you want connected to the remote ROS master, you have to do the exports first.
To launch more nodes on the robot, repeat the process of opening a new terminal and SSHing into.