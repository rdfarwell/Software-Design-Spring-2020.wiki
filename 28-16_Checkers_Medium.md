[Home](Home)

# Problem Statement

Convert the given Tic-Tac-Toe program to a Checkers server. It should only allow valid moves and give an option to end the game.

# User Documentation

The user is able to play someone in a game of checkers. The game is a basic implementation of checkers in which the user can jump the other player and only make valid moves. To move a piece, select a piece with one click and then the desired location on the next click. Keep an eye on the chat box for useful info. If the `E` in the bottom left square is pressed twice, the game is ended and the user can leave.

# Developer Documentation

This is a multi-threaded server that runs a game of checkers. The server waits for the two users to start and then mediates the gameplay between the two players.

### Server

The Server side handles all the rules and communication between the two players. When a move is made, the server takes in the two locations and checks that the move is valid, and checks if there was a capture. The server then sends the corresponding locations to the other client so they can update their board and start their turn.

### Client

The Client side handles the GUI and Action listener for the board. The GUI uses marks in an array to determine what shape to draw in each square of the board. Each square is its own object with a listener and a set mark to display. The client can also take in information from the server and update the board as needed.

### UML Diagram

![UML Diagram](https://raw.githubusercontent.com/rdfarwell/Software-Design-Spring-2020/master/oral_exam2/28-16_Checkers_Medium/CheckersClient.png)

# Source Code

[Source Code](https://github.com/rdfarwell/Software-Design-Spring-2020/tree/master/oral_exam2/28-16_Checkers_Medium/src)