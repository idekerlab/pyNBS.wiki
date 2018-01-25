This is a helper function performs a degree-preserved shuffling of the given network. The degree of all nodes will be preserved, but nodes will be randomly connected to other nodes in the network. This function can be called from [**```load_network_file```**](https://github.com/huangger/pyNBS/wiki/pyNBS.data_import_tools.load_network_file).

---
  #### Function Call:
  **```degree_shuffNet(```**_```network, verbose=False```_**```)```**

  #### Parameters:  
   * **network** (required, _Networkx.Graph_): Networkx object loaded from network file.
   * **verbose** (optional, _bool_, default=False): Verbosity flag for reporting on function progress.
  #### Returns:
   * **shuff_net** (_Networkx.Graph_):  Shuffled network by preserving node-degree.


