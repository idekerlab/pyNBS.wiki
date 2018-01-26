This function solves the network-regularized non-negative matrix factorization (netNMF) problem at the center of the NBS algorithm. In the original [Matlab code released by Hofree et al.](http://chianti.ucsd.edu/~mhofree/NBS/), the implementation for this netNMF function was adapted from the [Matlab NMF Toolbox from Li and Agnom][Li Agnom paper]. 

### Solving Graph- (or Network-) Regularized Non-Negative Matrix Factorization
The graph-regularized NMF (GNMF) technique was described in detail by [Cai et al.][Cai et al paper]. It is a variation on the traditional NMF factorization, with an additional regularization term that contrains the solution of the matrix factors to a nearest neighbor graph, derived in this case from the molecular network using the [```network_inf_KNN_glap```][knnGlap_fxn_doc] function. The goal of GNMF/netNMF is to minimize the following objective function:

![GNMF](http://latex.codecogs.com/svg.latex?%5Cunderset%7BW%2CH%7D%7B%5Ctext%7Bmin%7D%7D%20%5C%7CX-WH%5C%7C%5E2%2B%5Cgamma%20Tr%28HLH%5ET%29)

Here, X is the data to be factorized (in this case a genes-by-patients matrix, typically the quantile normalized, network-smoothed somatic mutation data). W and H are the basis and patient cluster (or factor) matrices and have the dimensions of genes-by-k and k-by-patients respectively. L is the graph laplacian of the K-nearest-neighbor network constructed by [```network_inf_KNN_glap```][knnGlap_fxn_doc]. L is then decomposed into A and D, the adjacency matrix of the KNN network, and the diagonalized node degrees of the KNN network (L=D-A). 

This function initializes two random H and W matrices and then mixes two types of techniques to update the factor matrices: To update the basis (gene-by-k) factor matrix, the function uses a multiplicative update rule (as described by [Cai et al][Cai et al paper]) using the formula for element-wise multiplication of W described below:

![W_update](http://latex.codecogs.com/svg.latex?W_%7Bt%2B1%7D%20%3D%20W_t%20%5Ctimes%20%5Cleft%5B%5Cfrac%7BXH%5ET%2B%5Cgamma%20AW%7D%7BWHH%5ET%2B%5Cgamma%20DW%7D%5Cright%5D)

Then, the function uses a non-negative least squares approach to update the patient cluster (k-by-patients) factor matrix (also referred to as the H matrix throughout the wiki). The original Matlab code used a custom implementation of this function developed by [Li and Agnom][Li Agnom paper], but we use the [scipy implementation of the non-negative least squares algorithm](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.nnls.html#scipy.optimize.nnls).

  #### Function Call:
  **```mixed_netNMF(```**_```data, KNN_glap, k=3, gamma=200, maxiter=250, eps=1e-15, err_tol=1e-4, err_delta_tol=1e-4, verbose=False```_**```)```**

  #### Parameters:
   * **data** (required, _pandas.DataFrame_): Binary somatic matrix loaded from file. This is a matrix of the binary somatic mutation profiles of the cohort to perform pyNBS on. Rows are patients/samples and the columns are genes that are mutated in those tumors.
   * **KNN_glap** (optional, _pandas.DataFrame_, _default=None_): This is the output (gene-by-gene) of the [```network_propagation```][network_propagation_fxn_doc] function when using it to construct the "network propagation kernel" described in the documentation. If no ```propNet_kernel``` is given, this function will propagate the ```sm_mat``` data using the native [```network_propagation```][network_propagation_fxn_doc] function. However, if ```propNet_kernel``` is pre-computed and passed to this function, a significant speed up in the network propagation step can be had, especially if this function is called multiple times. Giving ```propNet_kernel``` will call the [```network_kernel_propagation```][network_kernel_propagation_fxn_doc] function.
   * **k** (optional, _int_, _default=3_): Number of components to decompose patient mutation data into during the [```netNMF```][netNMF_fxn_doc] step. This is also the same as the number of clusters of patients to separate data into.
   * **gamma** (optional, _float_, _default=200_): This is the regularization constant to scale network regularizer ([```knnGlap```][knnGlap_doc]) term in netNMF. The value value must be able to be converted to a Python int and the default value of this parameter is ```200```. We have found that larger positive integers for this value produce better, and more robust results. We suggest using a value between 100-1000 for this parameter. Setting this value to ```0``` will perform [netNMF][netNMF_fxn_doc] with no network regularization penalty (similar to a non-network-regularized NMF). See [netNMF][netNMF_fxn_doc] for more details. 
   * **maxiter** (optional, _int_, _default=250_): Maximum number of multiplicative updates to perform within the [netNMF][netNMF_fxn_doc] if the result does not reach convergence by a different method. See [netNMF][netNMF_fxn_doc] for more details.
   * **eps** (optional, _float_, _default=1e-15_): Epsilon error value to adjust 0 (or very small) values during multiplicative matrix updates in netNMF. Essentially this is a parameter to define the machine precision for the netNMF step. The value value must be able to be converted to a Python float and the default value of this parameter is ```1e-15```. Changing this parameter may lead to unexpected behavior, but is accessible for algorithm testing purposes.
   * **err_tol** (optional, _float_, _default=1e-4_): This is the minimum error tolerance for matrix reconstruction of original data for the [netNMF][netNMF_fxn_doc] to reach convergence. If the decomposition has reached a sufficiently close estimation of the original data passed into the [netNMF][netNMF_fxn_doc] function, the function will return the H matrix from that decomposition at that time. The value value must be able to be converted to a Python float and the default value of this parameter is ```1e-4```. See [netNMF][netNMF_fxn_doc] for more details.
    * **err_delta_tol** (optional, _float_, _default=1e-8_): This is the minimum error tolerance for the L2 norm of difference in matrix reconstructions between iterations of netNMF for convergence. If the reconstruction error of the decomposition is not improving significantly, the function will return the H matrix from the decomposition at that time. The value value must be able to be converted to a Python float and the default value of this parameter is ```1e-8```. See [netNMF][netNMF_fxn_doc] for more details.
    * **verbose** (optional, _bool_, _default=False_): Verbosity flag for determining whether or not to have the netNMF function report intermediate progress at each iteration. The default value for this is ```'False'```. Passing ```'True'``` for this parameter will turn on stdout reporting of the [netNMF][netNMF_fxn_doc] function.

  #### Returns:
   * **W** (_numpy.ndarray_): The converged (genes-by-k) array of the basis factor matrix from this function.
   * **H** (_numpy.ndarray_): The converged (k-by-patients) array of the basis factor matrix from this function. Multiple instances of this H matrix will be combined together during the consensus clustering step of the algorithm by the [```consensus_hclsut_hard```](https://github.com/huangger/pyNBS/wiki/pyNBS.consensus_clustering.consensus_hclust_hard) function.
   * **numIter** (_int_): The number of update steps performed by this function before until the result converges. 
   * **finalResidual** (_float_): The residual reconstruction error of the two factor matrices as compared to the original data at convergence of this function. This is the L2 norm of ![recon_err](http://latex.codecogs.com/svg.latex?%5C%7C%20X-WH%5C%7C%5E2).

---

[Cai et al paper]: http://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=4781101
[knnGlap_fxn_doc]: https://github.com/huangger/pyNBS/wiki/pyNBS.pyNBS_core.network_inf_KNN_glap
[Li Agnom paper]: https://scfbm.biomedcentral.com/articles/10.1186/1751-0473-8-10

[//]: # (Special Note: to render the equations, use the following site https://www.url-encode-decode.com/ to create the equation image link suffix as seen above. You may need to replace '+' symbols with the space code '%20')