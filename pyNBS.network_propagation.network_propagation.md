This function performs the random-walk based network propagation of a binary somatic mutation profiles over a given molecular network. It is generally used in two ways:

#### 1. Performing a single instance of random-walk network propagation:

#### 2. Computing a "kernel" for speeding up multiple propagation operations over the same network:

This function requires the usage of two helper functions:

  
**Steps to construct knnGlap:**
1. Construct the network influence matrix as described by [Vandin et al. 2011](http://online.liebertpub.com/doi/abs/10.1089/cmb.2010.0265)
   1. Construct laplacian matrix of the molecular network.  
   2. Adjust diagonal of the laplacian matrix by small gamma factor (default _gamma=0.01_)  
   3. Calculate the inverse of the diagonal-adjusted graph laplacian from (ii) to get the network influence matrix
   * Note: _This step is significantly faster and gives similar results as the original method used previously in Hofree's NBS v0.2.0, which calculated the pseudoinverse of each network component._
2. Construct KNN graph by conneting each node to its k nearest neighbors by influence score (default _k=11_)
3. Calculate graph laplacian of this new KNN graph and return it as knnGlap

---
  #### Function Call:
  **```network_inf_KNN_glap(```**_```network, gamma=0.01, kn=11, verbose=True, **save_args```_**```)```**

  #### Parameters:  
   * **network** (required, _Networkx.Graph_): Networkx object loaded from network file.   
   * **gamma** (optional, _float_, _default=0.01_): Constant value to add to the diagonal of molecular network  graph laplacian to calculate influence matrix for regularization network construction (Vandin 2011)
   * **kn** (optional, _int_, _default=11_): Number of nearest neighbors to add to the regularization network during construction.
   * **verbose** (optional, _bool_, _default=False_): Verbosity flag for reporting on patient similarity network construction steps.
   * **\*\*save_args** (optional, _dict_, _default=None_): Dictionary of strings for saving results.
     * ```save_args['outdir']```: A string containing the directory path of which to save the resulting graph laplacian of this function. If this parameter is given within **save_args, the function will automatically write the graph laplacian as a .csv to this location.
     * ```save_args['job_name']```: A string containing a file prefix for the graph laplacian saved in ```save_args['outdir']```. Otherwise the file name will default to ```knnGlap.csv```

  #### Returns:
   * **knnGlap** (_pandas.DataFrame_): The graph laplacian of the constructed KNN network to be used for regularizing netNMF.

---
##### Additional notes about this function:
This step is technically optional. No regularization network laplacian has to be constructed if the user would like to run the NMF step without a network regularizer. The user simply has to pass ```None``` into the optional parameter ```regNet_glap``` or remove the optional parameter in the ```pyNBS_single()``` or the ```mixed_netNMF()``` function call. This will cause pyNBS to run a non-network regularized NMF procedure. However, given the implementation of the multiplicative update steps, the results may not be exactly the same as some other NMF implementations (e.g. from scikit-learn).