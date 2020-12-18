 # DWGraph_AlgoGW class:
 This class allows you to do operations on a graph that require different algorithms.
### The actions that can be done on a graph:
1) Finding the short path between source node and destination node.
2) Finding the short path distance between source node and destination node.
3) deep copy can be made to the graph.
4) Check if the graph is a strong connected - an improved dfs algorithm is used, this algorithm checks if it can be reached from another node to another node.
5) Writing the graph for the file - the writing is done in json format.
6) Reading a graph from a file - reading from json file.
### This class use one containers(hash map):
1)  HashMap<Integer,nodeAlgo> node_info - use as data sruct to find short path list and short path distance. 

### variable:
* dijkstraSrc value(int) and  modeCount value(int) - These two variables are meant to test whether the dijkstra algorithm should be run: the modeCount checks if no change is made to the graph and dijkstraSrc checks if it is the same source node that we used in the previous operation, if these two variables have not changed then there is no need to run the algorithm again, but If one has changed it is necessary to run the algorithm again.
* Tarjan_Algo - an object  of type TarjanAlgo (see in inner classs TarjanAlgo) - this object use as data sruct to find if the graph is strongly connected or not.
* _DWGraph

### In this project we are used 8 public functions: 
1) public void init(directed_weighted_graph g) - This function allows you to do slow copy on graph (point to g graph)
2) public directed_weighted_graph getGraph() - This function return your graph
3) public directed_weighted_graph copy() - his function returns a deep copy of the graph on run time o(m+n).
4) public boolean isConnected() - This function checks if there is a Path from each node to all the nodes With Dfs Algorithm-
	   this is an improved DFS called Tarjan Algorithm.
	    after use DFS Algorithm  we checking the number of connected on the graphs(_count_connected_graphs) if _count_connected_graphs equal to 1
	    So the graph is strongly connected and can be reached from any node to any other node.
	    we use inner class Tarjan_Algo- serves data Structure: stack ,lowlink ,count and _count_connected_graphs.
	    run time O(E + V): E- the number of ribs, V- the number of nodes.  
5) public double shortestPathDist(int src, int dest) - returns the length of the shortest path between src to dest.
	  if src==dest we return 0 or if no path between the node we return -1.
	  In order to find the shortest distance from source node to destination node  we will use the algorithm of dijkstra.
6) public List<node_data> shortestPath(int src, int dest) - returns the the shortest path between src to dest - as an ordered List of nodes:
	  source--> n1-->n2-->...destination.
	  if no such path --> we returns null.
	  In order to find the shortest path from source node to destination node we will use the algorithm of dijkstra.
7) public boolean save(String file) - Saves this directed weighted graph to this json file name(String file).
	  This function path of json file name on the computer. 
	  The default path to this file is in the project folder.
	  we use inner class call serialize- Which allows us to extract the information we need and write it into the json file.
	  The information we want to keep is: array of all edges and array of all nodes.
	  the run time is: O(E*V)- E - edges and V-nodes.
	  we use gson jar to get json file saved.
	  if the save successfully The default path to this file is in the project folder.
8) public boolean load(String file) - Load this json file (directed weighted graph).
	 This function path of json file name on the computer. 
	  The default path to this file is in the project folder.
	  we use inner class call deserialize(see on inner class deserialize)- Which allows us to extract the information from the json file that we need 
          and read it and create a new graph .
	  and its data can be used to recreate the object in memory.
	 The information we want to load is: array of all edges and array of all nodes.
	 the run time is: O(E*V)- E - edges and V-nodes.
	  we use gson jar to get json file load.

