**DGraph class**- _public DGraph(DGraph g)-_copy constractor

_public node_data getNode(int key)_-return the node_data by key
 
_edge_data getEdge(int src, int dest)_-return the edge_data 

_public void addNode(node_data n)_ - add a node to the graph

_public void connect(int src, int dest, double w)_ -connect between two dots

_public Collection<node_data> getV()_ -return the collection of the node data

_public Collection<edge_data> getE(int node_id)_ - return all the edge of this node data

_public node_data removeNode(int key)_ -remove node by key

_public edge_data removeEdge(int src, int dest)_ -remove edge

_public int nodeSize()_-return the size of the nodes

_public int edgeSize()_- return the size of the edge


***

**class nodeData**

        private HashMap<Integer, edge_data> _edges;- all the edge contain this node

	private int _tag, _key;

	private String _info;

	private double _weight;

	private Point3D _location;

***
**edgeData**

        private nodeData Src;

	private nodeData Dest;

	private double Weight;

	private String Info;

	private int Tag;
