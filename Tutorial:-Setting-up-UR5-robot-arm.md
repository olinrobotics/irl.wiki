1. Install UR packages   
`sudo apt-get install ros-indigo-universal-robot`

2. Install `ur_modern_driver`  
* Clone [ur_modern_driver](https://github.com/ThomasTimm/ur_modern_driver) into your src folder in ROS workspace
* `catkin_make` to install it

3. Open port 50001 for communication with robot  
```
sudo ufw enable 50001/tcp
sudo ufw disable
sudo ufw enable
```

4. Setup a custom wired network for the UR5 robot communication. This is located in the Wifi menu, go to Edit Connections, add the below information under IPv4 Settings

* Edit Connections
* Add
* Ethernet
* Method > Manual
* Address > 10.253.0.52
* Netmask > 255.255.255.0
* Gateway > 10.253.0.1
* DNS servers > 8.8.8.8
* Save

5. Connection to UR5 through direct ethernet connection  

6. Launch connection  
`roslaunch ur_modern_driver ur5_bringup.launch robot_ip:=10.253.0.51`

7. Test command  
`rosrun ur_modern_driver test_move.py`  
**PLEASE MAKE SURE THE ARM IS CLEAR BEFORE MOVING**



***


To enable debug message output to the terminal window:  
http://wiki.ros.org/rosconsole#Configuration

If you can't connect to the robot, check if you're in the correct groups:  
`usermod -a -G dialout,tty $USER`