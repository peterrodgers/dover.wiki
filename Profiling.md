_This is for internal use for creating profiling data_

## Collecting Data from ARG

The data can be downloaded from [here](http://mivia.unisa.it/database/graphsdb.zip). Lots of ZIPs inside each other. Only use the ones starting with `S2`, `S4` or `S6`. These are all undirected - my converter can only handle undirected graphs. There is [documentation available](http://mivia.unisa.it/datasets/graph-database/arg-database/documentation/).

To convert to a FastGraph, use the `ArgParser` class. Simply change the filename on Line 46 to be the correct one. Comment Line 51 if you do not wish the graph to be displayed on screen. Results are saved in the `profiling` folder.

## How to profile

There are a number of methods to profile.

### FanMod
FanMod can be downloaded from [their website](http://theinf1.informatik.uni-jena.de/motifs/). There is a link to the Windows zipped exe further down the page.

This requires files to be in adjacency list format. There is a converter to do that in Dover - `AdjacencyListCreator`. Simply change the name of the input graph (and the location of the output if required) in Lines 26-29 and run. The file will be saved in a format that FanMod will accept.

### Nauty
TBD

### Dover

Dover contains a `Profiler` class.

This requires a number of changes depending on what is being profiled. Lines 38-40 require the locations of the target and pattern graphs (if any) and the name of the current profiling. Failing to change this will overwrite previous results.

There are several blocks of code which run the various profiles. Uncomment these blocks as needed and alter any parameters as needed. These should be indicated with `TODO` comments. All other code should be left.

When run, this will generate an CSV file containing the profiling results. Some columns may be empty or irrelevant depending on the method being run (e.g. pattern graph size when finding motifs).
