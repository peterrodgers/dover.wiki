Below are some code examples for modifying the software for a particular use. One may wish to implement a particular Comparator, for example.

## Creating a graph

```java
// define the nodes that will appear in the new graph
LinkedList<NodeStructure> addNodes = new LinkedList<NodeStructure>();
NodeStructure ns0 = new NodeStructure(0,"ns0", 1, (byte)1, (byte)0);
NodeStructure ns1 = new NodeStructure(1,"ns1", 1, (byte)1, (byte)0);
NodeStructure ns2 = new NodeStructure(2,"ns2", 1, (byte)0, (byte)0);
addNodes.add(ns0);
addNodes.add(ns1);
addNodes.add(ns2);
		
// define the edges that will appear in the new graph
// the nodes must be defined first, as the last two params give the node indexes
LinkedList<EdgeStructure> addEdges = new LinkedList<EdgeStructure>();
EdgeStructure es0 = new EdgeStructure(0,"es0", 1, (byte)0, (byte)0, 0, 1);
EdgeStructure es1 = new EdgeStructure(1,"es1", 2, (byte)0, (byte)0, 0, 2);
EdgeStructure es2 = new EdgeStructure(2,"es2", 2, (byte)0, (byte)0, 1, 2);
addEdges.add(es0);
addEdges.add(es1);
addEdges.add(es2);
		
// use a factory to create the new graph
FastGraph g = structureFactory("new graph",(byte)0,addNodes,addEdges,false);

// iterate through all the node, and output the labels of those with type 1
for(int n = 0; n < g.getNumberOfNodes(); n++) {
	if(g.getNodeType(n) == 1) {
		System.out.println(g.getNodeLabel(n));
	}
}

// iterate through all the edges, and output the labels of those with weight 2
for(int e = 0; e < g.getNumberOfEdges(); e++) {
	if(g.getEdgeWeight(e) == 2) {
		System.out.println(g.getEdgeLabel(e));
	}
}
```

The DisplayGraph package is included in the distribution. It allows visualization of small graphs. The limit for comprehensible visualization is around 30 nodes. This command creates a DisplayGraph:
```java
// visualize the graph. This creates a new DisplayGraph and window to show it in
g.displayFastGraph();
```

Graphs can be saved and loaded. The default directory is data/ under the current working directory, although other locations can be specified:
```java
// this will create a new directory if it does not already exist
// It contains the ByteBuffers and information about the graph
g.saveBuffers(null, "test");
		
// This creates a new graph from the saved data
FastGraph loadGraph = FastGraph.loadBuffersGraphFactory(null, "test");
```