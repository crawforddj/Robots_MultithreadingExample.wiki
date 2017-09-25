Welcome to the Robots_MultithreadingExample wiki!

The finished product will be an app where we can spawn robots and have them travel around a battleground fighting each other.

The goals of the project are:
 - To practice/develop multithread programming skills
 - To practice/develop programming using design patterns
 - To demonstrate competence in C#/.Net programming
 - To make something that is fun to watch

I am hoping to proceed in the following order:
 1. Create robot factory as an Abstract Factory to allow the building of Robots with different parts an attributes while allowing for easy expansion of the robot and robot part libraries.
 2. Create a map factory that can generate maps for the robots to battle upon. The map will be made up of cells that will accommodate either {a robot, an obstacle , nothing}.
 3. Create a Log that receives communications about events on the board.
 4. Create Console-Based driver to start the Log on it's own thread, The battleground as a Singleton, and robots on their own thread. Logs will be used to determine proper functionality.
 5. Create GUI-Based driver
 6. Add robot designer that allows the user to pick parts for their robots and spawn them into the battleground
