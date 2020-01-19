An object from the RobotsList class is a collection of Robots. In order to realize a RobotsList we used the LinkedList class where each node contains robot object.

An object from class RobotsList contain the follow feature:
* robots - represent the list of the robots.
* AmountRobots - represents the amount of robots.
* numGame - represent the specific game service.

In order to build RobotsList there is constructor:
Constructor that get the game service - the user need to give game service.

### Methods in RobotsList class:
* listR - this method get a list of string. Every node in the list represent a robots json file and the method turns them into robots-type objects.
* getAmountRobots - this function filters out the number of the robots from the json game file.