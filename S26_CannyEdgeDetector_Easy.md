[Home](Home)

# Problem Statement

Simple edge detection uses filters to approximate the change in intensity values across a pixel. Edge pixels are identified as those with relatively large changes across them. Filter design is critical in detecting edges in the desired direction. In the easy portion of this assignment you will use a simple 3x3 vertical edge detection filter. The Easy portion should create a gray scale image that show detected lines.

# User Documentation

The User can find the edges of a .bmp image using this program. By specifying the file path to the image in `bitMapConverter` to their desired image, the user can see an edge detected version in `output.bmp`. They just have to run the program to see the sample image converted.

# Developer Documentation

This program reads in a .bmp image file and converts it into an array of the gray scale values. It then runs it through a Canny Edge Detecting Filter to determine where the edges are at. This finds the magnitude at each specific pixel and converts it to grayscale to show detected edges. This matrix is converted back into a .bmp file as `output.bmp` for the user to see. If you want to change the input image, the file location in `bitMapConverter` will need to be changed.

### UML Diagram

![UML Diagram](https://raw.githubusercontent.com/rdfarwell/Software-Design-Spring-2020/master/oral_exam2/S26_CannyEdgeDetector_Easy/CannyEdgeDetectorUML.png)

# Source Code

[Source Code](https://github.com/rdfarwell/Software-Design-Spring-2020/tree/master/oral_exam2/S26_CannyEdgeDetector_Easy/src)