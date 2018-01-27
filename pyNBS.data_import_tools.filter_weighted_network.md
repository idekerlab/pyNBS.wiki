This function creates a new binary filtered edge list for a [network file][network_file_fmt] that also contains columns with numeric edge attributes. The function can filter the network save only the edges of a network above a specific quantile in the numeric edge attribute column. The result will be a binary network file that can be used in pyNBS filtered by the highest numeric edge attribute values.

  #### Function Call:
  **```filter_weighted_network(```**_```network_file_path, nodeA_col=0, nodeB_col=1, score_col=2, q=0.9, delimiter='\t', verbose=False, save_path=None```_**```)```**

  #### Parameters:
   * **network_file_path** (required, _str_): Path to molecular network file. File must be table where each line is a gene interaction separated by a common delimiter. This file may have 3 or more columns. If the two node columns from this file were extracted only, then the file would look like a valid [pyNBS network file][network_file_fmt].  
   * **save_path** (required, _str_): File path to save where the filtered network edge list. 
   * **nodeA_col** (optional, _int_, _default=0_): The column index (starting at 0) pointing to the one of the 2 node columns for the network.
   * **nodeB_col** (optional, _int_, _default=1_): The other column index that is not ```nodeA_col``` (starting at 0) pointing to the one of the 2 node columns for the network.
   * **score_col** (optional, _int_, _default=2_): The column index (starting at 0) pointing to the numeric column on which to filter the network edges on.
   * **q** (optional, _float_, _default=0.9_): The quantile above which to keep the edges from this network file from. The default 0.9 means to only keep the network edges with a score larger than 90% of all other edge values, or the top 10% of network edges by the value in this column.
   * **delimiter** (optional, _str_, _default='\t'_): Delimiter used in the [network file][network_file_fmt] between columns.
   * **verbose** (optional, _bool_, default=False): Verbosity flag for reporting on function progress.

  #### Returns:
   * **None** 

---
#### Additional notes about this function: 
While this function does not natively return any objects, this helper function should produce a valid [network file][network_file_fmt] at the ```save_path``` location that can then be used in the pyNBS algorithm.

[network_file_fmt]: https://github.com/huangger/pyNBS/wiki/Molecular-Network-File-Format