This is a helper function that performs a degree normalization on the adjacency matrix of a network. This step is not optional when performing network propagation. The normalized adjacency matrix is calculated as ![eqn1](http://latex.codecogs.com/svg.latex?%24A%5Ctimes%20D%5E%7B-1%7D%24) where D is the diagonalized node degree of the network's binary adjacency matrix. The normalized adjacency matrix can also be thought of as the network adjacency matrix where each element is divided by the column-sum of that element. This produces a non-symmetric degree normalized adjacency matrix for the random walk. However, there is an option is available to calculate a symmetric degree-normalized adjacency matrix defined as ![eqn2](http://latex.codecogs.com/svg.latex?%24D%5E%7B-1%2F2%7D%5Ctimes%20A%5Ctimes%20D%5E%7B-1%2F2%7D%24). This function is called within [```network_propagation```][network_propagation_fxn_doc].

---
  #### Function Call:
  **```normalize_network(```**_```network, symmetric_norm=False```_**```)```**

  #### Parameters:  
   * **network** (required, _Networkx.Graph_): Networkx object loaded from network file.   
   * **symmetric_norm** (optional, _bool_, _default=False_): Parameter for determining whether or not to perform a symmetric degree normalization on the adjacency matrix (see above). Typically a symmetric normalization is not performed.

  #### Returns:
   * **adj_array_norm** (_pandas.DataFrame_): Degree-normalized adjacency matrix.

[network_propagation_fxn_doc]: https://github.com/huangger/pyNBS/wiki/pyNBS.network_propagation.network_propagation/

[//]: # (Special Note: to render the equations, use the following site https://www.url-encode-decode.com/ to create the equation image link suffix as seen above. You may need to replace '+' symbols with the space code '%20')