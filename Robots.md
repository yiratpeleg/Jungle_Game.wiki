This class build single robot.
An object from class Robots contain the follow feature:
* Pos - represent the locatiobn of the robot on the axis - X, Y, Z.
* Value - represents the points earned by the robot.
* Id - represent the ID of the robot
* Pic - represent the picture of the robot (in our case Moneky).
* Dest - represent the destination node that the robot go to.
* Speed - represent the speed of the robot.
* destFruit - represent the deatination of the robot

In order to build robot there is constructor:
* Defult constructor - the user just need to declare about the fruit without else parameters.

#### Method:

* init: This method get a jason file that represent robot and make him to robot object.

There is get method and set methot for each feature.
There is toString method to print the node.

An example of robot from the class:

Robot:
* id = 4
* value = 20.0
* pic = picture of moneky.
* location = (0,0,0) (it's mean that x=0 & y=0 & z=0).
* speed = 8
* dest = 5

Note: The destination of the robot represented by the key of the node.