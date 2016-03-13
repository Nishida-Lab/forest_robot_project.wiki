# Usage
Before using, We must run following script to add the Path about our packages. 
```bash
source <catkin_ws>/devel/setup.bash
```
And we need to run this script in **every** shell 
Do not forget this !!

### Description visualizer
We use Rviz for visualizer. And we already have `robot_description` data.
So, If you want to see only that description data. You only need to launch following command.
```bash
roslaunch fr01_description fr01_rviz.launch
```
And with this command, you could see  
![fr01_description_rviz](https://github.com/Nishida-Lab/forest_robot_project/blob/master/.images/fr01_description_rviz.png)

### Gazebo
For Gazebo simulator, you need to launch following command.
```bash
roslaunch fr01_gazebo fr01_empty_world.launch
```

And with this command, you could see  
![fr01_gazebo](https://github.com/Nishida-Lab/forest_robot_project/blob/master/.images/fr01_gazebo.png)


Launch the following command to check status of the robot on gazebo with rviz.
```bash
roslaunch fr01_description fr01_sim.launch 
```

Additionally, We use `JointPositionController` on each joints to move the simulated robot. That is, we can move the robot only by Position order (as of 2016/01/23). On this point, we already have discussion at [issue #4](https://github.com/Nishida-Lab/forest_robot_project/issues/4). Please help us about this point, if you do.

# ros_controllers
## rocker_bogie_controller
On the branch named `use_diff_drive_controller` you can tele-operate by publishing the following topic.
- `/fr01_diff_drive_controller/cmd_vel`

See [rocker_bogie_controller Page](https://github.com/Nishida-Lab/forest_robot_project/wiki/rocker_bogie_controller) for details.

## diff_drive_controller
On the branch named `use_diff_drive_controller` you can tele-operate by publishing the following topic.
- `/fr01_diff_drive_controller/cmd_vel`

### Conclusion
If you have some problem on the above. Please ask on issue page.