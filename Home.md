##Algorithm: To Find all Possible Paths from Node A to Node B in given Graph 

###Given: 

A weighted Directed graph G with M nodes is maintained in memory by Map (Key as Node and Value as list of edges containing connected nodes with Weight).This algorithm finds all possible paths from Node A to Node B of Graph G

###Data Structure Used:
	Stack -> DEPTH_FIRST_TRAVERSE_STACK : To hold list of nodes of graph by traversing in Depth First Order 
	Stack -> BUILD_PATH_STACK : To hold list of nodes that build path starting from Starting Node to Destination node
	Map -> MAP_ALL_POSSIBLE_PATHS_BETWEEN_TWO_NODES : To hold All Possible Paths between two nodes
	Map -> GRAPH_MAP : Given Graph is first converted into Map Structure with Key as Node names and Value as list of Edge connected to that Node   

###Algorithm Steps 
	
    1.Initialize DEPTH_FIRST_TRAVERSE_STACK by pushing starting node from GRAPH_MAP onto stack
    2.Set STARTING_NODE = Node A, DESTINATION_NODE = Node B
    3.Repeat Step 4 to 7 until DEPTH_FIRST_TRAVERSE_STACK is not Empty
        4.SET CURRENT_NODE = PEEK[TOP_NODE] from DEPTH_FIRST_TRAVERSE_STACK
        5.IF CURRENT_NODE == DESTINATION_NODE Then
             PUSH[CURRENT_NODE] onto BUILD_PATH_STACK
             PUT Path i.e. list of nodes from BUILD_PATH_STACK as Key and Total Weight of path as value into MAP_ALL_POSSIBLE_PATHS_BETWEEN_TWO_NODES  
             POP[CURRENT_NODE] from BUILD_PATH_STACK & DEPTH_FIRST_TRAVERSE_STACK
          ELSE
                6.IF Size of BUILD_PATH_STACK is > 0 And BUILD_PATH_STACK[TOP] ==DEPTH_FIRST_TRAVERSE_STACK[TOP] then: 
                   POP[CURRENT_NODE] from BUILD_PATH_STACK & DEPTH_FIRST_TRAVERSE_STACK
                  ELSE
                     7.IF CURRENT_NODE not Already in DEPTH_FIRST_TRAVERSE_STACK And Count(all the Neighbors of CURRENT_NODE present in GRAPH_MAP) > 0 THEN
                            PUSH[all the Neighbors of CURRENT_NODE from GRAPH_MAP] onto DEPTH_FIRST_TRAVERSE_STACK 
                            PUSH[CURRENT_NODE] onto BUILD_PATH_STACK 
                       ELSE 
                            POP[CURRENT_NODE] from the DEPTH_FIRST_TRAVERSE_STACK
                       [End of Step 7 If-Else ]
                   [End of Step 6 If-Else]
	        [End of Step 5 If-Else]
      [End of Step 3 loop]
    9.Return MAP_ALL_POSSIBLE_PATHS_BETWEEN_TWO_NODES