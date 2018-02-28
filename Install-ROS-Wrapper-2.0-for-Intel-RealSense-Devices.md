Welcome to the **ROS Wrapper 2.0 Depth Sensing** wiki! 


| Model         | Firmware      |
| ------------- |:-------------:| 
| D400          | 5.08.15.0 +   | 
| SR300         | 3.10.10.0 +   |   

Below are instructions to run ros on the Intel realsense Camera.

**Prerequisite:** Follow the instructions from [IntelRealSense/librealsense](https://github.com/IntelRealSense/librealsense/blob/development/doc/installation.md) to install librealsense and clone the package to `~/catkin_ws/src`.

**Step 1:** Download Source Code (.zip) from [intel-ros/realsense](https://github.com/intel-ros/realsense/releases). Extract this folder in `~/catkin_ws/src`.

**Step 2:** Unzip the file and open the `README.md` file in Atom/Sublime/Pycharm and follow the instructions. You can also find the online `README.md` [here](https://github.com/intel-ros/realsense).

If the camera does not run after executing Step 2, perform the following steps because the current version (Jan 2018) of this ROS integration does not support **Ubuntu LTS Kernel 4.10.0**. Follow the steps below to change your kernel grade.

**Step 3:** 

a) Downgrade your **Ubuntu LTS Kernel** to **4.10.0-x**:

In terminal:
```
sudo apt-get remove linux-headers-4.13*
sudo apt-get remove linux-image-4.13*
```
To check whether the kernel is removed:
`dpkg -l | grep linux`

b) Apply patches to kernel modules.

Go to `cd ~/catkin_ws/src/librealsense`

Checkout Development branch: `git checkout development`

Follow instructions in **Video4Linux backend preparation** section from [IntelRealSense/librealsense](https://github.com/IntelRealSense/librealsense/blob/development/doc/installation.md#video4linux-backend-preparation). (Make sure you are on the development branch.)

c) To `roslaunch` the camera, go to `~/catkin_ws/src` and `git clone https://github.com/ros-drivers/rgbd_launch.git `

d) Run sample code using the camera. To start the camera node in ROS, plug in the camera, then type the following command: 

```bash
roslaunch realsense_ros_camera rs_camera.launch
```

or 
```bash
roslaunch realsense_ros_camera rs_rgbd.launch
```

This will stream all camera sensors and publish data to appropriate ROS topics.


**References:**

https://github.com/intel-ros/realsense

https://github.com/IntelRealSense/librealsense/issues/1006

https://askubuntu.com/questions/764241/how-to-remove-new-kernel-and-make-older-default-16-04T

https://github.com/IntelRealSense/librealsense/blob/development/doc/installation.md#video4linux-backend-preparation

