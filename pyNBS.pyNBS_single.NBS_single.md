This is the primary function that wraps a single iteration of the core steps of the NBS algorithm. For each call of this function, pyNBS will perform the following steps:

1. Subsample binary somatic mutation data (see the [```subsample_sm_mat```](https://github.com/huangger/pyNBS/wiki/pyNBS.pyNBS_core.subsample_sm_mat) function for more details).
2. Propagate binary somatic mutation data over the given molecular network (see the [```network_propagation```](https://github.com/huangger/pyNBS/wiki/pyNBS.network_propagation.network_propagation) or [```network_kernel_propagation```](https://github.com/huangger/pyNBS/wiki/pyNBS.network_propagation.network_kernel_propagation) function for more details).
3. Quantile normalize the network-smoothed data (see the [```qnorm```](https://github.com/huangger/pyNBS/wiki/pyNBS.pyNBS_core.qnorm) function for more details).
4. Perform network-regularized non-negative matrix factorization (netNMF) (see the [```netNMF```](https://github.com/huangger/pyNBS/wiki/pyNBS.pyNBS_core.mixed_netNMF) function for more details).

---
  #### Function Call:
  **```NBS_single(```**_```sm_mat, regNet_glap, propNet=None, propNet_kernel=None, 
    prop_data=True, qnorm_data=True, k=3, verbose=False, **kwargs```_**```)```**

  #### Parameters:  
   * **network** (required, _Networkx.Graph_): Networkx object loaded from network file.   
   * **binary_matrix** (required, _pandas.DataFrame_): Binary somatic matrix loaded from file. May also be an identity matrix if attempting to construct network propagation kernel.
   * **alpha** (optional, _float_, _default=0.7_): Propagation constant to use in the propagation of mutations over molecular network. Range is 0.0-1.0 exclusive. See above for more details.
   * **symmetric_norm** (optional, _bool_, _default=False_): Parameter for determining whether or not to perform a symmetric degree normalization on the adjacency matrix (see [```normalize_network```][normalize_network_fxn_doc] for additional details)
   * **verbose** (optional, _bool_, _default=False_): Verbosity flag for reporting on function progress.
   * **\*\*save_args** (optional, _dict_, _default=None_): Dictionary of strings for saving results.
     * ```save_args['outdir']```: A string containing the directory path of which to save the resulting propagated profiles (or network kernel). If this parameter is given within **save_args, the function will automatically write the graph laplacian as a .csv to this location.
     * ```save_args['job_name']```: A string containing a file prefix for the propagated profiles saved in ```save_args['outdir']```. Otherwise the base file name will default to ```prop.csv```
     * ```save_args['iteration_label']```: A string containing a file indicator for the propagated profiles saved in ```save_args['outdir']``` to keep track of which pyNBS iteration this propagation profile corresponds to. Otherwise all propagated profile matrices may be saved with the same name. Can pass the name 'kernel' as well to this function to indicate that the function is saving a network kernel instead of propagated profiles.

  #### Returns:
   * **prop_data_df** (_pandas.DataFrame_): The network-smoothed somatic mutation profiles.
