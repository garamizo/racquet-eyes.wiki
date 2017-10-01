Welcome to the racquet-eyes wiki!

# Algorithm
## Camera calibration
This rectify the video for more precise localization

## Background calculation
Median of 20 images, across all the video

## Spatial Identification with Hough Transform
It finds the court edges to rotate and translate the video

Hough transform detect lines in the form `rho = x*cos(theta) + y*sin(theta)`
![](https://lh6.googleusercontent.com/-tVZ_g0BqSU0/TwEQWJ82byI/AAAAAAAADRw/SrDLjJ-WqtE/s600/hough.png)
