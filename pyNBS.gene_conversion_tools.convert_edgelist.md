This function converts gene names in a given edge list to genes names in a different field based on the given gene map. For weighted edge lists, the third column can be used to store weights of edges if the input edgelist is weighted.

---
  #### Function Call:
  **```convert_edgelist(```**_```query_edgelist, gene_map, weighted=False```_**```)```**

  #### Parameters:  
   * **query_edgelist** (required, _list_): An edge list of interest.
   * **gene_map** (required, _dict_): Mapping of gene names constructed by [```construct_query_map_table```](https://github.com/huangger/pyNBS/wiki/pyNBS.gene_conversion_tools.construct_query_map_table).
   * **weighted** (optional, _bool_, _default=False_): Determine whether or not keep the weights of the input edge list. Note that this flag should only be set true if the input edge list is weighted. 

  #### Returns:
   * **converted_edgelist** (_list_): The edge list in which gene names are converted based on [```construct_query_map_table```](https://github.com/huangger/pyNBS/wiki/pyNBS.gene_conversion_tools.construct_query_map_table).

