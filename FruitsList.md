An object from the FruitsList class is a collection of Fruits. In order to realize a FruitsList we used the LinkedList class where each node contains fruit.

An object from class FruitsList contain the follow feature:
* frutis - represent the list of the fruits.
* AmountFruits - represents the amount of fruit.
* numGame - represent the specific game service.

In order to build FruitsList there is constructor:
Constructor that get the game service - the user need to give game service.

### Methods in FruitsList class:
* listF - this method get a list of string. Every node in the list represent a fruits json file and the method turns them into fruit-type objects.
* getAmountFruits - this function filters out the number of the fruits from the json game file.