This function writes the given edge list to file. 

---
  #### Function Call:
  **```write_edgelist(```**_```edgelist, output_file, delimiter='\t', binary=True```_**```)```**

  #### Parameters:  
   * **edgelist** (required, _list_): Edge list of interest that will be saved to the provided output file directory.
   * **output_file** (required, _str_): A string containing the directory path of which to save the edge list.
   * **delimiter** (optional, _str_, _default='\t'_): Delimiter will be used in the edge list file between columns.
   * **binary** (optional, _bool_, _default=True_): Determine whether or not to save the edge list as binary. 
  #### Returns:
   * **None** : This function saves the input edge list to the given output file directory. 

