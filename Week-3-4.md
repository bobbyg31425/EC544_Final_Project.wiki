# Multiple Object Detection

Last week we successfully created a mask for a color of our choosing, and used that mask to create a resulting image where the objects of interest were shown in color against a black background. This week that program was expanded to include the detection of two different colored objects at the same time. In this example, the objects used were a neon green tennis ball and a light blue sharpener.

The exact same principles were used from last week, except now two separate masks are generated. These two masks are then combined into one, and used in the bitwise AND operation.

```python
    mask_one = cv.inRange(hsv, l_b_one, u_b_one)
    mask_two = cv.inRange(hsv, l_b_two, u_b_two)
    mask = mask_one + mask_two
    res = cv.bitwise_and(frame, frame, mask=mask)
```


Next, we'll need to know where the objects at all times. To do this contours were used. By definition, contours are curves that connect all continuous points along a boundary that contain the same color. In other words, any concentration of a color will be considered an object. To eliminate contours created by noise any contour shapes that are under a certain area size are eliminated. Since this project will take place in a controlled environment with only one object of a specific color we should only have one contour shape for that color at a given time. With the number of contour shapes narrowed down to one, the center of the object is calculated in (x,y) coordinates where x and y are in pixels. Ultimately, this x,y coordinate position will be used in ROS by the robot arm to determine where to move to pick up the object.

```python
    contours, hierarchy = cv.findContours(mask_one,cv.RETR_TREE,cv.CHAIN_APPROX_SIMPLE)
    
    for c in contours:
        area = cv.contourArea(c)
        
        if cv.contourArea(c) > 7000:
            #cv.drawContours(frame,c,-1, (0,255,255),3)
            x,y,w,h = cv.boundingRect(c)
            cv.rectangle(frame,(x,y),(x+w,y+h),(0,255,0),2)
            #print(area)
            # calculate moments for each contour
            M = cv.moments(c)
             
            # calculate x,y coordinate of center
            if M["m00"] != 0:
                cX = int(M["m10"] / M["m00"])
                cY = int(M["m01"] / M["m00"])
            else:
                cX, cY = 0, 0
                
            print("Object 1 Pos: ", cX, ",", cY)
            
            
            cv.circle(frame, (cX, cY), 5, (255, 255, 255), -1)
            cv.putText(frame, "object 1", (cX - 25, cY - 25),cv.FONT_HERSHEY_SIMPLEX, 0.5, (255, 255, 255), 2)
```


The results of these additions are shown below. Note the two masks, and the tracking of the two separate objects. See multiple_object_location.py for entire code.
![](https://github.com/bobbyg31425/EC544_Final_Project/blob/d4bf3f1561ef2790e34a1ac405c1fc69109fdca3/Images/multi_mask.PNG)

# MoveIt Path Planning and Interfacing with OpenCV

After re-executing VM setup, ROS Noetic installation, and MoveIt installation, every process finally completed successfully and RVIz was able to run.

![Screenshot from 2022-04-11 12-23-54](https://user-images.githubusercontent.com/100821409/162877696-306eb91a-f3af-43d9-ab42-78a8fe199635.png)

A tutorial with the provided Panda arm was run to get familiar with the environment. After importing the Panda robot arm into RViz, the plugin was configured according to the QuickStart tutorial provided by the official MoveIt documentation. This included configuring the Robot Description, Planning Scene Topic, Trajectory Topic, and Planning Group, as well as choosing the link to define the fixed frame. 

Trajectories were then visualized for the robot arm by defining start states and goal states. Collision detection was also tested, and when the arm was put into a position that would cause links to interfere with one another, the links were colored red. 

https://ros-planning.github.io/moveit_tutorials/doc/getting_started/getting_started.html


![Screenshot from 2022-04-11 23-54-01](https://user-images.githubusercontent.com/100821409/162877704-958ef374-c7b8-4b56-8e3e-ccf1a6a5bec8.png)

https://automaticaddison.com/working-with-ros-and-opencv-in-ros-noetic/

https://discourse.ros.org/t/ros-based-opencv-image-detection-grasping-with-arduino-braccio-arm/15635

In order to import our robotic arm into MoveIt for path planning and simulation, a 3D model will have to be created and converted via SolidWorks to URDF (Universal Robot Description Format)

