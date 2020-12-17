 # DWGraph_DS class:
 This class creates an directed weighted graph.
  In order to create this graph we used two logical classes we wrote- NodeData class and EdgeData class.

## This class use two containers(hash map):
1) HashMap<Integer,node_data> _nodeData- this hash map in hash map store all the node that you add( see function AddNode) to this graph.
2) HashMap<node_data,HashMap<node_data,edge_data>> _edgeData - this hash map store all the edges that you connect(see function connect) in to this graph. 
