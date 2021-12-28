# isConnected:

- We'll catch a node from the graph and run a BFS on this node.

- We'll put every node we discover into a list and compare the size of the list to the size of the graph if the size does not equal to each other 
  we will update a boolean flag to False otherwise it will be True.

- we will transpose the graph and do the same check as before by running the BFS algorithem and compare the list size to the graph size and update the a 
  flag for the transpose graph to True or False.

- if both of the flags return True the graph is connected.

# Shortest Path:

 - Start by setting each node's tag to -1 whilst the source node tag is getting set to 0.
   (In this function tag represents the distance of the calculated path between the given source to another node in the graph)

 - Go through the source node out nodes list (all nodes that are being pointed by the source node) and check the distance, afterwards update the out node 
   tag to be the distance between it and the source node.

 - When arriving to the destination node pick out the minimal path and it's length and return it.

# centerPoint: 

 - We'll start by checking that the graph is connected

 - Afterwards we'll use the Dijkstra's Algorithm on every node in the graph and look for the maximal edge

 - We'll go through all of the recieved maximal edges and pick the minimal one.
   the chosen node represents the center of the given graph

# TSP:

- Go through the city list and create a shortest path dictionary using the shortest path algorithm, the dictionary contains the shortest path between 
  each node in the cities list to another node in the city list.

- Creating a permutation dictionary containing all the possible permutations of the given city list, each permutation is used as the key whilst the value 
  is the shortest path of that permutation and the path's length, we're getting the information needed from the shortest path dictionary in O(1).

- Getting the permutation which has the minimal shortest path length.

- Returning the permutation's path selected in the stage above.