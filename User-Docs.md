## Introduction
When first launching 7 Bridges, the user is greeted with a blank canvas (where the graph will be drawn), a toolbar at the top (the Main Toolbar), and a toolbar at the bottom (the Properties Toolbar).

![](https://github.com/dillonfagan/Seven-Bridges/blob/master/Screenshots/Canvas.png)

### Screen Rotation
If you are using 7 Bridges on an iPad, screen rotation (except upside down) is supported. Just turn your iPad to rotate the orientation. Just keep in mind that nodes and edges already in the graph will not reorient to fit the changed size of the canvas. Some objects may go off screen.

## Main Toolbar
From the Main Toolbar, one can gain access to all of the functions of the graph.

![](https://github.com/dillonfagan/Seven-Bridges/blob/master/Screenshots/Main%20Toolbar.png)

**Clear Button** - Located on the left side of the Main Toolbar, the Clear Button, when tapped, will prompt the user whether they are sure they would like to clear the graph. Choosing "Clear" will remove all existing nodes and edges from the graph's canvas.

**Select Button** - Tapping the Select Button will put the app into "Select Mode." Tapping on a node in the canvas will now select that node. Options will be displayed in the Properties Toolbar, such as the ability to delete all selected nodes. Selecting two nodes on opposite ends of an edge will select that edge and display options for removing it as well as changing its weight in the Properties Toolbar.

**Nodes Button** - Tapping the Nodes Button will put the app into "Nodes Mode," meaning tapping on the canvas will add a new node to the graph where it was touched.

**Edges Button** - Tapping the Edges Button will put the app into "Edges Mode." In Edges mode, tapping two nodes will add a new edge between them. Whether it is directed or undirected depends on the directed edges toggle in the Actions Menu.

**Actions Button** - Tapping the Actions Button will open the Actions Menu. On an iPad, the Actions Menu will appear in a popover. On an iPhone, it will open in a new fullscreen view.

## Properties Toolbar
The contents of the Properties Toolbar change to match what is selected in the graph.

![](https://github.com/dillonfagan/Seven-Bridges/blob/master/Screenshots/Selected%20Edge.png)

**Edge Weight Controller** - When an edge is selected (which is when only its two end nodes are selected), the Edge Weight Controller will appear on the left of the Properties Toolbar. It consists of a decrement button (-), a weight indicator, and an increment button (+). Tapping + or - will increment or decrement the weight of the selected edge.

**Remove Edge Button** - The Remove Edge Button appears in the middle of the Properties Toolbar when an edge is selected. Tapping this button will remove the selected edge from the graph.

**Delete Button (Trash Icon)** - The Delete Button can be found on the right side of the Properties Toolbar and is enabled whenever at least one node is selected. Tapping on it will delete all selected nodes from the graph and the edges attached to the selected nodes.

## Actions Menu
The Actions Menu is where options, algorithms, and graph templates can be accessed.

![](https://github.com/dillonfagan/Seven-Bridges/blob/master/Screenshots/Actions%20Menu.png)

In the Algorithms section of the Actions Menu, the various options may have a number on the right side of cell. This number tells the user how many nodes must be selected in order for the algorithm to run. For example, the shortest path algorithm requires two nodes, since there must be an origin and a destination. If an incorrect number of nodes are selected, the app will notify the user and request they try again.