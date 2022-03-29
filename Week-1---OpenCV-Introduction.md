# OpenCV Introduction

The first step in programming a robot arm that can distinguish different objects is to learn how to use OpenCV. OpenCV is an open source library of programming functions mainly aimed at real-time computer vision.

For the purpose of these exercises the following image of some Gameboy games is used:

![](https://github.com/bobbyg31425/EC544_Final_Project/blob/96e025a3d7986a9a2d104fb6276ebb30f75f025a/Images/gameboy_games.jpg)

## Reading and Modifying Image Data
The image is read into an integer array by using: `img = cv.imread(r'C:\Users\bobby\Pictures\games\IMG_3409.jpg')`

Using commands such as `img[x,y]`, `img.item(x,y,z)`, `img.shape`, `img.size`, and `img.dtype` all the important information about the picture can be extracted. See read_modify.py for code. The output of this code is below:

`RGB [B, G, R] of pixel 100x100:  [36 30 25]`\
`BLUE of pixel 100x100:  36`\
`Original RED of pixel 10x10:  42`\
`Modified RED of pixel 10x10:  100`\
`Image shape:  (2016, 1512, 3)`\
`Image size:  9144576`\
`Image datatype:  uint8`


## Splitting and Merging Color Channels

![](https://github.com/bobbyg31425/EC544_Final_Project/blob/8e49e66a7e8716c97ec95ae15c68b84af2efbad3/Images/gray_scale.png)

![](https://github.com/bobbyg31425/EC544_Final_Project/blob/8e49e66a7e8716c97ec95ae15c68b84af2efbad3/Images/color_scale.png)


