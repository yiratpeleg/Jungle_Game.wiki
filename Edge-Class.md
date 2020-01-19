This class build single edge.

 An object from class Edge contain the follow feature:
* Src - the key of tne node that represent the source.
* Dest - the key of tne node that represent the destination.
* Tag - it like flag that change if we pass in this edge during the path.
* Weight - how much cost to pass on this edge in the path.
* Info.

In order to build Edge there is some constructor:

**Defult constructor** - the user just need to declare about the edge without else parameters.

**Constructor that get Src, Dest, Weight** - the user need to give the key of the node source and the destination node, the weight that cost to pass on this edge.

**Copy constructor** - the user need to give edge for copy.

There is get method and set methot for each feature. There is toString method to print the edge.

An example of node from the class:

Edge:
* Src = 3 (the key of the source node).
* Dest 20 (the key of the destination node).
* Weight = 6
* Tag = 1 if we pass on thiss node else 0.
 
Note: for get the key of the nodes the user should use in the methode getKey().