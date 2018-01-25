This is a helper function performs a label shuffling of the given network. The network topology will remain exactly the same as the network to be loaded, but the labels assigned to each node will be randomly shuffled across the entire network. This function can be called from [**```load_network_file```**](https://github.com/huangger/pyNBS/wiki/pyNBS.data_import_tools.load_network_file).

---
  #### Function Call:
  **```label_shuffNet(```**_```network, verbose=False```_**```)```**

  #### Parameters:  
   * **network** (required, _Networkx.Graph_): Networkx object loaded from network file.
   * **verbose** (optional, _bool_, default=False): Verbosity flag for reporting on function progress.
  #### Returns:
   * **shuff_net** (_Networkx.Graph_):  Shuffled network by permuting network node labels.


