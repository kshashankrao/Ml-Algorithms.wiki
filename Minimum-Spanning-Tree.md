# Spanning Tree

For a given graph with vertices V and edges E, a spanning tree is a subset of that graph with vertices v = V and edges e = V - 1.

Many possible number of spanning tree can exists for a given graph.

# Minimum spanning tree

If a graph has edge weights, then minimum spanning tree is a spanning tree with least number of sum of edge weights.

It should not be cyclic and not be disconnected.

# Applications:

* Interconnected telephone lines, where each line is given different weights based on the city (location). Now minimum spanning tree is required while developing a network in an organization.

# Kruskal's Algorithm

1. Sort the weights in ascending order and iterate it.
2. If the edge form a cyclic pattern include in the spanning tree, else discard.
3. Repeat the process until for V - 1 iterations. 

Now how to find if a edge forms a cycle or not ?
* Union Find
* DFS 
* BFS

Here we will be using union find to check if a set of vertices are cyclic. 
1. Check the vertices of the all the edge in the graph.
2. If there are 2 vertices repeating then it is cyclic.

Example:
Consider a graph 0-1-2-0 (Cyclic graph). <br/>
Edge 1: 0 - 1 -> {0,1} <br/>
Edge 2: 1 - 2 -> {0,1,2} <br/>
Edge 3: 2 - 0 -> Both the vertices are in the subset, so it is cyclic. <br/>

# Prim's Algorithm

1. Remove all the loops and parallel edges in the graph.
2. In prim's algorithm, any vertice can be used as root node.
3. Choose the edge with least weight from the root node.
4. Repeat the procedure of choosing the edge with least weight by consider the incident nodes (all previous vertices).