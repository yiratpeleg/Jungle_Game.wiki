This class there are functions that are responsible for the operation of the game.

This class represent the Manual game.

For example, how all the method work when the game is running.

An object from class MyGameGUI contain the follow feature:
* fruits - represent the list of the fruits in the current game.
* GraphGame - is the graph taht represent the route of the game. 
* g - represent the GUI object for drawing the game.
* server - the game service of current game.
* game_algo - represent an object from the Game_ALgo class for used the algoritems.
* b - boolean variable for help in calculating functions.
* manual - boolean variable for help in calculating functions.
* auto - boolean variable for help in calculating functions.
* r

There is get method and set methot for each feature.

In order to build MyGameGUI object there is constructor:

defult constructor - in this constructor the user chose the level of the game and then the mode of the game. There is two option: Manual or Aotomatic.

#### Methods in MyGameGUI:
* FruitsGui - this method responsible for drawing the fruits in the game.
* robotsGui - this method responsible for drawing the robots in the game.
* AddRobot - with this method the player able to places the robots on the graph.
* moveRobotsAutomatic - This function updating new robot location during the automatic game.
* moveRobotsToDest - This function move the robot to him dest during the menual game.
* moveRobotByClick - with this method the player able to move the robots on the graph.
* getTheRobot - An auxiliary function that found the node on which the robot is clicked.
* getNextNode - An auxiliary function that found the node on which the robot is clicked.
* run - this method run the game.
* myGrade - this function takes from the server as points earned in the game. 
* getG - this method return the gui that draw the graph.
* numOfMove - This function get the server and calculates the amount of moves during the game.
* numOfSleep - This function check the num of sleep for the run function.
* myScore - This function extracts the results from DB of the game by id.




