[Home](Home)

# Problem Statement

Reimplement the example in Section 23.8 using Locks and Conditions.

# User Documentation

The user can run this program to see an Buffer run using locks and conditions. There isn't much for the user to do besides run the program and observe the output.

# Developer Documentation

This program demonstrates a Buffer using locks and conditions. There is a Consumer that reads in the data and a Producer that writes the data to the Buffer. Using locks and conditions, they signal each other as they do things so that one doesn't get too far ahead or behind the other. The program creates and runs through 1 to 10 values as it demonstrates live where the different threads are at.

### UML Diagram

![UML Diagram](https://raw.githubusercontent.com/rdfarwell/Software-Design-Spring-2020/master/oral_exam2/23-13_CircularBuffer_Medium/CircularBufferUML.png)

# Source Code

[Source Code](https://github.com/rdfarwell/Software-Design-Spring-2020/tree/master/oral_exam2/23-13_CircularBuffer_Medium/src)