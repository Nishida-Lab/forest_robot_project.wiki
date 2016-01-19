# Usage
Before following, We must add Path for our packages. 
We must run following script
```bash
source <catkin_ws>/devel/setup.bash
```
Do not forget this !!

### Desctiption visualizer
We use Rviz for visualizer. And we already have `robot_description` data.
So, If you want to see only that description data. You only need to launch following command.
```bash
roslaunch fr01_description fr01_rviz.rviz
```
And with this command, you could see  
![fr01_description_rviz](https://github.com/Nishida-Lab/forest_robot_project/blob/readme/.images/fr01_description_rviz.png)

### Gazebo
For Gazebo simulator, you only need to launch following command.
```bash
roslaunch fr01_gazebo fr01_empty_world.launch
```
And with this command, yo could see  
![fr01_gazebo](https://github.com/Nishida-Lab/forest_robot_project/blob/readme/.images/fr01_gazebo.png)
