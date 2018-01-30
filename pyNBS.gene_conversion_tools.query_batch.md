Function for posting batch query to MyGene.info v3.0.0 API. Note that MyGene.Info allows up to 1000 query genes for each query. If the query string provided contains more than 1000 genes, this function will break it up into multiple queries and return the combined results. 

---
  #### Function Call:
  **```query_batch(```**_```query_string, tax_id='9606', scopes="symbol, entrezgene, alias, uniprot", fields="symbol, entrezgene"```_**```)```**

  #### Parameters:  
   * **query_string** (required, _str_): A query contains all genes of interested to be sent to MyGene.Info. 
   * **tax_id** (optional, _str_, _default='9606'_): Taxonomy id of the species of the provided gene. The default value ```9606``` is the taxonomy id of human. See [```MyGene.Info Gene annotation data Page```](http://docs.mygene.info/en/latest/doc/data.html#) for more information. 
   * **scopes** (optional, _str_, _default="symbol, entrezgene, alias, uniprot"_): Gene name space to convert from. Alias often returns more genes than needed, the function returns only highest scoring genes. See [```MyGene.Info Gene annotation data Page```](http://docs.mygene.info/en/latest/doc/data.html#) for more information. 
   * **fields** (optional, _str_, _default="symbol, entrezgene"_): Gene name spaces to convert to. See [```MyGene.Info Gene annotation data Page```](http://docs.mygene.info/en/latest/doc/data.html#) for more information. 

  #### Returns:
   * **json** (_list_): Query result.

