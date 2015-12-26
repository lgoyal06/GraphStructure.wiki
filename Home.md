##Algorithm: To Find all Possible Paths from Node A to Node B in given Graph 

###Given: 

A weighted Directed graph G with M nodes is maintained in memory by Map (Key as Node and Value as list of edges containing connected nodes with Weight).This algorithm finds all possible paths from Node A to Node B of Graph G

###Data Structure Used:
	Stack -> DEPTH_FIRST_TRAVERSE_STACK : To hold list of nodes of graph by traversing in Depth First Order 
	Stack -> BUILD_PATH_STACK : To hold list of nodes that build path starting from Starting Node to Destination node
	Map -> MAP_ALL_POSSIBLE_PATHS_BETWEEN_TWO_NODES : To hold All Possible Paths between two nodes
	Map -> GRAPH_MAP : Given Graph is first converted into Map Structure with Key as Node names and Value as list of Edge connected to that Node   

###Algorithm Steps 
	
