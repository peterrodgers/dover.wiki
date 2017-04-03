There is a GUI to Dover. It provides more visual feedback and progress to the user than the command line

It is strongly recommended that you allow the JVM to have access more RAM when running Dover, for example `java -Xmx14g -jar dover.jar`. Choose an amount that is relevant for your system. 

There are various main tasks:
* Exact Subgraph Isomorphism
* Approximate Subgraph Isomorphism
* Exact Motif Finding
* Approximate Motif Finding
* Convert from Adjacency List to Dover

If no parameters are passed through the command line, the GUI opens. This is a useful way to load the GUI with specific JVM options. It is possible to load the GUI by running ``dover.jar`` (by double clicking, for example).

## Selecting a Target Graph
Select a target graph by clicking **`Open File`** in the target graph panel. This will allow a directory to be selected contain the various buffers and ``.info`` file. This graph can be cleared by clicking **`Clear Selection`**.

It is possible to **`Create`** and **`Edit`** a target graph. Editing a graph is inadvisable if the graph contains more than around 100 nodes. Creating and editing a graph uses the Graph Editor.

![Exact Subgraph Isomorphism](images/exactSubgraph.png)

## Graph Editor

The graph editor allows the modification or creation of graphs. Double click to create a node, and right-click and drag to create an edge between nodes. Double left clicking on a node or edge will display an editor box - this can be used to specify a label of a node or edge, along with an age. It is also possible to change the type of an edge to ``timeEdge`` if you wish to perform analysis on behaviour graphs.

Under the **`File`** menu, there is an option to save this graph, as well as two variations of a spring embedder to automatically draw the graph (one is animated, the other is not). This layout method aims to display the various time slices (if relevant) in a sensible manner.

![Graph Editor](images/editor.png)

![Node Editor](images/editNode.png)

![Edge Editor](images/editEdge.png)

## Exact Subgraph Isomorphism

To run the exact subgraph isomorphism algorithm, navigate to the **`Exact Subgraph`** tab.
Here, use the **`Open File`** button to select a pattern graph. As with the target graph, it is possible to **`Create`** or **`Edit`** a pattern graph.

Once complete, click **`Find subgraphs`** and the algorithm will run. When complete, a message will be displayed to the user.

![Exact Subgraph Isomorphism](images/exactSubgraph.png)

## Approximate Subgraph Isomorphism

To run the approximate subgraph isomorphism algorithm, navigate to the **`Approx Subgraph`** tab.
Here, use the **`Open File`** button to select a pattern graph. As with the target graph, it is possible to **`Create`** or **`Edit`** a pattern graph.

There are a number of tuning parameters for this algorithm.

The **`Number of Nodes in Subgraphs`** parameter specifies the number of nodes in the enumerated subgraphs. A larger number will potentially allow more matches, but increases the runtime. This must be a positive integer.

The **`Number of Subgraphs per Nodes`** parameter specifies the number of subgraphs enumerated per node. This will define the number of subgraphs tested based on the number of nodes in the target graph.

Once complete, click **`Find subgraphs`** and the algorithm will run. When complete, a message will be displayed to the user.

![Approximate Subgraph Isomorphism](images/approxSubgraph.png)

## Exact Motif Finding

To run the exact motif finder algorithm, navigate to the **`Exact Motif`** tab.

There are a number of tuning parameters for this algorithm. The **`Min Size`** and **`Max Size`** parameters specify the sizes of the motifs to find - these numbers are inclusive. The **`Save all motifs`** options allows the user to save every example of the found motifs. Beware that this adds considerable time to the running of the algorithm (especially when not using an SSD) and can occupy large amounts of disk space.

It is also possible to specify a particular reference set to use in comparison the the target graph. This can be set using the **`Open File`** button, and is optional. If the user does not specify a reference set, the target graph will be rewired several times to use instead.

Finally, when all parameters have been set, the **`Find Motifs`** button will run the algorithm. This process can take a considerable amount of time, so two progress bars provide updates to the user. Once complete, a message will be displayed and (if supported) a web browser will be opened displaying the results.

![Exact Motif Finder](images/exactMotif.png)

## Approximate Motif Finding

To run the approximate motif finder algorithm, navigate to the **`Approx Motif`** tab.

There are a number of tuning parameters for this algorithm. The **`Min Size`** and **`Max Size`** parameters specify the sizes of the motifs to find - these numbers are inclusive.

The **`Clusters`** parameter specifies how many groups the found motifs will be assigned to. The more groups, the increased likelihood that wildly differing graphs will be stored separately. However, a number of these groups may be empty. The **`Iterations`** parameter specifies the number of times the reassignment of motifs will be completed. It is advisable to use a number greater than 1, but each increasing the number of iterations will increase the runtime of the algorithm.

The **`Number of Subgraphs per Nodes`** parameter specifies the number of subgraphs enumerated per node. This will define the number of subgraphs tested based on the number of nodes in the target graph. The **`Attempts to find subgraphs`** parameter has a default value of 20. This determines how many attempts will be run to enumerate a particular subgraph. If the number of subgraphs enumerated is considerably less than `Number of Subgraphs per Nodes  * Number of Nodes`, then increasing this number may be of value.

Finally, when all parameters have been set, the **`Find Motifs`** button will run the algorithm. Once complete, a message will be displayed and (if supported) a web browser will be opened displaying the results.

![Approximate Motif Finder](images/approxMotif.png)

## Convert from Adjacency List to Dover

It is also possible to convert a graph from an adjacency list to the Dover format.

Here, use the **`Open File`** button to select an adjacency list. The **`Number of Nodes`** and **`Number of Edges`** parameters specify the number of nodes and edge in the adjacency list, while selecting **`Undirected`** or **`Directed`** specifies if the graph has directed or undirected edges.

Finally, when all parameters have been set, the **`Convert`** button will build the graph in Dover format.

![Convert](images/convert.png)

## Random Graph

The GUI allows the creation of a random graph. This can be useful when testing the system.

Use the **`Open File`** button to select a location to save the graph. The **`Number of Nodes`** and **`Number of Edges`** parameters specify the number of nodes and edge in the new graph. Checking the **`Simple Graph`** parameter will not create any parallel edges in the graph, while checking **`Directed`** will create directed edges.

Finally, when all parameters have been set, the **`Create Random Graph`** button will build the random graph.

![Random](images/random.png)