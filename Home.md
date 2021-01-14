Welcome to Ex3 Project – weighted & directed Graph in Python wiki!


Package src:

This package contains 5 Classes that give us the tools to build the weighted & directed Graph.

Class NodeData -

This class represents the vertex on the graph. Each node has his information which help us to build algorithms on the graph. each node also has his unique key (2 nodes can not have the same key). each node has A dictionary which contains all his neighbors. a neighbor is a node that connected to another node with an edge between them.

IN_EDGES dictionary of NodeData represent the edges that are pointing to the node we are looking in to.

OUt_EDGES dictionary of the same NodeData will represent the edges that the node we are looking into pointing at

 NodeData included an inner class called EdgeData - 

*This class represents the edges on the graph. edge can connect only from one node to another. each edge has a personal information such as: weight,info , tag. each edge has a direction , means that one connected node is the source of the edge and the other one is the destenation of the edge. V1>>>V2

Class DiGraph - implements GraphInterface.

This class represents the graph which have vertex and edges. The graph is using 1 dictionary Data Structure that represents the nodes and called graph_nodes.

This class offers functions to get information about the graph such as:

v_size(self) -> int - how many nodes in the graph.
e_size(self) -> int - how many edged in the graph, getEdge()
get_all_v(self) -> dict - return a collection representing all the nodes in the graph
all_in_edges_of_node(self, id1: int) -> dict - return a collection of all the nodes connected to a specific node.
all_out_edges_of_node(self, id1: int) -> dict - return a collection of all the nodes connected from a specific node.
get_mc(self) -> int - Count the changes on this graph.
add_edge(self, id1: int, id2: int, weight: float) -> bool - Adds an edge to the graph.
add_node(self, node_id: int, pos: tuple = None) -> bool - Adds a node to the graph.
remove_node(self, node_id: int) -> bool - Removes a node from the graph.
remove_edge(self, node_id1: int, node_id2: int) -> bool -  Removes an edge from the graph.


Class GraphAlgo - GraphAlgoInterface.

This class represents the graph and the algorithms. This class offers us functions such as:
get_graph(self) -> GraphInterface - Returns the directed graph on which the algorithm works on.
load_from_json(self, file_name: str) -> bool - Loads a graph from a json file  to this graph.
save_to_json(self, file_name: str) -> bool - Saves the graph in JSON format to a file.
shortest_path(self, id1: int, id2: int) -> (float, list) - Returns the shortest path from node id1 to node id2 using Dijkstra's Algorithm.
transpose(self) - transpose a graph.
BFS(self, node, graph, final) - implement breath-first search.
connected_component(self, id1: int) -> list - Finds the Strongly Connected Component(SCC) that node id1 is a part of.
connected_components(self) -> List[list] -  Finds all the Strongly Connected Component(SCC) in the graph.
plot_graph(self) -> None - Plots the graph.


info:
connected_components(self) -> List[list] - Use BFS - [Breath-First-Search Algorithm].
connected_component(self, id1: int) -> list - Use BFS - [Breath-First-Search Algorithm].
shortest_path(self, id1: int, id2: int) -> (float, list) - Use Dijkstra's Algorithm.

Explanation: each Vertex receive a Value that represent the number of Vertices from the Source Vertex. The Graph is Directional, so we will Apply BFS on Graph and also on Graph^T - Opposite Directions. The Graph isConnected if and only if Graph^T (Transpose) isConnected.

Class comp - 

This Class represents a comperession against NetworkX such as:

file_names2array(self) - gets all the files in one list.
read_json_file(self, file_name) - loads a graph using NetworkX.
check0() - times the load method implemented in python.
check1() - times the shortest path method implemented in python.
check2() - times the connected component method implemented in python.
check_connected_algo() - times the connected components method implemented in python.
check3() - times the load method implemented in Networkx.
check4() - times the shortest path method implemented in Networkx.
check5() - times the connected components method implemented in Networkx.


Package tests :

This Package represents A couple of tests used for testing DiGraph class and GraphAlgo class.

Correctness test - on the same test files:
Here are th resaults:

Graphs_With_Random_Position:

![Table](https://user-images.githubusercontent.com/66211258/104649303-31d85180-56bd-11eb-9766-80a60cca1713.png)
![Graphs_With_Random_Position](https://user-images.githubusercontent.com/66211258/104649099-d60dc880-56bc-11eb-81db-23e91b39dff2.png)


Graphs_On_A_Circle:

![Graphs_On_A_Circle](https://user-images.githubusercontent.com/66211258/104649482-7a900a80-56bd-11eb-8c77-0aa5cfd43288.png)


Graphs_Without_Position:

![Graphs_Without_Position](https://user-images.githubusercontent.com/66211258/104649440-664c0d80-56bd-11eb-9a8f-5e05f0f54c71.png)





😎 Enjoy!