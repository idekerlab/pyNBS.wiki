This function filters edgelist to remove all genes that contains invalid query names. Note that this function is only required when there are invalid genes found by [```query_constructor```](https://github.com/huangger/pyNBS/wiki/pyNBS.gene_conversion_tools.query_constructor)

---
  #### Function Call:
  **```filter_query_edgelist(```**_```query_edgelist, invalid_genes```_**```)```**

  #### Parameters:  
   * **query_edgelist** (required, _list_): An edgelist of interest that may contains invalid genes. 
   * **invalid_genes** (required, _list_): A list of invalid query genes found by [```query_constructor```](https://github.com/huangger/pyNBS/wiki/pyNBS.gene_conversion_tools.query_constructor). 

  #### Returns:
   * **edgelist_filt** (_list_): Edgelist that does not contain invalid genes.

