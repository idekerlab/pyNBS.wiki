This function performs the consensus clustering step in the pyNBS algorithm.

---
  #### Function Call:
  **```consensus_hclust_hard(```**_```Hlist, k=3, hclust_linkage_method='average', hclust_linkage_metric='euclidian', verbose=True, **save_args```_**```)```**

  #### Parameters:  
   * **Hlist** (required, _list_): A list of "H matrices" produced from [```mixed_netNMF```](https://github.com/huangger/pyNBS/wiki/pyNBS.pyNBS_core.mixed_netNMF) function. Each "H matrix" is a Pandas DataFrame of size p by k, where p is the number of patients and k is the number of clusters. 
   * **k** (optional, _int_, _default=3_): Number of components to decompose patient mutation data into.
   * **hclust_linkage_method** (optional, _str_, default='average'): The linkage algorithm to use.
   * **hclust_linkage_metric** (optional, _str_, default='euclidian'): The distance metric to use.
   * **verbose** (optional, _bool_, _default=False_): Verbosity flag for reporting on function progress.
   * **\*\*save_args** (optional, _dict_, _default=None_): Dictionary of strings for saving results.
     * ```save_args['outdir']```: A string containing the directory path of which to save the resulting similarity table and cluster assignment map of patients. If this parameter is given within **save_args, the function will automatically save the similarity table and cluster assignment map to this location.
     * ```save_args['job_name']```: A string containing a file prefix for the results saved in ```save_args['outdir']```. Otherwise the similarity table file name will default to ```cc_matrix.csv```, and the cluster assignment file name will default to ```cluster_assignments.csv```.
     
  #### Returns:
   * **cc_hard_sim_table** (_pandas.DataFrame_): Similarity table (1-similarity distance) from consensus clustering.
   * **Z** (_numpy.ndarray_): Linkage map of patients.
   * **cluster_assign** (_pandas.Series_): Cluster assignment map of patients.
