**Graph_Algo class**-
_public void init(graph g)_ - init a Graph_algo from a graph

_public void init(String file_name)_ - load a graph from a file using implemention Serializable

_public void save(String file_name)_ - save graph to a file

_public boolean isConnected()_ - check if the graph is strong connect

_public double shortestPathDist(int src, int dest)_- return the short distance from src to dest as double

_public List<node_data> shortestPath(int src, int dest)_ - return a list of node_data that is the shortest way from src to dest

_public List<node_data> TSP(List<Integer> targets)_ - return the short path that include every node in the input list 'targets'

public graph copy() - copy this graph algo

***



