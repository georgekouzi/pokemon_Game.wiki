# class edge data :

 This class is used to create a side in the graph, it holds the source node, the target node and the weight.
 ### variable:
 * src value(int)-Specifies the key of the source node.
 * dest value(int)-Specifies the key of the destination node.
 * w (Weight) value(double) -Indicates the weight between the two nodes.
 * info value(string)-Not used in this project
 * tag value(int)- Not used in this project.
 ### In this project we are used only 4 functions: (other functions are not used) 
 1) public int getSrc()-return the id of the source node of this edge.
 2) public int getDest()-return the id of the destination node of this edge.
 3) public double getWeight()-return the weight of this edge
 4) public void setWeight(double w) -update the the weight.
 
 ## How It Works:
 We will first create a edge object:

 edge_data edge =new EdgeData(int source , int destination, double Weight ).
 * The constructor gets the id of the source node, the id of the destination node and the weight between them.
 ### Use of functions:
* edge.getSrc() -return the id of the source node
* edge.getDest()-return the id of the destination node
* edge.getWeight()-return the weight of this edge
* edge.setWeight(double w) - update the the weight 






