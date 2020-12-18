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
1)public void init(directed_weighted_graph g)
2)public directed_weighted_graph
3)public directed_weighted_graph copy()
4)public boolean isConnected()
5)public double shortestPathDist(int src, int dest)
6)public List<node_data> shortestPath(int src, int dest)
7)public boolean save(String file)
8)public boolean load(String file)
### In this project we are used 8 private functions: 
1) private void DFS(node_data n)
2) private void  dijkstraAlgo(int src)
3) private void Update(int src)
### In this project we are used 4  inner class:
1) private class nodeAlgo

2) private class TarjanAlgo
3) private class minDistanse implements Comparator<nodeAlgo> 
4) private class deserialize implements JsonDeserializer<directed_weighted_graph>
5) private class serialize implements JsonSerializer<directed_weighted_graph>

## In addition:

## How It Works:

