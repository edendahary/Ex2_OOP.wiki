# Graph_Algo
*  This interface represents the "regular" Graph Theory algorithms.

# Methods
## init(graph g)
This Method Init this set of algorithms on the parameter - graph.

## graph copy()
This Method Compute a deep copy of this graph.

## void init(String file_name)
This Method Init a graph from file.

## save(String file_name)
This Method Saves the graph to a file.

## isConnected()
This Method Returns true if there is a valid path from every node to each
other node. 

## shortestPathDist(int src, int dest)
This Method returns the length of the shortest path between src to dest.

## shortestPath(int src, int dest)
This Method returns the the shortest path between src to dest - as an ordered List of nodes.

## TSP(List<Integer> targets)
This Method computes a relatively short path which visit each node in the targets List.

