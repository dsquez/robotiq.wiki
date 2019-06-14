Welcome to the robotiq wiki!

Installation tutorial: `http://wiki.ros.org/robotiq`

Usage tutorial: `http://wiki.ros.org/robotiq/Tutorials/Control%20of%20a%202-Finger%20Gripper%20using%20the%20Modbus%20RTU%20protocol%20%28ros%20kinetic%20and%20newer%20releases%29`

# Installation and setup
Create a workspace and src folder, then:

`git clone https://github.com/dsquez/robotiq.git`

This is a source. You will need to `rosdep install` or something like that to be able to build the workspace.

You need to get these dependencies:

`rosdep install robotiq_modbus_tcp`

`sudo apt-get install ros-kinetic-soem`

Add yourself to the dialout group to access usb.

`sudo usermod -a -G dialout $USER`

# Usage
The launch files do not launch `roscore`. You will need to launch `roscore` or have another instance of `roscore` running. To use the DroneStick, you need vicon, so instead of `roscore` I source my vicon directory and launch:

`roslaunch vicon_bridge vicon.launch`

Then, in another terminal:

`source path/to/robotiq/devel/setup.bash`

`rosrun robotiq_2f_gripper_control Robotiq2FGripperRtuNode.py /dev/ttyUSB0`

Modify the ttyUSB0 to match where the USB is plugged in.

To manually control the gripper, open another terminal:

`source path/to/robotiq/devel/setup.bash`

`rosrun roboti1_2f_gripper_control Robotiq2FGripperSimpleController.py`

This will allow you to enter commands into the terminal to send to the gripper.

To use the DroneStick, open another terminal:

`source path/to/robotiq/devel/setup.bash`

`rosrun robotiq_2f_gripper_control Robotiq2FDroneStick.py`

This will end the SimpleController in the other terminal. Only one can run at once.
