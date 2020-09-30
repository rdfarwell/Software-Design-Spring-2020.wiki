[Home](Home)

# Problem Statement

Implement the Cosine Similarity, Hamming Distance, and Euclidean Distance functions as class methods. You may assume that the inputs to the Cosine and Euclidean similarity methods are arrays. Assume that the inputs to the Hamming similarity method are Strings consisting of 1s and 0s. Your solution should work for any size of array or string, and for each method you should check that the inputs are of the same length.

# User Documentation

This program is just a tester of three different methods. So the user can only run the program and see that the tests have passed.

# Developer Documentation

There are three separate classes, `Cosine`, `Euclidean`, and `Hamming`, that contain a similarly named method that compute the Cosine Similarity, Euclidean Distance, and Hamming Distance respectively. They each use a predetermined formula and return their respective results. Each class has a test class that utilizes JUnit 5 and performs 5 tests on each method. At least one of each test tests that the length checker works (returns -1).

### UML Diagram

![UML Diagram](https://raw.githubusercontent.com/rdfarwell/Software-Design-Spring-2020/master/oral_exam1/S27_MachineLearning_Easy/MachineLearning_Easy_UML_Diagram.png)

# Source Code

[Source Code](https://github.com/rdfarwell/Software-Design-Spring-2020/tree/master/oral_exam1/S27_MachineLearning_Easy/src)