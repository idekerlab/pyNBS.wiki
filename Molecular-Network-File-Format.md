The network file is a 2-column text file representing an unweighted network. Each row represents a single edge or gene interaction in the molecular network. pyNBS uses the [```load_network_file```][load_net_doc] to load a network into a [NetworkX Graph](https://networkx.github.io/documentation/stable/reference/classes/graph.html) object that is usable by the pyNBS package. 
  
Notes about the network file:  
 - The default column delimiter is a tab character '\t' but a different delimiter can be defined by the user here or in the parameter file with the "net_filedelim" parameter.
 - The network must not contain duplicate edges (e.g. TP53\tMDM2 is equivalent to MDM2\tTP53)
 - The network must not contain self-edges (e.g. TP53\tTP53)
 - Only the first two columns of a network file are read as edges for the network, all other columns will be ignored.
 - The [**```load_network_file```**](https://github.com/huangger/pyNBS/wiki/pyNBS.data_import_tools.load_network_file) function also includes options to read in edge- or label-shuffled versions of the network, but by default, these options are turned off.
 
An excerpt of the first five rows of the PID network file is given below:  
```
A1BG	A2M
A1BG	AKT1
A1BG	GRB2
A1BG	PIK3CA
A1BG	PIK3R1
```
#### Note
 - If the user has a delimited network edge list file with additional numeric columns that they would like to use as a filter to construct a new network from, the user can use the [`filter_weighted_network`][filter_net_doc] function to construct a new binary network edge list file that is usable by the pyNBS package.
 - All molecular network files used in our examples can be found [here](https://github.com/huangger/pyNBS/tree/master/Examples/Example_Data/Network_Files).

[filter_net_doc]: https://github.com/huangger/pyNBS/wiki/pyNBS.data_import_tools.filter_weighted_network
[load_net_doc]: https://github.com/huangger/pyNBS/wiki/pyNBS.data_import_tools.load_network_file