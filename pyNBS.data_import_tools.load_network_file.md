This function loads network from a file as unweighted network. If a weighted network is provided, it will only read edges as first two columns, all other columns will be ignored. The file format for the network can be found on [this page][network_file_fmt]. The resulting network constructed by this function will be used throughout the pyNBS algorithm.

---
  #### Function Call:
  **```load_network_file(```**_```network_file_path, delimiter='\t', degree_shuffle=False, label_shuffle=False, verbose=True```_**```)```**

  #### Parameters:  
   * **network_file_path** (required, _str_): Path to molecular network file. File must be table where each line is a gene interaction separated by a common delimiter and the first 2 columns represent interacting proteins. See [this page](https://github.com/huangger/pyNBS/wiki/Molecular-Network-File-Format) for additional details on network file format.  
   * **delimiter** (optional, _str_, _default='\t'_): Delimiter used in the [network file][network_file_fmt] between columns.
   * **degree_shuffle**(optional, _bool_, _default=False_): Determination of whether or not to shuffle the network edges (while preserving node degree) when loading network. This will change the network output of the function to the shuffled network.
   * **label_shuffle** (optional, _bool_, _default=False_): Determination of whether or not to shuffle the network node labels (while preserving network topology) when loading network. This will change the network output of the function to the shuffled network.
   * **verbose** (optional, _bool_, default=False): Verbosity flag for reporting on function progress.

  #### Returns:
   * **network** (_Networkx.Graph_):  Networkx object loaded from network file.

[network_file_fmt]: https://github.com/huangger/pyNBS/wiki/Molecular-Network-File-Format