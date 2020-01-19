This class build single fruit.
An object from class Fruits contain the follow feature:
* Pos - represent the locatiobn of the fruit on the axis - X, Y, Z.
* Value - represent the point that the fruit is worth.
* Type - represent if the fruit is Banana or Apple.
* Pic - represent the picture of the fruit (Banana orApple).

In order to build Fruits there is constructor:
* Defult constructor - the user just need to declare about the fruit without else parameters.

#### Method:

* init: This method get a jason file that represent fruit and make him to fruit object.

There is get method and set methot for each feature.
There is toString method to print the node.

An example of fruit from the class:

Fruits:
* type = 1 (apple)
* value = 7.0
* pic = picture of apple.
* location = (0,0,0) (it's mean that x=0 & y=0 & z=0).

Note: An apple can only be eaten if the key of the source node bigger then  the destination node on the edge. Banana is just the opposite.

Note: All fruits must be on one edge of the graph.