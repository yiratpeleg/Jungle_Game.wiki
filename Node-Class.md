This class build single node.
An object from class Node contain the follow feature:
* Key - it the ID of this node in the graph.
* Tag - it like flag that change if we pass in this node during the path.
* Weight - it represent the cost of the path that take to get from Src to this node that represent the Dest.
* Location - represent the locatiobn of the node on the axis - X, Y, Z.
* Info

In order to build Node there is some constructor:
* Defult constructor - the user just need to declare about the node without else parameters.
* Constructor that get location - the user need to give the desired location of the node.
* Copy constructor - the user need to give node for copy.

There is get method and set methot for each feature.
There is toString method to print the node.

An example of node from the class:

Node:
* key = 1
* tag = 1 if we pass on thiss node else 0.
* weight = 7 (it's mean that from the source to this node cost 7 to get).
* location = (0,0,0) (it's mean that x=0 & y=0 & z=0).

Note: the key of the node does not depend on the user. This is automatically determined by the system.