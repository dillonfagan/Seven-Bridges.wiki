## AppDelegate
No additional functionality was added to this `UIResponder` whose only function is to launch the app.

## ViewController
`ViewController` serves as the main view controller for 7 Bridges, containing a `Graph` and two `UIToolbar`s, one at the top (the main toolbar) and one at the bottom (the properties toolbar).

As is standard in MVC, the `ViewController` class is tasked with handling user interactions such as button presses and executing the corresponding methods in the `Graph` class.

### Main Toolbar
The main toolbar contains buttons for clearing the `Graph` and choosing three of its modes: `select`, `nodes`, and `edges`. The final button in the toolbar opens the actions menu.

### Properties Toolbar
The properties toolbar is configured contextually, depending on which objects are selected. When no objects in the `Graph` are selected, the toolbar remains blank and all of its buttons are disabled. When a `Node` is selected, the "trash" button becomes enabled and tapping on it will delete all selected `Node`s. When two adjacent `Node`s are selected, `Edge` properties become visible in the toolbar, including the ability to remove the `Edge` between the `Node`s or to change its weight.

## ActionsController
`ActionsController` is a `UITableViewController` which controls the options available in the actions menu, which can be launched from the main toolbar in `ViewController`.

It is from the actions menu that various options and algorithms within the `Graph` can be accessed. Once an action is selected, a reference to the `Graph` inside the `ActionsController` is used to call the corresponding method.

## Graph
A `UIScrollView` that contains `Node`s and `Edge`s and is responsible for containing the graph/network algorithms.

The behavior of the `Graph` is altered via its `mode` property. Behaviors include node selection, node creation, edge creation, and view-only.

## Node
A `UIView` depicting a graph node and containing relevant data, such as `Edges` and a `UILabel`.

When added to a `Graph`, a `Node` will automatically be assigned a color from a five-color cycle. However, the color of a `Node` can easily be assigned manually.

## Edge
A `UIView` depecting a graph edge. An `Edge` is drawn between two adjacent `Node`s, which are referenced by its `startNode` and `endNode` properties.

An `Edge` automatically takes on the color of its `startNode` when the Graph it is a member of is set to show directed edges. Otherwise, it is grey. When an `Edge` draws itself, it checks its reference to the `Graph` to see whether `isDirected` is `true` or `false`.

## Path
The `Path` class is used to represent a path in the `Graph`, consisting of both `Nodes` and `Edge`s, which are separated into their respective `Array`s.

When adding a `Node` to a `Path`, the corresponding `Edge` between a given pair of `Node`s will automatically be added to the `Path` as well. Adding an `Edge` to the `Path` will also add its two `Node`s, but this behavior can be disabled.

`Path`s also have a helpful `outline` method which will highlight its `Node`s and `Edge`s sequentially or all at once, depending on the parameters supplied. The `outline` method is run asynchronously in the main thread.

## Announcement
The `Announcement` class simply serves as a more convenient way of evoking a modal dialogue. It currently supports general notifications and prompts.

## UILabel+Extension
`UILabel` has been extended to include a handy method for updating its text with a fading transition.