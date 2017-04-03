There is a command line interface to Dover. It does not provide as much visual feedback as the GUI, but still allows most functionality to be performed.

It is strongly recommended that you allow the JVM to have access more RAM when running Dover, for example `java -Xmx14g -jar dover.jar`. Choose an amount that is relevant for your system. This parameter is not shown in the following examples.

There are various main tasks:
* Exact Subgraph Isomorphism
* Approximate Subgraph Isomorphism
* Exact Motif Finding
* Approximate Motif Finding
* Convert from Adjacency List to Dover

It is also possible to view a help page: `java -jar dover.jar -h`.
Specifying no parameters will instead load the GUI. This is a useful way to load the GUI with specific JVM options.

## Exact Subgraph Isomorphism

To run the exact subgraph isomorphism algorithm, use the following parameters:
```
-s <arg>   Indicates that exact subgraph isomorphism is desired. Specifies the location of the target graph.

-p <arg>   Specifies the location of the pattern graph.
```
For example `java -jar dover.jar -s targetgraph -p patterngraph`

## Approximate Subgraph Isomorphism

To run the approximate subgraph isomorphism algorithm, use the following parameters:
```
-S <arg>               Indicates that approximate subgraph isomorphism is desired. Specifies the location of the target graph.

-p <arg>               Specifies the location of the pattern graph.

-n <arg>               Specifies the number of nodes in the enumerated subgraphs.
                       A larger number will potentially allow more matches, but increases the runtime.

--subspernode <arg>    Specifies the number of subgraphs enumerated per node.
                       This will define the number of subgraphs tested based on the number of nodes in the target graph.
```
For example `java -jar dover.jar -S targetgraph -p patterngraph -n 5 --subspernode 5`

## Exact Motif Finding

To run the exact motif finder, use the following parameters:
```
-m <arg>           Indicates that exact motif finding is required. Specifies the location of the target graph.

--minsize <arg>    Specifies the minimum size of motifs to be found.

--maxsize <arg>    Specifies the maximum size of motifs to be found.

--saveall          Optional. Specifies is every example of a motif is to be found.
                   Warning: This can take considerable time and disk space.
```
For example `java -jar dover.jar -m targetgraph --minsize 4 --maxsize 5` or `java -jar dover.jar -m targetgraph --minsize 4 --maxsize 5 --saveall`

## Approximate Motif Finding

To run the approximate motif finder, use the following parameters:
```
-M <arg>               Indicates that approximate motif finding is required. Specifies the location of the target graph.

--minsize <arg>        Specifies the minimum size of motifs to be found.

--maxsize <arg>        Specifies the maximum size of motifs to be found.

--subspernode <arg>    Specifies the number of subgraphs enumerated per node.
                       This will define the number of subgraphs tested based on the number of nodes in the target graph.

--attempts <arg>       Specifies the number of attempts to enumerate a subgraph.
                       20 is normally sensible for subgraphs of size < 8.

--clusters <arg>       Specifies the number of clusters to group motifs into.

--iterations <arg>     Specifies the number of iterations to run kMedoids for.
                       Increasing this number will increase the runtime.
```

For example `java -jar dover.jar -M targetgraph --minsize 4 --maxsize 5 --subspernode 5 --attempts 20 --clusters 5 --iterations 2`

## Convert from Adjacency List to Dover

To run the converter, use the following parameters:
```
-c <arg>    Indicates that the converter is to be run. Specifies the location of the adjacency list.

-n <arg>    Specifies the number of nodes in the graph.

-e <arg>    Specified the number of edges in the graph

-d          Optional. Indicates if the graph is directed.
```

For example `java -jar dover.jar -c adjlist.adj -n 30 -e 40`
