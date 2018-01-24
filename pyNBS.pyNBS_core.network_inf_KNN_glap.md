This function constructs the k-nearest neighbor regularization network graph laplacian.  

---
  #### Function Call:
  ```network_inf_KNN_glap(network, gamma=0.01, kn=11, verbose=True, **save_args)```
  ##### Parameters:  
   * **network** (required, _Networkx.Graph_): Networkx object loaded from network file.   
   * **gamma** (optional, _float_, _default=0.01_): Constant value to add to the diagonal of molecular network  graph laplacian to calculate influence matrix for regularization network construction (Vandin 2011)
   * **kn** (optional, _int_, _default=11_): Number of nearest neighbors to add to the regularization network during construction.
   * **verbose** (optional, _bool_, _default=False_): Verbosity flag for reporting on patient similarity network construction steps.
   * **\*\*save_args** (optional, _dict_, _default=None_): Dictionary of strings for saving results.

  #### Returns:
   * **knnGlap** (_pandas.DataFrame_): The graph laplacian of the constructed KNN network to be used for regularizing netNMF.
