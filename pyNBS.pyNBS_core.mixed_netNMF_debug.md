This function is essentially the same function as the [mixed_netNMF][netNMF_fxn_doc] function, but due to the complexity of the [mixed_netNMF][netNMF_fxn_doc] function, we have provided this function as a bonus function in the module to allow users to better dissect the internal workings of the [mixed_netNMF][netNMF_fxn_doc] function. This function has additional input options as well as additional outputs than the base [mixed_netNMF][netNMF_fxn_doc] function (described below). For a description of the actual network-regularized NMF function, please refer to the [mixed_netNMF][netNMF_fxn_doc] function documentation. 

  #### Function Call:
  **```mixed_netNMF_debug(```**_```data, KNN_glap, W_init=None, H_init=None, k=3, gamma=200, maxiter=250, eps=1e-15, err_tol=1e-4, err_delta_tol=1e-4, verbose=False```_**```)```**

  #### Parameters:
   * **data** (required, _numpy.ndarray_): _Transposed_ binary somatic matrix loaded from file. This is a matrix of the binary somatic mutation profiles of the cohort to perform pyNBS on. However, for this function, the input data matrix will be transposed to better align with the objective function described above. Therefore, in this case the rows of ```data``` are genes of the patient profiles and the columns of ```data``` are patients/samples (transposed vs the output of [```load_binary_mutation_data```](https://github.com/huangger/pyNBS/wiki/pyNBS.data_import_tools.load_binary_mutation_data). _The rows of this matrix must be the same order as the rows/columns of ```KNN_glap``` (see below)._
   * **KNN_glap** (required, _numpy.ndarray_): This is the numpy array of the graph laplacian (gene-by-gene) of KNN influence network constructed by the [```network_inf_KNN_glap```][knnGlap_fxn_doc] function. This is the regularization matrix for the [```netNMF```][netNMF_fxn_doc] step. The rows and columns of this array must match the same order of genes as the ```data``` array.
   * **W_init** (required, _numpy.ndarray_, _default=None_): This is an optional genes-by-k array that can be used as the initial W basis factor matrix. If ```W_init``` is not given, a W factor matrix will be generated from the initial H factor matrix. ```W_init``` is given if the user wants to better control the stochastic output of the gradient decent of the netNMF procedure.
   * **H_init** (required, _numpy.ndarray_, _default=None_): This is an optional k-by-patient/samples array that can be used as the initial H patient/samples factor matrix. If ```H_init``` is not given, a random H factor matrix (of the correct dimensions) will be generated. ```H_init``` is given if the user wants to better control the stochastic output of the gradient decent of the netNMF procedure. 
   * **k** (optional, _int_, _default=3_): Number of components to decompose patient mutation data into during the netNMF. This is also the same as the number of clusters of patients to separate data into.
   * **l** (optional, _float_, _default=200_): This is the regularization constant to scale network regularizer ([```knnGlap```][knnGlap_doc]) term in netNMF. The value value must be able to be converted to a Python int and the default value of this parameter is ```200```. We have found that larger positive integers for this value produce better, and more robust results. We suggest using a value between 100-1000 for this parameter. Setting this value to ```0``` will perform netNMF with no network regularization penalty (similar to a non-network-regularized NMF). 
   * **maxiter** (optional, _int_, _default=250_): Maximum number of multiplicative updates to perform during this function if the result does not reach convergence by a different method. 
   * **eps** (optional, _float_, _default=1e-15_): Epsilon error value to adjust 0 (or very small) values during multiplicative matrix updates in netNMF. Essentially this is a parameter to define the machine precision for the netNMF step. 
   * **err_tol** (optional, _float_, _default=1e-4_): This is the minimum error tolerance for matrix reconstruction of original data for this function to reach convergence. If the decomposition has reached a sufficiently close estimation of the original data (X) , the function will return the H matrix from that decomposition at that time. 
    * **err_delta_tol** (optional, _float_, _default=1e-8_): This is the minimum error tolerance for the L2 norm of difference in matrix reconstructions between iterations of netNMF for convergence. If the reconstruction error of the decomposition is not improving significantly, the function will return the H matrix from the decomposition at that time. 
    * **verbose** (optional, _bool_, _default=False_): Verbosity flag for determining whether or not to have the netNMF function report intermediate progress at each iteration. 

  #### Returns:
   * **W** (_numpy.ndarray_): The converged (genes-by-k) array of the basis factor matrix from this function.
   * **H** (_numpy.ndarray_): The converged (k-by-patients) array of the basis factor matrix from this function. Multiple instances of this H matrix will be combined together during the consensus clustering step of the algorithm by the [```consensus_hclsut_hard```](https://github.com/huangger/pyNBS/wiki/pyNBS.consensus_clustering.consensus_hclust_hard) function.
   * **numIter** (_int_): The number of update steps performed by this function before until the result converges. 
   * **finalResidual** (_float_): The residual reconstruction error of the two factor matrices as compared to the original data at convergence of this function. This is the following L2 norm: ![recon_err](http://latex.codecogs.com/svg.latex?%5C%7C%20X-WH%5C%7C%5E2).
   * **resVal** (_list_): A vector of the reconstruction error (L2 norm as above: ![recon_err](http://latex.codecogs.com/svg.latex?%5C%7C%20X-WH%5C%7C%5E2)) at the end of each update step performed. 
   * **fitResVect** (_list_): A vector of the difference in reconstruction error at the end of each update step performed. Can also be thought of as a vector of the differences between values in ```resVal```.
   * **Wlist** (_list_): A list of of the W basis factor matrix (genes-by-k) at the end of each update step.
   * **Hlist** (_list_): A list of of the H patient/sample factor matrix (k-by-patients/samples) at the end of each update step.
   * **timestep** (_list_): A vector of the time (in seconds) elapsed to perform each update step in the function. 
---
##### Additional notes about this function:
This function is a required step in the NBS algorithm. It is also called within the  [```NBS_single```][NBS_single_fxn_doc] function.

[netNMF_fxn_doc]: https://github.com/huangger/pyNBS/wiki/pyNBS.pyNBS_core.mixed_netNMF
[Cai et al paper]: http://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=4781101
[knnGlap_fxn_doc]: https://github.com/huangger/pyNBS/wiki/pyNBS.pyNBS_core.network_inf_KNN_glap
[Li Agnom paper]: https://scfbm.biomedcentral.com/articles/10.1186/1751-0473-8-10
[network_kernel_propagation_fxn_doc]: https://github.com/huangger/pyNBS/wiki/pyNBS.network_propagation.network_kernel_propagation
[network_propagation_fxn_doc]: https://github.com/huangger/pyNBS/wiki/pyNBS.network_propagation.network_propagation

[//]: # (Special Note: to render the equations, use the following site https://www.url-encode-decode.com/ to create the equation image link suffix as seen above. You may need to replace '+' symbols with the space code '%20')