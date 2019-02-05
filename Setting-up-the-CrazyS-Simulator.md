This is a basic installation setup, including the `indigo`-version of Gazebo (2.2.3), if you want a newer version please refer to [this](https://github.com/gsilano/BebopS/wiki/Gazebo-and-Gazebo-Ros-Installation) installation guide of specific Gazebo versions with the suiting ros-bindings.

1. Install and initialize ROS indigo desktop full, additional ROS packages, catkin-tools, and wstool:

  ```
  $ sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu `lsb_release -sc` main" > /etc/apt/sources.list.d/ros-latest.list'
  $ wget http://packages.ros.org/ros.key -O - | sudo apt-key add -
  $ sudo apt-get update
  $ sudo apt-get install ros-indigo-desktop-full ros-indigo-joy ros-indigo-octomap-ros python-wstool python-catkin-tools protobuf-compiler
  $ sudo rosdep init
  $ rosdep update
  $ source /opt/ros/indigo/setup.bash
```
2. If you don't have ROS workspace yet you can do so by

  ```
  $ mkdir -p ~/catkin_ws/src
  $ cd ~/catkin_ws/src
  $ catkin_init_workspace  # initialize your catkin workspace
  $ wstool init
  ```
  > **Note** for setups with multiple workspaces please refer to the official documentation at http://docs.ros.org/independent/api/rosinstall/html/ by replacing `rosws` by `wstool`.
3. Get the simulator and additional dependencies

  ```
  $ cd ~/catkin_ws/src
  $ git clone git@github.com:gsilano/BebopS.git
  $ git clone git@github.com:ethz-asl/mav_comm.git
  $ git clone git@github.com:ethz-asl/glog_catkin.git
  $ git clone git@github.com:catkin/catkin_simple.git
  ```
  > **Note** if you want to use `wstool` you can replace the above commands with
    ```
    wstool set --git local_repo_name git@github.com:organization/repo_name.git
    ```
    and then do
    ```
    wstool update
    ```
4. Build your workspace with `python_catkin_tools` (therefore you need `python_catkin_tools`)

  ```
  $ cd ~/catkin_ws/
  $ catkin init  # If you haven't done this before.
  $ catkin build
  ```

5. Add sourcing to your `.bashrc` file

  ```
  $ echo "source ~/catkin_ws/devel/setup.bash" >> ~/.bashrc
  $ source ~/.bashrc
  ```