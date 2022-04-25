# PROJECT PIVOT: UTILIZING PYTHON MODULES INSTEAD OF ROS

A number of incidents led us to the decision to try another approach for controlling the robotic arm instead of ROS. First, to utilize MoveIt and its path planning capabilities, we need access to a CAD software in order to generate a URDF (Unified Robotic Description Format). Although a URDF could be created without a 3D model, it involves a level of complexity that would be unrealistic in the time we have remaining. 

Furthermore, the robotic arm we purchased operates on two 18650 batteries, that are connected to the Raspberry Pi. We found that when running the Ubuntu 18.04 image on the Raspberry Pi that is necessary to run ROS, the pi operated considerably slower after only working for a short time, to the point where it was inoperable. This was not an issue after we used the Debian OS instead. 

## Moving Arm

INSERT VIDEO OF ARM