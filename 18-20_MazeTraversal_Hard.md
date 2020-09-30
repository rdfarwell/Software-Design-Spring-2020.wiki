[Home](Home)

# Problem Statement

Using a Character Matrix, create a maze for an algorithm to solve. The maze traversal algorithm should be recursive and include a back-tracker. The final output should only show the solved path.

# User Documentation

The user can edit the maze and starting position within `MazeTraversalMain`. Then if they run the program they will see each step output for them and the final solution with just the final path.

# Developer Documentation

The program uses a recursive call to `mazeTraversal` to solve the maze. The method checks if it is on an edge, in which it would be solved, and then checks if it can move either up, down, left or right and continue in that direction. It will do this until it reaches a dead end in which it will backtrack until another path is discovered. This repeats until it reaches an edge which represents the end.

### UML Diagram

![UML Diagram](https://raw.githubusercontent.com/rdfarwell/Software-Design-Spring-2020/master/oral_exam2/18-20_MazeTraversal_Hard/MazeTraversalUML.png)

# Source Code

[Source Code](https://github.com/rdfarwell/Software-Design-Spring-2020/tree/master/oral_exam2/18-20_MazeTraversal_Hard/src)