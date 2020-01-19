In this class we solved a algorithmic problems as - What is the shortest path in the graph, does the graph is a connective graph, how to read graph from file and how save graph as file.

An object from class Graph_Algo contain the follow feature:
* graph - this is the graph that we perform the algorithms on.

**Methods in Graph_Algo:**
* Init: This method get a graph from the user or from file and make him to the algo graph.
* Copy: This method compute a deep copy of this graph.
* Save: This method get a optional name and save the graph to a file.
* IsConnected: This method check if exist a valid path from EVREY node to each.
* ShortestPathDist: This method get Src and Dest that represented by the key of the desired nodes and returns the length of 
  the shortest path between src to dest.
* ShortestPath: This method get Src and Dest that represented by the key of the desired nodes and return the vertexes that 
  should pass in the shortest path.
* TSP: This method get group of Vertexes and return the most optional Path to visit each node in the targets List.