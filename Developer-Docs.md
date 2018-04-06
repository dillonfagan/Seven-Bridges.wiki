# Classes

## Graph
A `UIScrollView` that contains `Node`s and `Edge`s and is responsible for containing the graph/network algorithms.

The behavior of the `Graph` is altered via its `mode` property. Behaviors include node selection, node creation, edge creation, and view-only.

## Node
A `UIView` depicting a graph node and containing relevant data, such as `Edges` and a `UILabel`.

When added to a `Graph`, a `Node` will automatically be assigned a color from a five-color cycle. However, the color of a `Node` can easily be assigned manually.

## Edge
A `UIView` depecting a graph edge. An `Edge` is drawn between two adjacent `Node`s, which are referenced by its `startNode` and `endNode` properties.

An `Edge` automatically takes on the color of its `startNode` when the Graph it is a member of is set to show directed edges. Otherwise, it is grey.

## Path
The `Path` class is used to represent a path in the `Graph`, consisting of both `Nodes` and `Edge`s, which are separated into their respective `Array`s.

When adding a `Node` to a `Path`, the corresponding `Edge` between a given pair of `Node`s will automatically be added to the `Path` as well. Adding an `Edge` to the `Path` will also add its two `Node`s, but this behavior can be disabled.

`Path`s also have a helpful `outline` method which will highlight its `Node`s and `Edge`s sequentially or all at once, depending on the parameters supplied. The `outline` method is run asynchronously in the main thread.

## Announcement
The `Announcement` class simply serves as a more convenient way of evoking a modal dialogue. It currently supports general notifications and prompts.