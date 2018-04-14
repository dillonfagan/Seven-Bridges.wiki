## Introduction
When first launching 7 Bridges, the user is greeted with a blank canvas (where the graph will be drawn), a toolbar at the top (the main toolbar), and a toolbar at the bottom (the properties toolbar).

## Main Toolbar
From the main toolbar, one can gain access to all of the functions of the graph.

**Clear Button** - Located on the left side of the main toolbar, the Clear button, when tapped, will prompt the user whether they are sure they would like to clear the graph. Choosing "Clear" will remove all existing nodes and edges from the graph's canvas.

**Select Button** - Tapping the Select button will put the app into "Select Mode." Tapping on a node in the canvas will now select that node. Options will be displayed in the properties toolbar, such as the ability to delete all selected nodes (trashcan icon). Selecting two nodes on opposite ends of an edge will select that edge and display options for removing it as well as changing its weight in the properties toolbar.

**Nodes Button** - Tapping the Nodes button will put the app into "Nodes Mode," meaning tapping on the canvas will add a new node to the graph where it was touched.

**Edges Button** - Tapping the Edges button will put the app into "Edges Mode." In Edges mode, tapping two nodes will add a new edge between them. Whether it is directed or undirected depends on the directed edges toggle in the Actions Menu.

## Properties Toolbar
The contents of the properties toolbar change to match what is selected in the graph.

**Edge Weight Controller** - When an edge is selected (which is when only its two end nodes are selected), the Edge Weight Controller will appear on the left of the properties toolbar. It consists of a decrement button (-), a weight indicator, and an increment button (+). Tapping + or - will increment or decrement the weight of the selected edge.

**Delete Button (Trash Icon)** - The Delete button can be found on the right side of the properties toolbar and is enabled whenever at least one node is selected. Tapping on it will delete all selected nodes from the graph and the edges attached to the selected nodes.