# ROS and MoveIt! Tutorials

After discussion with Professor Babak Kia, the decision was made to install ROS and work off of a computer instead of the Raspberry Pi. The Raspberry Pi will have to publish its information to a node to which my computer is subscribed to, in order to communicate. ROS Noetic has been downloaded onto a virtual machine running Ubuntu 20.04. 



# Color Detection

With a basic understanding of how OpenCV works the next step is to program the object tracking algorithm that will be used by the robot arm. While there are various methods to achieve object tracking, for this project color detection will be used. If there is sufficient time, shape and edge detection can be used to further distinguish between objects.

The most common color space is RGB (red-green-blue), where each pixel has a red, green, and blue value ranging from 0 - 255. The problem with this color space is it's sensitivity to light/shadow variation. For example, a red pixel may have a RGB composition of 240-50-50 in one type of lighting, but in a different setting appear as 220-70-45. The difference may be even more extreme. This makes it difficult to create thresholds to classify certain colors if the environmental settings are changing, which is the case for the majority of image processing. The solution? Using a different color space HSV (hue-saturation-value).



