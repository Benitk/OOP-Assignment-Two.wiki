#### Project source can be downloaded from https://github.com/Benitk/OOP-Assignment-Two.git
---
#### Launch any IDE and import the project, create new class with a main function.
---
#### Each class has additional methods and options(GUI) that you can check in the wiki.
* Data Structure -> nodeData, edgeData, DGraph
* Algorithms -> Graph_Algo 
* Gui -> Graph_GUI
---
#### Main example:
              `
                /*
		 * initialize new graph
		 */
		DGraph dg = new DGraph(); 

		/*
		 * creating new points x,y using Point3D from utils 
		 */
		Point3D p1 = new Point3D(-4.0, 4.0); 
		Point3D p2 = new Point3D(3, 8);
		Point3D p3 = new Point3D(8, 5);
		Point3D p4 = new Point3D(12, 5);

		/*
		 * initialize new nodes getting points as parameter
		 */
		nodeData nd1 = new nodeData(p1); 
		nodeData nd2 = new nodeData(p2);
		nodeData nd3 = new nodeData(p3);
		nodeData nd4 = new nodeData(p4);

		/*
		 * adding those nodes to the graph
		 */
		dg.addNode(nd1); 
		dg.addNode(nd2);
		dg.addNode(nd3);
		dg.addNode(nd4);
		
		/*
		 * creating new edges between those nodes
		 * getting srcNode.key,destNode.key,weight(for edge) as parameter
		 */
		dg.connect(1, 2, 1);
		dg.connect(2, 3, 2);
		dg.connect(1, 3, 0.2);
		dg.connect(3, 4, 0.5);

		/*
		 * initialize new Graph_Algo getting Dgraph - graph as parameter
		 */
		Graph_Algo ga = new Graph_Algo(dg);
		/*
		 * you now able to do algorithms on the graph, for example
		 */
		ga.isConnected();
		
		/*
		 * initialize new GUI getting Graph_Algo as paramter
		 * this line will open the gui windo 
		 */
		Graph_GUI gugu = new Graph_GUI(ga);`