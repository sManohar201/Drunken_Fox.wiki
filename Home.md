# Welcome to the Drunken_Fox wiki!  
This tutorial gives a step by step instruction to simulate a jackal in gazebo.  

### Random walk and Tele-operation of a Clearpath jackal robot in an empty Gazebo world.  
In order for the simulation to run you have to make sure that your computer has Ubuntu 14.04 with ROS Indigo. Follow the [link](http://wiki.ros.org/indigo/Installation/Ubuntu) to install ROS Indigo, in case you don't have one.  

First step is to install the jackal robot simulator package. To do so, follow the command below.
    `sudo apt-get install ros-indigo-jackal-simulator ros-indigo-jackal-desktop`  
To check if it is installed properly, run the following command.  
    `roslaunch jackal_gazebo jackal_world.launch`  
If a Gazebo environment pops up with the jackal robot and obstacles, you are good to follow the remaining tutorials.  

_**STEP 1:**_ Create and configure a [ROS environment](http://wiki.ros.org/ROS/Tutorials/InstallingandConfiguringROSEnvironment).  

_**STEP 2:**_ Create a [ROS package](http://wiki.ros.org/ROS/Tutorials/CreatingPackage).  
The package dependencies are, `geometry_msgs` `rospy` `std_msgs`

Once you are done with it, you can move to the main part of the project. 


