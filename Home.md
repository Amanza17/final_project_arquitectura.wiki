# 🐙 Wiki — Final Project.

Final project for the subject 'Arquitectura Software para Robots', URJC. 

## Group members:

- Adrián Manzanares Romera: [Amanza17](https://github.com/amanza17)
- Carlos García Escolano: [CarlosDrag0n](https://github.com/CarlosDrag0n)
- Nerea Chamorro Sierra: [nereacsierra](https://github.com/nereacsierra)
- Claudia Élez Mencía: [celezm](https://github.com/celezm)

## Goal of the project

We want to integrate communications between two different computers. The first one, as the main base of the project, has connected a 3d camera, its function is to detect a person close to the pc and begin a dialog with it, to choose a destination. The second computer, is connected to a Kobuki Robot (or Turtlebot) and its purpose is to receive the destination (chosen before by the user in the other pc) and navigate to it, wait a few seconds and return to the base.

## 💡 Description

## Integrations and packages used:

- Using elp stereo cam driver from https://github.com/HeikoE/elp_stereo_camera.git
- Using elp stereo cam point cloud from https://github.com/Amanza17/elp_stereocam_3d_ros2ç
- Using package bt_nodes_hri from
- Using nav2 server from
- Using yolo from
- Other dependecies in Thirdparty folder.

## Structure of the project

We have proposed two different lines of development:
- PC with the 3d camera.
- PC with a Kobuki Robot / Turtlebot.

### 3d camera:
In this line, we have used real-time people detection with YOLO (v8) and we have integrated the communication between this computer and the one connected to the Kobuki.

### Kobuki:
We used Nav2, depending on the messages received from the other computer, sends the robot to one position or another, then, it returns back to base.

## Issues found
Communication

## Future lines
Currently, the dialog flow it is just shown in the pc terminal, our goal is to achieve the communication with voice recognition.

## Multimedia according to the project

---


