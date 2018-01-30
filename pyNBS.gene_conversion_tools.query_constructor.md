This function construct string for bach query to MyGene.Info v3.0.0 API. 

---
  #### Function Call:
  **```query_constructor(```**_```gene_list, exclude_prefixes=None, print_invalid_genes=False```_**```)```**

  #### Parameters:  
   * **gene_list** (required, _list_): A list of gene names of query.
   * **exclude_prefixes** (optional, _str_, _default=None_): Prefix that is not desired in the gene name. 
   * **print_invalid_genes** (optional, _bool_, _default=False_): Verbosity flag on whether or not to print invalid genes. 
  #### Returns:
   * **query_string** (_str_): A string query of valid gene names as input for MyGene.Info. 
   * **valid_query_genes** (_list_): List of valid query gene names.
   * **invalid_query_genes** (_list_): List of invalid query gene names.
