In this class we solved a algorithmic problems as - What is the best fruit eating strategy.

This class represent the Automatic game.

An object from class Graph_Algo contain the follow feature:
* GraphGame - is the graph taht represent the route of the game.
* fruits - represent the list of the fruits in the current game.
* server - the game service of current game.
* numOfRobot - the amount of the robots in the current game.

In order to build Game_Algo there is constructor:

Constructor that get the game service - the user need to give game service.

#### Methods in Game_Algo:
* getEdge - this method get a fruits and returns the side in the right direction for eat this type of fruit.
* getListOfEdgeF - this method return list of edge that the fruits of the game lies on.
* locationRobot - this method places the robots in the most strategic place before the start of the game.
* nextNode - this method get specific robot and the DGraph of the game and considers the next robot's move to the nearest fruit. The function is aided in the shortestPathDist algorithm.
* runToFruitRobot - this is an auxiliary function אם move the robot from the method "next node" to the closest fruit.  