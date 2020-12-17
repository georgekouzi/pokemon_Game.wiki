## class NodeData:
This  class allows you to create nodes with unique key and do various actions.
### variable:
 * key value(int) - 
 This variable (int) is the node id of this node. It is guaranteed that there will be no nodes with the same key.
 The id is static generated and cannot be changed. Each time we create a new node the static variable will raise the id of the last node we created in one, the id will not be negative because the count starts from zero.

* Location(point3D) - This variable places the node in the sword, i.e. keeps within it the position of the node, the position of the node is determined by three variables x, y and z.
 This variable is of type point3D and is inherited from geo_location interface.
 
 * weight- holds the cheapest weight-But in this project it was not used.
 * info(string) - indicates if we visited this node.
 Used by certain algorithms to know whether they have visited this node or not. For example, the Tarjan_Algo algorithm is used.
 * tag(int)- in this project it was not used. 

### In this project we are used only 5 functions: 
(other functions are not used)

1) public int getKey() - return the key number.
2) 	public geo_location getLocation() - returns where the node is in space.
3)	public void setLocation(geo_location p) -update where the node is in space.
4)	public String getInfo() -Returns (String) if we visited on this node or did not visit.
5)	public void setInfo(String s)- update
if we visited on this node or did not visit.

## In addition:
There is an equals function that compares nodes by their key and location in space. If the node has the same key and the same location in space then it is equal to this node .
## How It Works:
We will first create a node:
node_data n =new NodeData()
* The contractor gets nothing and is just starting the variables (the key is created automatically from 0 and so on).
### Use of functions:
* n.getKey()-return the key number
* n.getInfo() -return string false or true.
* n.setInfo(true/false)- get true or false strung and update the info to be true or false.
* n.getLocation()-
return object Which holds the location in the space of that node.
* n.setLocation(geo_location p)- Updates the location in the space of the same node.

















