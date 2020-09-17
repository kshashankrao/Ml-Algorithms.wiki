BFS:

Visit the neighboring vertices close to the source node. Repeat till no connection is formed.<br/>

Example - <br/>
![Graph](https://user-images.githubusercontent.com/30951525/93407260-fefa8a00-f891-11ea-9b03-bc3078d679fb.png) <br/>

1. The data structure is in the form of queue. 
2. If source vertice is 0, then push 0, 1 and 3 to the queue. 
3. The next step is to take the neighbor of either 1 or 3. In this case we take 1.
4. In this case take unvisited and neighboring vertices of 1. So we push 2, 5 and 6.
5. For 3, we push 4 only as 2 is already visited or pushed into the queue.
6. Repeat until the last possible vertices.

DFS:

Take the same example used earlier.
1. The data structure is stack. Take 0 as source/root node.
2. Push 0 to the stack and proceed in a linear fashion until a deadend. Then backtrack.
3. Firstly push 1, 2, 3 and so on. In undirected graph, the order does not matter. 
