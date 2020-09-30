[Home](Home)

# Problem Statement

Write an application that plays "guess the number" as follows: Your application chooses the number to be guessed by selecting a random integer between 1 and 1000. A JTextField is used for input of the guess. After each guess is entered, the background changes color changes in response. If it turns red, the guess is warmer than the past guess and Blue is colder. There is also a label that displays if the guess is too high or too low. When the guess is correct, the background turns green, the text field becomes uneditable, and "Correct!" is displayed. There is also a button that will reset the game and create a new random number.

# User Documentation

The user is able to enter guesses into a text field. After each guess is entered, the background changes color changes in response. If it turns red, the guess is warmer than the past guess and Blue is colder. There is also a hint that tells you if the guess is too high or too low. When the guess is correct, the background turns green, the text field becomes uneditable, and "Correct!" is displayed. There is also a button that will reset the game. Invalid entries will turn the background yellow and a "Invalid Entry" will be displayed.

# Developer Documentation

The program consists of a main class `GuessNumber` that creates a GUI object of class `GuessNumberGUI`. This GUI consists of one text field and a button. Upon creation of the GUI object, a `RandomNumber` object is created that contains a random number variable and is able to track the most recent guess. The user can enter guesses into the text field and they are sent to the method `RandomNumber.guess`. This method checks the entry for validity, checks against the random number, and checks against the previous guess to give proper output. Once the reset button is pressed, a new `RandomNumber` object is created and the game can go on.

### UML Diagram

![UML Diagram](https://raw.githubusercontent.com/rdfarwell/Software-Design-Spring-2020/master/oral_exam1/12-14_GuessNumber_Medium/GuessNumber_Medium_UML.png)

# Source Code

[Source Code](https://github.com/rdfarwell/Software-Design-Spring-2020/tree/master/oral_exam1/12-14_GuessNumber_Medium/src)