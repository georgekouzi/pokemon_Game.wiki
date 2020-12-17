 # DWGraph_DS class:
 This class creates an directed weighted graph.
  In order to create this graph we used two logical classes we wrote- NodeData class and EdgeData class.

### This class use two containers(hash map):
1) HashMap<Integer,node_data> _nodeData- this hash map store all the node that you add( see function AddNode) to this graph.
2) HashMap<node_data,HashMap<node_data,edge_data>> _edgeData - this hash map store all the edges that you connect(see function connect) in to this graph. 

### variable:
* sizeOfEdge value(int)- count the number of edges on this graph 
* modeCount value(int)-count the changes in the graph
### In this project we are used 11 functions: 
1) public node_data getNode(int key)- This function returns from the _nodeData container the node with the same key as the key that this function receives,
If this key does not exist it will return null.
2) public edge_data getEdge(int src, int dest)- This function returns from the _edgeData container the edge with the same keys(The first key is the key of the source node, the second key is the key of the destination node),If this keys does not exist it will return null.
3) public void addNode(node_data n)- This function receives a new node and adds it to the _nodeData container and update the modeCount. If the node already exists in the function container nothing will be done
4) public void connect(int src, int dest, double w)-This function receives a Key of source node, key of destination node and weight of the new edge. and creat a new edge and adds it to the _edgeData container and update the modeCount.
if the edge already exists it will check if the weight has changed then update the weight otherwise the function will do nothing.
this function also checks if the weight is positive (i.e. does not allow insertion of negative weight)
5) public Collection<node_data> getV() - This function returns all the nodes in the graph (inside the _nodeData container).
6) public Collection<edge_data> getE(int node_id)- This function gets a source node key and returns all the neighbors of that node (i.e. returns the edges from the _edgeData container that have the same source node that this function received).
If there are no neighbors to this node or this node does not exist at all the function will return an empty list
7) public node_data removeNode(int key)- This function receives a key of a particular node and deletes it from the graph. This function searches for all the nodes whose neighbor is the key owner of the node we received and deletes them. Finally it will delete the node from both _edgeData and nodeData and return the node we deleted. If this node does not exist the function will return null.
8) public edge_data removeEdge(int src, int dest) -This function gets two keys, a source node key and a destination node key, the function checks if there is such an edge in the graph then it deletes it and returns it.
If the edge does not exist the function returns null.
9) public int nodeSize()-This function returns to me the amount of nodes that exist in the graph.
10) public int edgeSize() -This function returns to me the amount of edges that exist in the graph.
11) public int getMC() -This function returns to me the amount of operations we did in the graph.
## How It Works:
1) A graph should be created as follows: directed_weighted_graph graph DWGraph_DS().
2) At this point it is already possible to create nodes and add to the graph : 
node_data n =new NodeData()
graph.addNode(n) or  graph.addNode(new NodeData())
3) At this point you can add edgs to the graph : graph.connect(0,1,1.23432)
4) At this point In addition all other functions can be used

