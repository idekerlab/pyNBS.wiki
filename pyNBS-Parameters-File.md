# Parameter File Format
The parameter configuration file is a 2-column comma-separated text file where the first column is the parameter name, and the second column is the parameter value. The delimiter for this file must be a comma.

### Notes about the parameter file:
 - The usage of this parameter file will be for the [command line script]() execution of pyNBS.
 - This file will be read in by the [```load_params```](https://github.com/huangger/pyNBS/wiki/pyNBS.data_import_tools.load_params) function.
 - If no parameter file path is given, default parameters will be set instead (see documentation for details and default values). 
 - Blank lines and lines starting with "#" will be ignored.
 - The parameter file may include as many or as few of the parameters from the pyNBS overall parameter space (see all possible parameters below). For examples of two parameter files see: [```./OV_run_pyNBS_Hofree_params.csv```]() VS [```./run_pyNBS_default_params.csv```](https://github.com/huangger/pyNBS/blob/master/Examples/run_pyNBS_params/run_pyNBS_default_params.csv)

An excerpt of the the full default parameters file is given below:  
```
################################  
#   Overall pyNBS Parameters   #  
################################  
verbose,True  
outdir,./Results/  
  
###############################  
#   Data Loading Parameters   #  
###############################  
net_filedelim,"	"  
mut_filetype,matrix  
mut_filedelim,","  
degree_preserved_shuffle,False  
node_label_shuffle,False  
```

# Parameter Details
All parameters that can be edited by this file are described below. For additional details of each parameter, please see the linked function.

#### Overall pyNBS parameters
* **verbose** (_bool_, _default=True_): Verbosity flag for reporting on function progress.
* **job_name** (_str_, _default = ‘pyNBS’_): Filename prefix used to tag a particular run of pyNBS.
* **outdir** (_str_,_default = ‘./Results/’_): Path to output directory. pyNBS will attempt to create the directory at the file path if it does not already exist. Default output folder will be current working directory unless otherwise defined by params_file.
#### Data Loading Parameters
* **net_filedelim** (_str_, _default='\t'_): Delimiter used in network file between columns. This parameter is the ```delimiter``` parameter in [```load_network_file```](https://github.com/huangger/pyNBS/wiki/pyNBS.data_import_tools.load_network_file). 
* **mut_filetype** (_str_, _default= 'matrix'_): File structure of binary mutation data. There are two options: matrix or list. This parameter is the ```filetype``` parameter in [```load_binary_mutation_data```](https://github.com/huangger/pyNBS/wiki/pyNBS.data_import_tools.load_binary_mutation_data).
* **mut_filedelim** (_str_, _default= ','_): Delimiter used in binary mutation file. This parameter is the ```delimiter``` parameter in [```load_binary_mutation_data```](https://github.com/huangger/pyNBS/wiki/pyNBS.data_import_tools.load_binary_mutation_data).
* **degree_preserved_shuffle** (_bool_,_default=False_): Determination of whether or not to shuffle the network edges (while preserving node degree) when loading network. This parameter is the ```degree_shuffle``` parameter in [```load_network_file```](https://github.com/huangger/pyNBS/wiki/pyNBS.data_import_tools.load_network_file). 
* **node_label_shuffle** (_bool_, _default=False_): Determination of whether or not to shuffle the network node labels (while preserving network topology) when loading network. This parameter is the ```label_shuffle``` parameter in [```load_network_file```](https://github.com/huangger/pyNBS/wiki/pyNBS.data_import_tools.load_network_file). 

#### K-Nearest Neighbors Network Construction Parameters (Used in network-regularized NMF)
* **reg_net_gamma** (_float_, _default=0.01_): Constant value to add to the diagonal of molecular network graph laplacian to calculate influence matrix for regularization network construction. This parameter is the ```gamma``` parameter in [```network_inf_KNN_glap```](https://github.com/huangger/pyNBS/wiki/pyNBS.pyNBS_core.network_inf_KNN_glap).
* **k_nearest_neighbors** (_int_, _default=11_): Number of nearest neighbors to add to the regularization network during construction. This parameter is the ```kn``` parameter in [```network_inf_KNN_glap```](https://github.com/huangger/pyNBS/wiki/pyNBS.pyNBS_core.network_inf_KNN_glap).
* **save_knn_glap** (_bool_,_default=False_): Parameter to determine whether or not to save regularization network graph laplacian. This parameter is used in command line script [```run_pyNBS```](https://github.com/huangger/pyNBS/wiki/pyNBS-Command-Line-Manual).

#### Data Subsampling Parameters
* **pats_subsample_p** (_float_, _default=0.8_): Proportion of rows (patients/samples) in ```sm_mat``` to subsample when performing subsampling. Range is (0.0-1.0] and the value must be able to be converted to a Python float. Setting this value to ```1``` will simply shuffle the ```sm_mat``` data rows, but not cause any subsampling of the rows. This parameter is used in function [```subsample_sm_mat```](https://github.com/huangger/pyNBS/wiki/pyNBS.pyNBS_core.subsample_sm_mat).
* **gene_subsample_p** (_float_, _default=0.8_): Proportion of columns (mutated genes) in ```sm_mat``` to subsample when performing subsampling. Range is (0.0-1.0] and the value must be able to be converted to a Python float. Setting this value to ```1``` will simply shuffle the ```sm_mat``` data columns, but not cause any subsampling of the columns. This parameter is used in function [```subsample_sm_mat```](https://github.com/huangger/pyNBS/wiki/pyNBS.pyNBS_core.subsample_sm_mat).
* **min_muts** (_int_, _default=10_): Minimum number of mutation counts for filtering. This parameter is used in function [```subsample_sm_mat```](https://github.com/huangger/pyNBS/wiki/pyNBS.pyNBS_core.subsample_sm_mat).

#### Network Propagation Parameters
* **prop_alpha** (_float_, _default=0.7_): Propagation constant to use in the propagation of mutations over molecular network. Range is 0.0-1.0 exclusive. This parameter is the parameter ```alpha``` in function [```network_propagation```](https://github.com/huangger/pyNBS/wiki/pyNBS.network_propagation.network_propagation) and [```network_kernel_propagation```](https://github.com/huangger/pyNBS/wiki/pyNBS.network_propagation.network_kernel_propagation). 
* **prop_symmetric_norm** (_bool_, _default=False_): Parameter for determining whether or not to perform a symmetric degree normalization on the adjacency matrix (see [```normalize_network```][normalize_network_fxn_doc] for additional details). This parameter is the parameter ```symmetric_norm``` in function [```network_propagation```](https://github.com/huangger/pyNBS/wiki/pyNBS.network_propagation.network_propagation) and [```normalize_network```][normalize_network_fxn_doc].
* **save_kernel** (_bool_, _default=False_): Parameter for determining whether or not to save network propagation kernel. This parameter is used in command line script [```run_pyNBS```](https://github.com/huangger/pyNBS/wiki/pyNBS-Command-Line-Manual).
* **save_prop** (_bool_, _default=False_): Parameter for determining whether or not to save propagated, sub-sampled data at each intermediate step. This parameter is used in command line script [```run_pyNBS```](https://github.com/huangger/pyNBS/wiki/pyNBS-Command-Line-Manual).
* **qnorm_data** (_bool_, _default=True_): Parameter for determining whether or not to perform quantile normalization on the network-smoothed data. The default value for this is ```'True'```. Any other value will prevent quantile normalization. See the [```qnorm```][qnorm_fxn_doc] function for more details. This parameter is used in the ```**kwargs``` dictionary of [```NBS_single```](https://github.com/huangger/pyNBS/wiki/pyNBS.pyNBS_single.NBS_single) function.

#### Network-Regularized NMF Decomposition Parameters
* **netNMF_k** (_int_, _default=3_): Number of components to decompose patient mutation data into during the netNMF. This is also the same as the number of clusters of patients to separate data into. This parameter is used as parameter ```k``` in [```mixed_netNMF```](https://github.com/huangger/pyNBS/wiki/pyNBS.pyNBS_core.mixed_netNMF) and [```NBS_single```](https://github.com/huangger/pyNBS/wiki/pyNBS.pyNBS_single.NBS_single) function.
* **netNMF_gamma** (_int_, _default=200_): This is the regularization constant to scale network regularizer term in [```netNMF```](https://github.com/huangger/pyNBS/wiki/pyNBS.pyNBS_core.mixed_netNMF). The value value must be able to be converted to a Python int and the default value of this parameter is ```200```. We have found that larger positive integers for this value produce better, and more robust results. We suggest using a value between 100-1000 for this parameter. Setting this value to ```0``` will perform [```netNMF```](https://github.com/huangger/pyNBS/wiki/pyNBS.pyNBS_core.mixed_netNMF) with no network regularization penalty (similar to a non-network-regularized NMF). This parameter is the parameter ```l``` in [```mixed_netNMF```](https://github.com/huangger/pyNBS/wiki/pyNBS.pyNBS_core.mixed_netNMF) function.
* **netNMF_maxiter** (_int_, _default=250_): Maximum number of update steps to perform during this function if the result does not reach convergence by a different method. This parameter is the parameter ```maxiter``` in [```mixed_netNMF```](https://github.com/huangger/pyNBS/wiki/pyNBS.pyNBS_core.mixed_netNMF) function.
* **netNMF_eps** (_float_, _default=1e-15_): Epsilon error value to adjust 0 (or very small) values during multiplicative matrix updates in netNMF. Essentially this is a parameter to define the machine precision for the netNMF step. This parameter is the parameter ```eps``` in [```mixed_netNMF```](https://github.com/huangger/pyNBS/wiki/pyNBS.pyNBS_core.mixed_netNMF) function.
* **netNMF_err_tol** (_float_, _default=1e-4_): This is the minimum error tolerance for matrix reconstruction of original data for this function to reach convergence. If the decomposition has reached a sufficiently close estimation of data, the function will return the H factor matrix from that decomposition at that time. This parameter is the parameter ```err_tol``` in [```mixed_netNMF```](https://github.com/huangger/pyNBS/wiki/pyNBS.pyNBS_core.mixed_netNMF) function.
* **netNMF_err_delta_tol** (_float_, _default=1e-8_): This is the minimum error tolerance for the L2 norm of difference in matrix reconstructions between iterations of netNMF for convergence. If the reconstruction error of the decomposition is not improving significantly, the function will return the H factor matrix from the decomposition at that time. This parameter is the parameter ```err_delta_tol``` in [```mixed_netNMF```](https://github.com/huangger/pyNBS/wiki/pyNBS.pyNBS_core.mixed_netNMF) function.
* **save_H** (_float_, _default=False_): Parameter for determining whether or not to save individual H matrices to file. This parameter is used in command line script [```run_pyNBS```](https://github.com/huangger/pyNBS/wiki/pyNBS-Command-Line-Manual).

#### Consensus Clustering Parameters
* **niter** (_int_, _default=100_): Number of iterations to perform sub-sampling, propagation and network-regularized NMF before consensus clustering. This parameter is used in command line script [```run_pyNBS```](https://github.com/huangger/pyNBS/wiki/pyNBS-Command-Line-Manual).
* **hclust_linkage_method** (_str_, _default='average'_): The hiearchical clustering linkage method to use. Other methods are described in the [```scipy.cluster.hierarchy.linkage```][linkage_doc] documentation. This parameter is used in [```consensus_hclust_hard```](https://github.com/huangger/pyNBS/wiki/pyNBS.consensus_clustering.consensus_hclust_hard) function.
* **hclust_linkage_metric** (_str_, _default='euclidean'_): The distance metric to use when constructing the linkage map of patients to be clustered in each H matrix. Other distance measures are described in the [```scipy.spatial.distance.pdist```](https://docs.scipy.org/doc/scipy/reference/generated/scipy.spatial.distance.pdist.html) documentation. This parameter is used in [```consensus_hclust_hard```](https://github.com/huangger/pyNBS/wiki/pyNBS.consensus_clustering.consensus_hclust_hard) function.
* **save_cc_results** (_bool_, _default=True_): Parameter for determining whether or not to save consensus clustering results. This parameter is used in command line script [```run_pyNBS```](https://github.com/huangger/pyNBS/wiki/pyNBS-Command-Line-Manual).
* **save_cc_map** (_bool_, _default=True_): Parameter for determining whether or not to save patient co-clustering map. This parameter is used in command line script [```run_pyNBS```](https://github.com/huangger/pyNBS/wiki/pyNBS-Command-Line-Manual).

#### Cluster Survival Analysis Parameters
* **plot_survival** (_bool_, _default=False_): Parameter for determining whether or not to perform survival analysis. This parameter should only be set ```True``` when patient survival data is provided. This parameter is used in command line script [```run_pyNBS```](https://github.com/huangger/pyNBS/wiki/pyNBS-Command-Line-Manual).
* **surv_file_delim**( _str_, _default='\t'_): Delimiter used in the [patient survival data file][surv_data_file_fmt] between columns. This is the parameter ```delimiter``` in [```cluster_KMplot```](https://github.com/huangger/pyNBS/wiki/pyNBS.pyNBS_plotting.cluster_KMplot) function. 
* **surv_lr_test** (_book_, _default=True_): Parameter for determining whether or not to perform a multi=-variate log-rank test on the full set (over the full length) of survival curves in the resulting KM plot. If True, this function will return the p-value of the log-rank test and add it to the title of the plot, otherwise, only the plot will be generated. This parameter is the parameter ```lr_test``` in [```cluster_KMplot```](https://github.com/huangger/pyNBS/wiki/pyNBS.pyNBS_plotting.cluster_KMplot) function. 
* **surv_tmax** (_int_, _default=0_): The number of days to cut off the KM plot display. The default (-1) shows the full length of all survival data, otherwise, ```surv_tmax``` should be a positive integer. Making a shorter ```surv_tmax``` will not affect the log-rank test p-values. This parameter is the parameter ```tmax``` in [```cluster_KMplot```](https://github.com/huangger/pyNBS/wiki/pyNBS.pyNBS_plotting.cluster_KMplot) function. 


[linkage_doc]: https://docs.scipy.org/doc/scipy/reference/generated/scipy.cluster.hierarchy.linkage.html
[normalize_network_fxn_doc]: https://github.com/huangger/pyNBS/wiki/pyNBS.network_propagation.normalize_network
[qnorm_fxn_doc]: https://github.com/huangger/pyNBS/wiki/pyNBS.pyNBS_core.qnorm
[surv_data_file_fmt]: https://github.com/huangger/pyNBS/wiki/Patient-Survival-Data-File-Format