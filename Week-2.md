# ROS and MoveIt! Tutorials

After discussion with Professor Babak Kia, the decision was made to install ROS and work off of a computer instead of the Raspberry Pi. The Raspberry Pi will have to publish its information to a node to which my computer is subscribed to, in order to communicate. ROS Noetic has been downloaded onto a virtual machine running Ubuntu 20.04. 

I realized that I had downloaded Ubuntu 18.04 onto the Raspberry Pi, which means only ROS Melodic will be available for it. Although it is not guaranteed, if the firewall for Ubuntu 20.04 is disabled, the two different distros of ROS should still be able to communicate with one another.

A number of installation issues, including the last few that compromised the proper functioning of the OS altogether, has caused a setback and required me to start all installations from the beginning again, creating an entire new VM. Some of the issues were screenshotted and are shown below:

ADD IMAGES HERE ONCE YOU FIGURE OUT HOW

# Color Detection

With a basic understanding of how OpenCV works the next step is to program the object tracking algorithm that will be used by the robot arm. While there are various methods to achieve object tracking, for this project color detection will be used. If there is sufficient time, shape and edge detection can be used to further distinguish between objects.

The most common color space is RGB (red-green-blue), where each pixel has a red, green, and blue value ranging from 0 - 255. The problem with this color space is it's sensitivity to light/shadow variation. For example, a red pixel may have a RGB composition of 240-50-50 in one type of lighting, but in a different setting appear as 220-70-45. The difference may be even more extreme. This makes it difficult to create thresholds to classify certain colors if the environmental settings are changing, which is the case for the majority of image processing. The solution? Using a different color space HSV (hue-saturation-value). HSV is useful because it separates the image intensity from the color information, which reduces the effects of light changes. Hue is the color portion (0-360 degrees), saturation describes the amount of gray (0-100%), and value represents the brightness and intensity of a color (0-100%). In OpenCV, Hue has values from 0 to 180, Saturation and Value from 0 to 255.

![](https://github.com/bobbyg31425/EC544_Final_Project/blob/6d5fd02e18da2314c83e133647b2822e2e4074a4/Images/color_spaces.jpeg)


Image and video data from openCV default to the RGB color space, so the first step is to convert the frame data to the HSV color space.

```python
hsv = cv.cvtColor(frame, cv.COLOR_BGR2HSV)
```

Next we need to define the upper and lower bound thresholds for each value within the HSV color space. As an example 'blue' may be considered any pixel within the the following ranges:
```
Hue: 60 to 120
Saturation: 50 to 200
Value: 50 to 200
```

These bounds will need to be calibrated when the final setup of the robot arm and colored objects is created. OpenCV has a useful command `cv.createTrackbar` that allows the user to create a slider to manipulate a variable. This makes it easy to tweak the upper and lower bounds for HSV for a particular object in real time. 

Using these upper and lower bounds a mask is created. The mask scans every pixel within a frame and makes it black if outside of the defined HSV ranges, and makes it white if within the ranges. Finally, a bitwise AND operation is done on the original frame and the mask to create an image where only the object of interest is shown.

```python
mask = cv.inRange(hsv, l_b, u_b)
res = cv.bitwise_and(frame, frame, mask=mask)
```

![](https://github.com/bobbyg31425/EC544_Final_Project/blob/6d5fd02e18da2314c83e133647b2822e2e4074a4/Images/masks.PNG)




