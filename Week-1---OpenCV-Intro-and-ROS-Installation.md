# OpenCV Introduction

The first step in programming a robot arm that can distinguish different objects is to learn how to use OpenCV. OpenCV is an open source library of programming functions mainly aimed at real-time computer vision.

For the purpose of these exercises the following image of some Gameboy games is used:

![](https://github.com/bobbyg31425/EC544_Final_Project/blob/96e025a3d7986a9a2d104fb6276ebb30f75f025a/Images/gameboy_games.jpg)

## Reading and Modifying Image Data
The image is read into an integer array by using: `img = cv.imread(r'C:\Users\bobby\Pictures\games\IMG_3409.jpg')`

Using commands such as `img[x,y]`, `img.item(x,y,z)`, `img.shape`, `img.size`, and `img.dtype` all the important information about the picture can be extracted. See read_modify.py for code. The output of this code is below:

```RGB [B, G, R] of pixel 100x100:  [36 30 25]
BLUE of pixel 100x100:  36
Original RED of pixel 10x10:  42
Modified RED of pixel 10x10:  100
Image shape:  (2016, 1512, 3)
Image size:  9144576
Image datatype:  uint8
```


## Splitting and Merging Color Channels

By using `b, g, r = cv.split(img)` the three color channels can be split up. Putting the three color channels side by side using this method produces the image below. You'll notice that each image is grayscale, a product of using the split command since this produces single channel images (i.e no color). Keep in mind that recombining the 3 grayscale image produces the same color photo, the gray is merely due to how it is represented on the screen.

![](https://github.com/bobbyg31425/EC544_Final_Project/blob/8e49e66a7e8716c97ec95ae15c68b84af2efbad3/Images/gray_scale.png)

To see the color color channels as we would expect we need to set the color components we don't want to see equal to zero.

![](https://github.com/bobbyg31425/EC544_Final_Project/blob/8e49e66a7e8716c97ec95ae15c68b84af2efbad3/Images/color_scale.png)


## Connecting to Webcam to Take Photo

With only a few lines of code and a USB webcam plugged into the computer a photo can be taken at the moment the program is executed. Below is a snippet of the code, please see photo_capture.py for full code. 
```python
cap = cv.VideoCapture(0)
ret, frame = cap.read()
cv.imwrite('webcam_photo.jpg',frame)
```

Here is an example photo taken by the webcam. Not bad resolution for a 30 dollar webcam!

![](https://github.com/bobbyg31425/EC544_Final_Project/blob/11b0d0052e9965f17e6c1a222478c37411c22077/Images/webcam_photo.jpg)


## Connecting to Webcam to Capture Video

The setup for capturing a video is very similar to taking a picture, except now the `cap.read` command occurs in a while loop. Unlike the previous example where a single frame is saved to a JPEG file, now every frame is displayed continuously to the user to produce a video! See video_capture.py for full code.

```python
while cap.isOpened():
    ret, frame = cap.read()
    
    # Show image to user
    cv.imshow('Webcam', frame)
    
    # Close webcam feed if q is pressed
    if cv.waitKey(1) & 0xFF == ord('q'):
        break
```

The video can also be saved to an output file. However, README files don't do well with embedded video files, so if you want to see an example output file please navigate to Images/test_video.avi.

# ROS Installation and Intro
The ROS environment is built on nodes, where each node handles a subgroup of tasks and can communication with one another. Nodes can publish information through topics, and if other nodes are interested in accessing the information they can subscribe to the topic. Topics are essentially pipes that connect the nodes and allow them to send messages to one another. There is a central node called the ROS master node that can run everywhere in the network.

Ubuntu Mate 18.04.2 was installed onto Raspberry Pi even though newest version is 20.04.4 because 20.04.4 was having issues with Raspberry Pi Model 3 B+. This issue is published and well known.  