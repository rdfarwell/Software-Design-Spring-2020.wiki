[Home](Home)

# Problem Statement

YOUR COMPUTER HAS CRASHED AND YOU HAVE LOST YOUR REQUEST INHERITANCE HIERARCHY!!!!!!!
All that remains of this catastrophe is your Server class, a DataGenerator class and some old output.
Back in the pre-crash days, your server would take in a variety of requests and print diagnostic information about each request.
Your mission, should you choose to accept, would be to reverse engineer an inheritance hierarchy that will model different kinds of requests with minimal code repetition.

# User Documentation

The user can run the program and see the printed output of each randomly created data type.

# Developer Documentation

The program consists of a multitude of classes. The main class is `Server` that creates various objects and prints out their contents. `DataGenerator` can randomly create and fill various data points of the various objects of the program. There are four data type classes (`File`, `Form`, `Payment`, and `Video`) in the program that create new data types and contain various identifiers. The base class `Request` is the basis of all remaining classes in the program. `Request` has a UUID and a count that is output when their respective methods are called. Each subclass of `Request` adds data types, their own counts, and overrides the previous `.toString()` method. Each class adds a data type and one of each is created and printed out by `Server`.

### UML Diagram

![UML Diagram](https://raw.githubusercontent.com/rdfarwell/Software-Design-Spring-2020/master/oral_exam1/S23_RequestInheritance_Easy/RequestInheritance_Easy_UML_Diagram.png)

# Source Code

[Source Code](https://github.com/rdfarwell/Software-Design-Spring-2020/tree/master/oral_exam1/S23_RequestInheritance_Easy/src)