### In this project we are used 8 private functions: 
1) private void DFS(node_data n) - This algorithm makes it possible to go over a weighted directed graph
     the node stack, which starts out empty and stores the history of nodes explored but not yet committed to a strongly connected component.
     as nodes are not popped as the search returns up the tree; they are only popped when an entire strongly connected component has been found.
     The outermost loop searches each node that has not yet been visited, ensuring that nodes which are not reachable from the first node are still 
     eventually traversed. 
     finding all successors from the node v, and reporting all strongly connected components of that subgraph.
     When each node finishes recursing, if its lowlink is still set to its index, then it is the root node of a strongly connected component, formed by 
     all of the nodes above it on the stack.
     The algorithm pops the stack up to and including the current node, and presents all of these nodes as a strongly connected component.
     Note that v.lowlink := min(v.lowlink, w.index) is the correct way to update v.lowlink if w is on stack.
     Because w is on the stack already, (v, w) is a back-edge in the DFS tree and therefore w is not in the subtree of v. Because v.lowlink takes into 
     account nodes reachable only through the nodes in the subtree of v we must stop at w and use w.index instead of w.lowlink.
2) private void  dijkstraAlgo(int src) - This algorithm makes it possible to go over a weighted directed graph
	  And find the cheapest ways from the source node to the rest of the graph nodes.
	  The weights in the graph symbolize distance. 
	  The shortest route between two points means the route with the lowest amount of weights between the two vertices.
	  we use inner class that call nodeAlgo to save all the  data that dijkstra algorithm need.
	  Ran time- O(E*log(V)) because we create PriorityQueue and compare the node by the minimum distance .
### In this project we are used 4  inner class:
1) private class nodeAlgo - This inner class serves as an auxiliary class for the dijkstra algorithm enabling the creation of smart nodes
	  It keep the ID(id) of each node in our graph ,keep the node(pereants) that comes before the this node in the shortest path, 
	  also keeps the distance(dist) from the source point to the current node, 
	  and in addition keeps a Boolean variable(vis) that informs the algorithm if he visited this node or not.
2) private class TarjanAlgo -This class serves as an auxiliary class for the Tarjan algorithm that uses an improved dfs algorithm.
	 This class makes use of: 
	 _count_connected_graphs- Count how many graphs we have connected, 
	 if we accept that there is only one graph connected then we can say that our graph is strongly connected.
3) private class minDistanse implements Comparator<nodeAlgo> - this inner class allows as to compare between two node distance 
4) private class deserialize implements JsonDeserializer<directed_weighted_graph> - This class is used as an auxiliary class for the load function. 
          Allows you to disassemble a json file into an array
	  of nodes and array of edges and in the transition to the new graph we insert the new vertices and edges.
	  This class inherits from JsonDeserializer which makes it easier for the gson 
	  to build a json file according to the parent in the function of the internal class deserialize.
5) private class serialize implements JsonSerializer<directed_weighted_graph> - his class is used as an auxiliary class for the save function. Allows you 
         to to read a json array file.
	 read json array file  of edges and nodes.
	 This class inherits from JsonSerializer which makes it easier for the gson 
	 to read a json file according to the parent in the function of the internal 
         class serialize.

## In addition:
It is recommended to read about the dijkstra and Tarjan algorithms in order to understand how they work:
https://en.wikipedia.org/wiki/Tarjan%27s_strongly_connected_components_algorithm.
https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm.

## How It Works:
1) In the first step, a directed weighted graph must be created - For example: 
        #### directed_weighted_graph g = new DWGraph_DS()

    #### g.addNode(new NodeData())-->key number 0

    #### g.addNode(new NodeData())-->key number 1

	#### g.addNode(new NodeData())-->key number 2
	
    #### g.connect(0, 1, 6.11);
	#### g.connect(1, 0, 6.11);
	#### g.connect(2, 1, 9.321);
	#### g.connect(1, 2, 1.321);
2) At this point we will create the class object : 
   #### dw_graph_algorithms algo = new DWGraph_AlgoGW().

3)  In this step We bind the graph we created in the first step to the object by using 
    the init function that makes a shallow copy - For example: 
    #### algo.init(g)
4)  You can now use all the functions of the class,  For example: 
    * #### algo.isConnected() --> return true or false (if the graph is strongly connected)    
    * #### algo.shortestPathDist(0, 2).
    * #### algo.shortestPath(0, 2).
    * #### directed_weighted_graph g1=algo.copy().
    * #### algo.save("file//testGraph1").
    * #### algo.load("file//testGraph1").