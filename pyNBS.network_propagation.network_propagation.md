This function performs the random-walk based network propagation of a binary somatic mutation profiles over a given molecular network. We implement the closed form formulation of this propagation model as described by [Leiserson et al 2015](https://www.nature.com/articles/ng.3168):  

![eqn](http://latex.codecogs.com/svg.latex?%24F_t%3D%281-%5Calpha%29%20F_0%5Ctimes%28I-%5Calpha%20A_%7Bnorm%7D%29%5E%7B-1%7D%24)

F<sub>t</sub> is the final resulting network propagated somatic mutation profiles. F<sub>0</sub> is the binary mutation matrix. A<sub>norm</sub> is the normalized adjacency matrix of the molecular network (see [```normalize_network```](https://github.com/huangger/pyNBS/wiki/pyNBS.network_propagation.normalize_network) to see how it is calculated). &alpha; is the network propagation constant, which describes how much mutation information should be spread over the network. The default value for &alpha; is 0.7 as suggested by Hofree et al, but results may vary if &alpha; is changed dramatically, but Hofree et al also suggest that &alpha; values between 0.5-0.8 produce relatively robust results. Additional analysis on &alpha; can be found in this [supplementary notebook](https://github.com/idekerlab/pyNBS/blob/master/Supplementary_Notebooks/pyNBS%20Stochasticity%20and%20Parameter%20Benchmarking.ipynb).

#### This function is can be used in two ways:

#### 1. Computing a "kernel" for speeding up multiple propagation operations over the same network:
Due to the multiple subsampling and propagation steps used in pyNBS, we have found that the algorithm can be significantly sped up for large numbers of subsampling and propagation iterations if a gene-by-gene matrix describing the influence of each gene on every other gene in the network by the random-walk propagation operation is pre-computed. We refer to this matrix as the "network propagation kernel". In order to compute this kernel, we essentially propagate the all genes in the molecular network independently of one another. The "kernel" formulation substitutes the F<sub>0</sub> with an identity matrix with the same dimensions as the adjacency matrix. The resulting "kernel" matrix is used in the [```network_kernel_propagation```](https://github.com/huangger/pyNBS/wiki/pyNBS.network_propagation.network_kernel_propagation) function.

#### 2. Performing a single instance of random-walk network propagation:
This is the usage for the function if performing network propagation as a standalone function. If no network kernel is pre-computed or the user is only interested in performing network propagation for patient profiles only a handful of times, the user simply needs to pass a binary patients-by-genes matrix into the function alongside the network. 
  
This function requires the usage of two helper functions:
 * [```fast_random_walk```](https://github.com/huangger/pyNBS/wiki/pyNBS.network_propagation.fast_random_walk)
 * [```normalize_network```][normalize_network_fxn_doc]

---
  #### Function Call:
  **```network_propagation(```**_```network, binary_matrix, alpha=0.7, symmetric_norm=False, verbose=True, **save_args```_**```)```**

  #### Parameters:  
   * **network** (required, _Networkx.Graph_): Networkx object loaded from network file.   
   * **binary_matrix** (required, _pandas.DataFrame_): Binary somatic matrix loaded from file. May also be an identity matrix if attempting to construct network propagation kernel.
   * **alpha** (optional, _float_, _default=0.7_): Propagation constant to use in the propagation of mutations over molecular network. Range is 0.0-1.0 exclusive. See above for more details.
   * **symmetric_norm** (optional, _bool_, _default=False_): Parameter for determining whether or not to perform a symmetric degree normalization on the adjacency matrix (see [```normalize_network```][normalize_network_fxn_doc] for additional details)
   * **verbose** (optional, _bool_, _default=False_): Verbosity flag for reporting on function progress.
   * **\*\*save_args** (optional, _dict_, _default=None_): Dictionary of strings for saving results.
     * ```save_args['outdir']```: A string containing the directory path of which to save the resulting propagated profiles (or network kernel). If this parameter is given within **save_args, the function will automatically write the propagated profiles (or network kernel) as a .csv to this location.
     * ```save_args['job_name']```: A string containing a file prefix for the propagated profiles saved in ```save_args['outdir']```. Otherwise the base file name will default to ```prop.csv```
     * ```save_args['iteration_label']```: A string containing a file indicator for the propagated profiles saved in ```save_args['outdir']``` to keep track of which pyNBS iteration this propagation profile corresponds to. Otherwise all propagated profile matrices may be saved with the same name. Can pass the name 'kernel' as well to this function to indicate that the function is saving a network kernel instead of propagated profiles.

  #### Returns:
   * **prop_data_df** (_pandas.DataFrame_): The network-smoothed somatic mutation profiles. The rows will be patients/samples and the columns will be the genes in the network.

---
##### Additional notes about this function:
 - We first separate the molecular network into each connected component and then perform network propagation for each connected component and concatenate the resulting propagated matrices along the diagonal for each subgraph.

[normalize_network_fxn_doc]: https://github.com/huangger/pyNBS/wiki/pyNBS.network_propagation.normalize_network

[//]: # (Special Note: to render the equations, use the following site https://www.url-encode-decode.com/ to create the equation image link suffix as seen above. You may need to replace '+' symbols with the space code '%20')
