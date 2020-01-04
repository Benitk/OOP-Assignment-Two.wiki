#### our GUI built by inherits [Jframe](https://docs.oracle.com/javase/7/docs/api/javax/swing/JFrame.html) class and works like a window with components.
-----
#### To run the GUI you must create a new object of the Graph_GUI class, you can initialize a new object of our Gui by creating new Empty Gui or by passing an object of Graph_Algo.
#### `Graph_GUI gui = new Graph_GUI(); Graph_GUI gui = new Graph_GUI(graph_algo);`
----
#### You can see our gui Options in the img below. 
## Note that for it to work well you must click on Show Graph first, that is a known [issue](https://github.com/Benitk/OOP-Assignment-Two/issues/1#issue-545296967)
<a href="https://ibb.co/5GzpDCB"><img src="https://i.ibb.co/bQywhYz/Gui.png" alt="Gui" border="0"></a>
----
#### after clicking on Show Graph another window will open with the graph(could be an empty one), we are using stdDraw to drawing the graph example below.
<a href="https://ibb.co/x39czYF"><img src="https://i.ibb.co/jH0x3zJ/GUI-with-graph.png" alt="GUI-with-graph" border="0"></a>
----
#### most of the option will open a popup message that will ask for input with special format please read carefully, for every good or bad input a result will show in the console and the draw will update as well, example below.
<a href="https://ibb.co/mbkPFbq"><img src="https://i.ibb.co/TY6NqY8/format.png" alt="format" border="0"></a>
----
#### connect node 7 to 2 and gave it edge weight of 5 
<a href="https://ibb.co/6FVHC6B"><img src="https://i.ibb.co/Pg3cHBQ/connect.png" alt="connect" border="0"></a>
----
#### when using Tsp and shortest Path you can see the result on the graph - that path will change to orange
<a href="https://ibb.co/nmrHTFD"><img src="https://i.ibb.co/g9y5GxD/using-algorithm.png" alt="using-algorithm" border="0"></a>
---
#### you can save your graph as a img by clicking save on the StdDraw(drawing) windo, and you can save your graph as a file and load it anytime you wish by clicking on the Gui windo.
<a href="https://ibb.co/SddbZr2"><img src="https://i.ibb.co/611zqB2/save.png" alt="save" border="0"></a>
