This function is used when sometimes each node needs to be converted by its best match if there are multiple names per node. This function uses the ```match_table``` constructed earlier to convert genes to either Symbol or Entrez format only.

---
  #### Function Call:
  **```convert_custom_namelist(```**_```names, field, match_table```_**```)```**

  #### Parameters:  
   * **names** (required, _list_): A list of names that one node may have.
   * **field** (required, _str_): Filed of interest. There are two options: ```"symbol"``` and ```"entrez"```.
   * **match_table** (required, _pandas.DataFrame_): DataFrame that matches gene to its corresponding name in Symbol or EntrezID.

  #### Returns:
   * **converted_namelist** (_list_): The edge list in which gene names are converted based on the input ```match_table```.
