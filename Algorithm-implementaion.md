# The way we implemented the algorithm

Shortest Path:

Take the source node and run dijkstra algorithm on it.

Go to the destination node: by taking every time its pointer to "father" we will get the full path, by taking his "weight" we will get the path value

Center:

Run dijkstra algorithm on each of the nodes of the graph, each time we check who is the node with the maximum weight and eventually we will take the node with the minimum-maximum weight

TSP:
We will simply run Shortest Path on each node in the list of cities