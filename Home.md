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
The package dependencies are, `geometry_msgs` `rospy` `std_msgs`.

_**STEP 3:**_ Create a folder `launch` inside your package and copy the `jackal_world.launch` file from the `jackal_gazebo` package.  
`roscp jackal_gazebo jackal_world.launch #path_of_the_folder_to_copy`  
Rename the `jackal_world.launch` file and make the following changes.  
Add: `<arg name="world_name" default="$(find jackal_sim)/worlds/empty.world" />`  
Remove: `<arg name="world_name" default="$(find jackal_gazebo)/worlds/jackal_race.world" />`  

Copy `empty.world` file from the repository and place it under a folder `world` in your package.
This will remove the obstacles from the simulation environment.

_**STEP 4:**_ Implement Random walk in the gazebo simulation.  
Create a folder `scripts` in your package. Copy the `rand_motion.py` script from the repository and paste it in the `scripts` folder.  

The random motion is performed by the following code,  

    ```python
    spin_count = randint(1,20)
    drive_count = randint(1,20)
    #spin a random angle
    while spin_count != 0:
        rate.sleep()
        if teleop == 1:#If teleop is on call time_out
	    time_out()
	else:
            msg = Twist(null, angular)
            pub.publish(msg)
	    spin_count=spin_count-1
    #drive a random distance
    while drive_count != 0:
        rate.sleep()
        if teleop == 1:	#If teleop is on call time_out
	    time_out()
	else:
	    msg = Twist(linear, null)
            pub.publish(msg)
            drive_count=drive_count-1
    ```  
The variables `spin_count` and `drive_count` take random integers from 1 to 20. At the instance when the value of the variable is 1, the loop's condition is violated and the program exists the loop.  

_**STEP 5:**_ Add `teleop_twist_keyboard` package for tele-operation.  
Install the `teleop_twist_keyboard` package.  
`sudo apt-get install ros-kinetic-teleop-twist-keyboard`  

At this point jackal robot is capable of doing the random motion and reacting to the commands sent from the keyboard. The way it differentiates between the random motion messages and the teleop messages is by the publishing rate. If the subscriber hears messages at 5Hz, then the random motion is performed. It the rate is higher than 10Hz, then it switches to the teleop messages.  

_**STEP 6:**_ Last step is to add the rand_motion script and the teleop scripts to the launch file in the launch folder.  
    `<node name="auto" pkg="jackal_sim" type="rand_motion.py" />`  
    `<node name="teleop" pkg="teleop_twist_keyboard" type="teleop_twist_keyboard.py" />`  

Before starting the simulation, build the project in the main directory. Open the launch file using `roslaunch`.



