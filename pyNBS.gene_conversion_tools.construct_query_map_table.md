This function construct matched queries maps. Note that some genes will be matched in duplicates due to alias mapping, but generally the highest scoring matches will be correct. Therefore duplicate mappings are removed to create 1-to-1 mappings for query to genes.

---
  #### Function Call:
  **```construct_query_map_table(```**_```query_result, query_genes, display_unmatched_queries=False```_**```)```**

  #### Parameters:  
   * **query_result** (required, _list_): Query result obtained from ```MyGene.Info```.
   * **query_genes** (required, _list_): Genes of interest that needs to be mapped to symbol or entrez.
   * **display_unmatched_queries** (optional, _bool_, _default=False_): Determine whether or not to display unmatched queries. 

  #### Returns:
   * **match_table_trim** (_pandas.DataFrame_): Query maps for symbol and entrez.
   * **query_to_symbol** (_dict_): Query map dictionaries for symbol.
   * **query_to_entrez** (_dict_): Query map dictionaries for entrez.
