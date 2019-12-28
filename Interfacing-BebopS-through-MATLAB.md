# BebopS and Matlab

This wiki section explains how to to use the MathWorks Robotics System Toolbox (RST) to build-up a Software-in-the-loop (SITL) architecture in which Simulink schemes of control loops (defined in earlier designing phase) are reused and interfaced to Gazebo in order to simulate the detailed aircraft physical model.

## Motivations

The SITL infrastructure allows in a few steps to compare the results obtained from the interaction between Simulink schemes (controller) and Gazebo (physics) with the outcomes of the system completely implemented in Matlab/Simulink (both physical model and controller). In this way, implementation details like controller discretization, concurrency, timing issues, can be isolated when looking at the Matlab/Simulink platform only, while their effects can be investigated by considering the
Simulink and Gazebo simulations. 

Therefore, the RST allows in an easy way to test and verify the behavior of the flight control system, by comparing and evaluating different control strategies, making it possible to come back easily to the control design phase (whose output is usually the Simulink schemes) before implementing the ROS code. Such an approach saves time in the development of possible problematic code and fulfills requirements of modern embedded systems development based on the well-known V-cycle.

The entire process (described in this page) has been tested with the 2017b release of Matlab, but it is compatible with any Matlab release successive to 2015a. The code (available in Section [Example Controller](#Examples-Controller) is specific for BebopS, but it can be easily and quickly customized to work with any aircraft in the simulation framework.

## Robotics System Toolbox

As described in [[1]](https://it.mathworks.com/products/robotics.html), the MathWorks Robotics System Toolbox™ provides algorithms and hardware connectivity for developing autonomous robotics applications for aerial and ground vehicles, manipulators, and humanoid robots.

The system toolbox provides an interface between MATLAB® and Simulink® and the Robot Operating System (ROS) that enables us to test and verify applications on ROS-enabled robots and robot simulators such as Gazebo. It includes examples showing how to work with virtual robots in Gazebo and with actual ROS-enabled robots.

Therefore, the Simulink schemes employed during the simulation can be easily transformed making them compatible with RTS blocks. Starting from that schemes (the download link is reported in the Section [Example Controller](#Examples-Controller), the feedback loops are replaced by RST blocks implementing the publish/subscribe paradigm dealing with ROS topics, as depicted in Figure 1 and described in [[2]](https://it.mathworks.com/help/robotics/examples/feedback-control-of-a-ros-enabled-robot.html). Instead, the robot dynamics (the Parrot Bebop 2 in the case of study) is provided by Gazebo (when simulating the robots in a virtual reality environment) or the real platform.

In BebopS, the drone dynamics come from the sensors data, while the controller outputs (actuators commands) are sent by the modified Simulink scheme to the detailed physical model in the virtual scenario (Gazebo).

![](https://github.com/gsilano/BebopS/wiki/img/RST-Simulink-Scheme.png)
*Figure 1: The Simulink control scheme obtained using RST blocks is depicted. The red box highlights the block implementing the ROS topic subscription to the sensors values, while the green box indicates the block in charge to publish the propellers angular velocity.*

Therefore, the physical model, that was present in the Simulink scheme when simulating the controlled drone dynamics in Matlab, can be removed. Although now the simulation is based on the physical engine of Gazebo and runs through the ROS middleware, **any change or modification of the control law is limited to standard Simulink blocks at a higher abstraction level.**

### ROS Integration

Robotics System Toolbox supports ```C++``` code generation, enabling to generate a ROS node from a Simulink scheme and automatically deploy it to a ROS network. Furthermore, the support for Simulink external mode lets view signals and change parameters while the deployed model is running.

Although RST is available from the 2015a release of Matlab, it does not support all types of ROS messages, such as ```mav msgs/Actuators``` (employed in BebopS to send the propellers angular velocities to the Gazebo physics engine). The issue can be partially overcome by installing a suitable add-ons ```roboticsAddons```, hosted on the MathWorks [add-ons explore](https://it.mathworks.com/help/robotics/ug/install-robotics-system-toolbox-support-packages.html), and by [creating the custom messages](https://it.mathworks.com/help/robotics/ug/create-custom-messages-from-ros-package.html) starting from the properly [ROS package](https://github.com/gsilano/BebopS/wiki/files/customMessages.rar). Indeed, the toolbox supports the forwarding of custom messages only via Matlab scripts. Therefore, the Simulink schemes have to be adapted and integrated with Matlab scripts for exchanging data and commands with ROS and Gazebo, as shown in the files described in Section [Examples Controller](#Examples-Controller).


## Data exchanging from Matlab to Gazebo and vice-versa

As shown in this [video](https://youtu.be/ZPyMnu7A11s), the communication between Simulink and Gazebo needs to be synchronized via Gazebo services (```unpause``` and ```pause physics```) that run and stop the simulation so to avoid data losses and system instabilities. When the scheme runs in synchronization mode, the client (Matlab) is in charge of deciding when the next step should be triggered by making the server (Gazebo) advance the simulation. In this way, it is avoided any possible synchronization/communication issue arising from a real implementation of a cyber-physical system. When the control strategy is sufficiently investigated and verified, all implementation issues can be modeled and/or taken into account thus removing the artificial synchronization and proceeding with the coding for implementing the control strategy on middleware like ROS or even on a real-time operating system (OS).

Below the launch code (specifically the ```bebop_without_controller.launch```) employed to link Matlab/Simulink with ROS and Gazebo, is reported. Such code starts the server (Gazebo) that simulates the Parrot Bebop 2 dynamics and sensors. Then, Gazebo goes in standby waiting for the Simulink scheme implementing the controller (the files reported in the Section [Examples Controller](#Examples-Controller)). It will be in charge to run and pause the physical engine computations in order to simulate the controlled scenario.

```
<?xml version="1.0"?>

<launch>
    <arg name="name" default="bebop"/>
    <arg name="x" default="0.0" />
    <arg name="y" default="0.0" />
    <arg name="z" default="0.0" />
    <arg name="use_sim_time" default="true"/>
    <arg name="world_name" default="basic"/>
    <arg name="wind_force" default="0.25"/>
    <arg name="wind_start" default="5.0"/>
    <arg name="wind_duration" default="40.0"/>
    <arg name="wind_direction_x" default="1.0"/>
    <arg name="wind_direction_y" default="0.0"/>
    <arg name="wind_direction_z" default="0.0"/>
    <arg name="enable_odometry_sensor_with_noise" default="false"/>
    <arg name="disable_odometry_sensor_with_noise" default="true"/>
    <arg name="enable_ground_truth_sensor" default="false"/>
    <arg name="enable_wind_plugin" default="false"/>
    <arg name="enable_laser1D" default="false"/>
    
    <env name="GAZEBO_MODEL_PATH" value="${GAZEBO_MODEL_PATH}:$(find bebop_simulator)/models"/>
    <env name="GAZEBO_RESOURCE_PATH" value="${GAZEBO_RESOURCE_PATH}:$(find bebop_simulator)/models"/>
    <include file="$(find gazebo_ros)/launch/empty_world.launch">
       <arg name="world_name" value="$(find bebop_simulator)/worlds/$(arg world_name).world" />
    </include>

    <!-- Launch UAV -->
    <include file="$(find bebop_simulator)/launch/spawn_bebop.launch">
       <arg name="name" value="$(arg name)" />
       <arg name="x" value="$(arg x)"/>
       <arg name="y" value="$(arg y)"/>
       <arg name="z" value="$(arg z)"/>
       <arg name="wind_force" value="$(arg wind_force)"/>
       <arg name="wind_start" value="$(arg wind_start)"/>
       <arg name="wind_duration" value="$(arg wind_duration)"/>
       <arg name="wind_direction_x" value="$(arg wind_direction_x)"/>
       <arg name="wind_direction_y" value="$(arg wind_direction_y)"/>
       <arg name="wind_direction_z" value="$(arg wind_direction_z)"/>
       <!-- The disable_odometry_sensor_with_noise will only become true if enable_odometry_sensor_with_noise will is false.
       In this way, only one odometry sensor will be simulated: with or without noise. -->
       <arg name="enable_odometry_sensor_with_noise" value="$(arg enable_odometry_sensor_with_noise)"/>
       <param name="disable_odometry_sensor_with_noise" value="false" unless="$(arg enable_odometry_sensor_with_noise)" />
       <arg name="disable_odometry_sensor_with_noise" value="$(arg disable_odometry_sensor_with_noise)"/>
       <arg name="enable_ground_truth_sensor" value="$(arg enable_ground_truth_sensor)"/>
       <arg name="enable_wind_plugin" value="$(arg enable_wind_plugin)"/>
       <arg name="enable_laser1D" value="$(arg enable_laser1D)"/>
    </include>

</launch>
```

## Examples Controller

[Here](https://github.com/gsilano/BebopS/wiki/files/RoboticsSystemToolboxExampleFile.rar) there is an example file (it was created in the [CrazyS](https://github.com/gsilano/CrazyS) repository for the Crazyflie 2.0 nano-quadricopter but can be used as a basis for each control scheme showing how to use the Robotics System Toolbox to control the propellers angular velocity of a generic aircraft described in RotorS. Instead, [here](https://github.com/gsilano/BebopS/wiki/files/CrazyflieController_RST.rar) the scheme employed to interface Matlab/Simulink with Gazebo and to control the drone dynamics in the hovering example.

> Note: as suggested in [#19](https://github.com/gsilano/CrazyS/issues/19), the above file has some bugs and typos fixed [in this version](https://github.com/gsilano/CrazyS/wiki/files/CrazyflieController_RST.zip).

## Tips and tricks when using Windows

**An unofficial procedure to install ROS custom messages without using the suitable add-ons**. First, download the messages from the [link](https://github.com/gsilano/CrazyS/wiki/files/customMessages.rar) and [link](https://github.com/gsilano/CrazyS/wiki/files/jarFiles_MATLAB.rar) and extract the archive content in the Matlab workspace. Later, move into the folder:

```
C\Users\$PCUserName\AppData\Roaming\MathWorks\MATLAB\$releaseSoftware,
```

where ```$PCUserName``` and ```$releaseSoftware``` are the pc username and the release software of MATLAB, respectively. In the case that more than one release of Matlab is installed on the pc, you should choose which one would like to enable.

Into the folder, create a ```txt``` file and rename it as ```javaclasspath.txt```. Later, copy and paste the following lines:

```
C:\Users\$PCUserName\Documents\MATLAB\customMessages\matlab_gen\jar\geometry_msgs-1.12.5.jar
C:\Users\$PCUserName\Documents\MATLAB\customMessages\matlab_gen\jar\sensor_msgs-1.12.5.jar
C:\Users\$PCUserName\Documents\MATLAB\customMessages\matlab_gen\jar\trajectory_msgs-1.12.5.jar
C:\Users\$PCUserName\Documents\MATLAB\customMessages\matlab_gen\jar\mav_msgs-3.2.0.jar
```
Now, to enable the ROS messages is enough to run in the command window the commands:

```
addpath('C:\Users\$PCUserName\Documents\MATLAB\customMessages\matlab_gen\msggen');
savepath
```

To complete the procedure, Matlab has to be restarted.

**To enable the communication between Matlab and Gazebo**, the ```hosts``` file in ```C:\Windows\System32\drivers\etc``` has to be modified by adding the line:

```
IP_OF_THE_LINUX_MACHINE (where Gazebo is hosted) NAME_OF_THE_LINUX_MACHINE
```
## Contributors
* Giuseppe Silano
* [Antonio Bono](https://github.com/antbono)