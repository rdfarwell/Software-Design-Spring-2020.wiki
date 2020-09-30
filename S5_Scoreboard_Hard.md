[Home](Home)

# Problem Statement

Your task is to design a software scoreboard system that can handle a wide variety of sports.

Construct a class hierarchy that allows you to score football, basketball, soccer, and hockey.

You must at a minimum include methods that:

* set the teams
* get the teams
* get the scores for each team
* addScore
* getScoringMethods
* start the game
* end the current period of play
* get the current period of play
* get length of period
* get name of period (quarter, half, etc.)
* is the game over?
* winning team

Construct a command line interface that allows a user to select the type of game from the hierarchy above, and interactively keep score of the game. Your interface should be written in a generic way using polymorphism. No credit will be granted for a user interface with game‐specific code. For example your Football class should not contain a method that prints out a portion of the user interface.

# User Documentation

The user can start up the scoreboard and will be asked to pick a game type of either Football, Hockey, Soccer, or Basketball. Once they have made a selection, they will be asked to enter two team names. A menu will pop up asking them to choose various options specific to the game they have choosen in order to add points to specific teams. They can also choose to end the current period of play. Once the game is over, the winner is displayed along with the final scores.

# Developer Documentation

This code is an example of Polymorphism that is demonstrated by a Scoreboard object that is extended by four separate sport classes. Each class has a unique set of initializers that makes Scoreboard unique to that class, but they also override the `addScore` method. Each specific sports class has a different `addScore` method. The `addScore` Method takes in a team name and scoring method, and then adds the specific scoring method's point value to the given team's total score.

The `Scoreboard` class consists of various getters and setters for number of periods, name of period, current period, team names, and scores. And it also has methods that return the winner and check if the game is over.

The `Main` class controls a menu interface where the user can input a displayed choice to affect different parts of the scoreboard. This class contains a check that the user input is valid.

### UML Diagram

![UML Diagram](https://raw.githubusercontent.com/rdfarwell/Software-Design-Spring-2020/master/oral_exam2/S5_Scoreboard_Hard/ScoreboardUML.png)

# Source Code

[Source Code](https://github.com/rdfarwell/Software-Design-Spring-2020/tree/master/oral_exam2/S5_Scoreboard_Hard/src)