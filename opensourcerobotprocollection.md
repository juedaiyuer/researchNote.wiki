# 开源机器人项目个人集锦 #

## ROS ##

基于ros的项目在github上不要太多

- [ROS core stacks](https://github.com/ros)
- [Rethink Robotics Inc](https://github.com/RethinkRobotics) Baxter
- [PR2](https://github.com/PR2)
- [Turtlebot](https://github.com/turtlebot)
- [DJJ Matrix 100](https://github.com/dji-sdk/Onboard-SDK-ROS)
- [Gazebo](https://github.com/ros-simulation/gazebo_ros_pkgs) 没有实体机器人，模拟环境

## Mapping 和 SLAM ##

- [ros-perception/slam_gmapping](https://github.com/ros-perception/slam_gmapping)

比较早但是非常好用的一个包，有一个激光雷达或者Kinect，搭配移动机器人就可以实现一个２D的SLAM解决方案，如果没有机器人的话，用Gazebo搭配一个模拟Turtlebot一样可以实现。定位精度之高有时候可以当groud-truth用。

- [ORB_SLAM](https://github.com/raulmur/ORB_SLAM)

学术界目前最火的Monocular SLAM解决方案，除了摄像头不需要其他任何相关里程计信息，来自西班牙萨拉戈萨大学，只需要单摄像头就可以完成，同样支持Kinect，并有ROS接口，有摄像头的都可以下载下来跑一跑试试。ORB feature相比传统Feature提取效率大大提升。

- [ETH 2.5D Mapping](https://github.com/ethz-asl/grid_map)

ETH的机器人相关研究一直都是世界顶级的，ETHZ ASL · GitHub下面的几乎每一个项目，都是一个机器人领域相关研究的分支。这里就不一一列举了。

- [ETHZ ASL](https://github.com/ethz-asl)

## Planning 和 Kinematics ##

官方非常基础的一个运动学相关的package:
- [ros-planning/moveit_ros](https://github.com/ros-planning/moveit_ros)

## hector quadrotor ##

用于多旋翼的建模，控制和仿真的ROS包

- [libing64/hector_quadrotor](https://github.com/libing64/hector_quadrotor)
- [tu-darmstadt-ros-pkg/hector_quadrotor](https://github.com/tu-darmstadt-ros-pkg/hector_quadrotor)

整合了ros和gazebo，可以进行uav相关的很多仿真，例如飞行动力学，机载传感器例如imu、gps、camera，复杂环境仿真等等.

modeling and control

- [Comprehensive Simulation of Quadrotor UAVs using ROS and Gazebo](http://www.gkmm.tu-darmstadt.de/publications/files/meyer2012quadrotorsimulation.pdf)

sensor fusion

- [libing64/att_ekf](https://github.com/libing64/att_ekf)
- [libing64/pose_ekf](https://github.com/libing64/pose_ekf)

orb slam和hector quadrotor同时实时运行，对orb slam接口修改

- [libing64/ORB_SLAM2](https://github.com/libing64/ORB_SLAM2)

## drake ##


- [RobotLocomotion/drake](https://github.com/RobotLocomotion/drake)

用于机器人动力学建模，模拟和控制，集成了运动规划，稳定性分析。应用的例子包括了人形机器人，飞机（四旋翼，固定翼）和机械臂等。语言是用MATLAB和C++（绝大多数动力学的函数同时提供了matlab和c++的接口）。这次的DARPA Robotics Challenge中MIT队的控制器也包含在这个软件中了。

Algorithms for Walking, Running, Swimming, Flying, and Manipulation

- [Underactuated Robotics edx](https://www.edx.org/course/underactuated-robotics-mitx-6-832x-0)

## 关于飞控 ##

Teensy:电路+Library,可以DIY也可以买。大小类似于Arduino Pro Mini，但是性能和Arduino DUE一个级别。

- [PaulStoffregen/cores](https://github.com/PaulStoffregen/cores)
- [mjs513/FreeIMU-Updates](https://github.com/mjs513/FreeIMU-Updates)

FreeIMU项目的创始人是个英年早逝的意大利PhD在读学生

## Poppy ##

法国inria研究所的人型机器人Poppy
全部开源，可3d打印，非常好看，设计也相当出色，缺点是造价高昂，用的韩国Dynamixel系列舵机，以及无法自主行走

## 无人机开源社区 ArduPilot ##

- [ArduPilot](http://ardupilot.org/ardupilot/index.html)
- [ArduPilot GitHub](https://github.com/ArduPilot)
- [ArduPilot的项目列表](http://ardupilot.org/dev/index.html) include:飞控固件、地面站软件、MavLink通讯协议、无人机仿真系统等

Mission Planner

![ai/missionPlanner.jpg](https://github.com/juedaiyuer/my_images/blob/master/ai/missionPlanner.jpg)

Tower

![ai/tower.jpg](https://github.com/juedaiyuer/my_images/blob/master/ai/tower.jpg)

Android项目Tower,通过3DRservice(另一个APP,主要用于将远程连接过程封装)与无人机连接

- [DroidPlanner/Tower](https://github.com/DroidPlanner/Tower)
- [ne0fhyk/3DRServices](https://github.com/ne0fhyk/3DRServices)

开源无人机的结构

![ai/uavarch.jpg](https://github.com/juedaiyuer/my_images/blob/master/ai/uavarch.jpg)


## 水下无人机 ##


## source ##

- [有哪些有趣的开源机器人项目？ 知乎](https://www.zhihu.com/question/37075464)
- [GitHub 上有哪些机器人、无人机、自动控制等方面的有趣项目？ 知乎](https://www.zhihu.com/question/36611383/answer/91330365)
- [玩转无人机 知乎](https://www.zhihu.com/roundtable/drone)
- [为什么机器人研究了几十年，还是给人感觉没有太大进展？](https://www.zhihu.com/question/22056195)
- [为什么一个应届本科生想找一个机器人相关的工作，却鲜有公司，为什么这么难？](https://www.zhihu.com/question/29984796)
- [有哪些著名的机器人公司和机器人实验室？](https://www.zhihu.com/question/19826366)
- [尝试揭开Boston Dynamics新发布Atlas后空翻的面纱——其背后的技术浅析 雷锋网](https://www.leiphone.com/news/201711/xkfiTZu08fmd3PPv.html)
