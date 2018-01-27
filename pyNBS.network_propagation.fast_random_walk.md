This is a helper function specifically to perform the matrix operation of calculating the propagated profiles of a single connected component in the molecular network. The reason that we perform network propagation on separate network connected components is due to the potentially low-rank nature of adjacency matrices that are sparsely connected with many separated components. This has been observed to cause trouble in the matrix inversion step of this network propagation implementation. While [```network_propagation```][network_propagation_fxn_doc] is the high-level function called, this function actually performs the matrix operation to calculate the network propagated somatic mutation profiles over connected components of the overall molecular network, defined again as:
![eqn](http://latex.codecogs.com/svg.latex?%24F_t%3D%281-%5Calpha%29%20F_0%5Ctimes%28I-%5Calpha%20A_%7Bnorm%7D%29%5E%7B-1%7D%24)
This function also concatenates the new propagated values over the genes of the connected component to the already computed propagated profiles of samples over other connected components. This a required helper function called inside [```network_propagation```][network_propagation_fxn_doc].

---
  #### Function Call:
  **```network_propagation(```**_```network, binary_matrix, alpha=0.7, symmetric_norm=False, verbose=True, **save_args```_**```)```**

  #### Parameters:  
   * **alpha** (required, _float_, _default=0.7_): Propagation constant to use in the propagation of mutations over molecular network. Range is 0.0-1.0 exclusive. See [```network_propagation```][network_propagation_fxn_doc] for more details.
   * **binary_mat** (required, _numpy.ndarray_): Binary somatic matrix with only columns for only genes the network genes to be propagated over. Column order must be the same as row and column order of subgraph_norm. Row order must match that of prop_data.
   * **subgraph_norm** (required, _numpy.ndarray_): Array of normalized adjacency matrix of graph or subgraph binary mutations will be propagated over. Recommended to be constructed using [```normalize_network```][normalize_network_fxn_doc] function.
   * **prop_data_prev** (required, _numpy.ndarray_): Array of previously computed propagated profiles over other subgraphs in the network. If no other propagated profiles have been computed, [```network_propagation```][network_propagation_fxn_doc] will pass a single empty column vector with size equal to the number of rows in binary_mat. This column will be removed after all subgraphs have been propagated over in [```network_propagation```][network_propagation_fxn_doc]. 

  #### Returns:
   * **prop_data_add** (_pandas.DataFrame_): The network-smoothed somatic mutation profiles over the provided network, or network subgraph appended to previously computed somatic mutation profiles ```prop_data_prev``` (if applicable).

[network_propagation_fxn_doc]: https://github.com/huangger/pyNBS/wiki/pyNBS.network_propagation.network_propagtion
[normalize_network_fxn_doc]: https://github.com/huangger/pyNBS/wiki/pyNBS.network_propagation.normalize_network

[//]: # (Special Note: to render the equations, use the following site https://www.url-encode-decode.com/ to create the equation image link suffix as seen above. You may need to replace '+' symbols with the space code '%20')