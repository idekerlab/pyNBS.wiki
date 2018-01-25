This function solves the network-regularized non-negative matrix factorization (netNMF) problem at the center of the NBS algorithm. In the original [Matlab code released by Hofree et al.](http://chianti.ucsd.edu/~mhofree/NBS/), the implementation for this netNMF function was adapted from the [Matlab NMF Toolbox from Li and Agnom][Li Agnom paper]. 

### Solving Graph- (or Network-) Regularized Non-Negative Matrix Factorization
The graph-regularized NMF (GNMF) technique was described in detail by [Cai et al.][Cai et al paper]. It is a variation on the traditional NMF factorization, with an additional regularization term that contrains the solution of the matrix factors to a nearest neighbor graph, derived in this case from the molecular network using the [```network_inf_KNN_glap```][knnGlap_fxn_doc] function. The goal of GNMF/netNMF is to minimize the following objective function:

![GNMF](http://latex.codecogs.com/svg.latex?W_%7Bt%2B1%7D%20%3D%20W_t%20%5Ctimes%20%5Cleft%5B%5Cfrac%7BXH%5ET%2B%5Cgamma%20AW%7D%7BWHH%5ET%2B%5Cgamma%20DW%7D%5Cright%5D)

Here, X is the data to be factorized (in this case a genes-by-patients matrix, typically the quantile normalized, network-smoothed somatic mutation data). W and H are the basis and patient cluster (or factor) matrices and have the dimensions of genes-by-k and k-by-patients respectively. L is the graph laplacian of the K-nearest-neighbor network constructed by [```network_inf_KNN_glap```][knnGlap_fxn_doc]. L is then decomposed into A and D, the adjacency matrix of the KNN network, and the diagonalized node degrees of the KNN network (L=D-A). 

This function initializes two random H and W matrices and then mixes two types of techniques to update the factor matrices: To update the basis (gene-by-k) factor matrix, the function uses a multiplicative update rule (as described by [Cai et al][Cai et al paper]) using the formula for element-wise multiplication of W described below:

![W_update](http://latex.codecogs.com/svg.latex?W_%7Bt%2B1%7D%20%3D%20W_t%20%5Ctimes%20%5Cleft%5B%5Cfrac%7BXH%5ET%2B%5Cgamma%20AW%7D%7BWHH%5ET%2B%5Cgamma%20DW%7D%5Cright%5D)

Then, the function uses a non-negative least squares approach to update the patient cluster (k-by-patients) factor matrix (also referred to as the H matrix throughout the wiki). The original Matlab code used a custom implementation of this function developed by [Li and Agnom][Li Agnom paper], but we use the [scipy implementation of the non-negative least squares algorithm](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.nnls.html#scipy.optimize.nnls).


[Cai et al paper]: http://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=4781101
[knnGlap_fxn_doc]: https://github.com/huangger/pyNBS/wiki/pyNBS.pyNBS_core.network_inf_KNN_glap
[Li Agnom paper]: https://scfbm.biomedcentral.com/articles/10.1186/1751-0473-8-10

[//]: # (Special Note: to render the equations, use the following site https://www.url-encode-decode.com/ to create the equation image link suffix as seen above. You may need to replace '+' symbols with the space code '%20')