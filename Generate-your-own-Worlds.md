## How to generate your own worlds

There are several ways to generate your own worlds:
* generate worlds by using [heightmaps](https://github.com/gsilano/BebopS/wiki/Generate-large-terrains-for-worlds), or
* you can generate worlds from within Gazebo (using drag and drop of objects or using the building editor), or 
* write directly your own `.world` files.

For BebopS to work with ROS in your own world you should add the following line to your `.world` file:
```XML
<plugin name="ros_interface_plugin" filename="librotors_gazebo_ros_interface_plugin.so"/>
```
It should be placed somewhere within the `<world>` tags:
```XML
<?xml version="1.0" ?>
<sdf version="1.5">
  <world name="default">
    <plugin name="ros_interface_plugin" filename="librotors_gazebo_ros_interface_plugin.so"/>
    ...
  ...
  </world>
</sdf>
```
You can additionally [generate octomaps from your worlds](https://github.com/gsilano/BebopS/wiki/Generate-an-octomap-from-your-world) or [add custom wind fields](https://github.com/gsilano/BebopS/wiki/Adding-a-custom-wind-field-to-your-world) to your world.