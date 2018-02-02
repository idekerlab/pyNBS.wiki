This function filters the converted edge list by removing nodes that that has no matching names in the interested field. This function also optionally removes self-edges in the edge list. 

---
  #### Function Call:
  **```filter_converted_edgelist(```**_```edgelist, remove_self_edges=True, weighted=False```_**```)```**

  #### Parameters:  
   * **edgelist** (required, _list_): An edge list of interest.
   * **remove_self_edges** (optional, _bool_, _default=True_): Determine whether or not to remove self-edges in the given edge list. 
   * **weighted** (optional, _bool_, _default=False_): Indicates whether or not the input edge list is weighted.

  #### Returns:
   * **edgelist_filt3** (_list_): The filtered edge list.

