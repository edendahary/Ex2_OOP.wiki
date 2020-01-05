# DGraph
* This interface represents a directional weighted graph.
 * The interface has a road-system or communication network in mind - and should support a large number of nodes (over 100,000).
 * The implementation should be based on an efficient compact representation (should NOT be based on a n*n matrix).
# Methods
## node_data getNode(int key)
This Method giving us the node_data by the node_id(key).
## edge_data getEdge(int src, int dest)
This Method giving us the data of the edge (src,dest).
## addNode(node_data n)
This Method add a new node to the graph with the given node_data.
## connect(int src, int dest, double w)
This Method Connect an edge with weight(w) between node src to node dest.
Creating a new edge and putting it in the map and adding the edge to the node (nodeDataEdgeMap).
## getV()
This Method returning collection representing all the nodes in the graph.
## getE(int node_id)
This Method returning collection representing all the edges getting out of the given node (all the edges starting (source) at the given node).
## removeNode(int key)
This Method Delete the node (with the given ID) from the graph and removes all edges which starts or ends at this node.
## removeEdge(int src, int dest)
 Delete the edge from the graph.
## nodeSize()
return the number of vertices (nodes) in the graph.
## edgeSize()
return the number of edges (assume directional graph).
## getMC()
return the Mode Count - for testing changes in the graph.

