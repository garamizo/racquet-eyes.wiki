Welcome to the racquet-eyes wiki!

# Algorithm
## Camera calibration
This rectify the video for more precise localization

Resources:
- [Camera Calibration Toolbox for Matlab](http://www.vision.caltech.edu/bouguetj/calib_doc/htmls/parameters.html)
- [Projective Camera Model](http://www.imatest.com/docs/projective-camera/)
- [Calibrate a Fisheye camera](https://medium.com/@kennethjiang/calibrate-fisheye-lens-using-opencv-333b05afa0b0)

## Background calculation
Median of 20 images, across all the video

## Spatial Identification with Hough Transform
It finds the court edges to rotate and translate the video

Hough transform detect lines in the form `rho = x*cos(theta) + y*sin(theta)`
![](https://lh6.googleusercontent.com/-tVZ_g0BqSU0/TwEQWJ82byI/AAAAAAAADRw/SrDLjJ-WqtE/s600/hough.png)
