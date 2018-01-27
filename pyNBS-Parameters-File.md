# Parameter File Format
The parameter configuration file is a 2-column comma-separated text file where the first column is the parameter name, and the second column is the parameter value. The delimiter for this file must be a comma.

### Notes about the parameter file:
 - The usage of this parameter file will be for the [command line script]() execution of pyNBS.
 - This file will be read in by the [```load_params```](https://github.com/huangger/pyNBS/wiki/pyNBS.data_import_tools.load_params) function.
 - If no parameter file path is given, default parameters will be set instead (see documentation for details and default values). 
 - Blank lines and lines starting with "#" will be ignored.
 - The parameter file may include as many or as few of the parameters from the pyNBS overall parameter space (see all possible parameters below). For examples of two parameter files see: [```./OV_run_pyNBS_Hofree_params.csv```]() VS [```./run_pyNBS_default_params.csv```](https://github.com/huangger/pyNBS/blob/master/Examples/run_pyNBS_default_params.csv)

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
* **verbose** (_bool_, _default=True_)
* **job_name** (_str_, _default = ‘pyNBS’_)
* **outdir** (_str_,_default = ‘./Results/’_)
#### Data Loading Parameters
* **net_filedelim** (_str_, _default='\t'_): Delimiter used in network file between columns. This parameter is the ```delimiter``` parameter in [```load_network_file```](https://github.com/huangger/pyNBS/wiki/pyNBS.data_import_tools.load_network_file). 
* **mut_filetype** (_str_, _default= 'matrix'_): File structure of binary mutation data. There are two options: matrix or list. This parameter is the ```filetype``` parameter in [```load_binary_mutation_data```](https://github.com/huangger/pyNBS/wiki/pyNBS.data_import_tools.load_binary_mutation_data).
* **mut_filedelim** (_str_, _default= ','_): Delimiter used in binary mutation file. This parameter is the ```delimiter``` parameter in [```load_binary_mutation_data```](https://github.com/huangger/pyNBS/wiki/pyNBS.data_import_tools.load_binary_mutation_data).
* **degree_preserved_shuffle** (_bool_,_default=False_): Determination of whether or not to shuffle the network edges (while preserving node degree) when loading network. This parameter is the ```degree_shuffle``` parameter in [```load_network_file```](https://github.com/huangger/pyNBS/wiki/pyNBS.data_import_tools.load_network_file). 
* **node_label_shuffle** (_bool_, _default=False_): Determination of whether or not to shuffle the network node labels (while preserving network topology) when loading network. This parameter is the ```label_shuffle``` parameter in [```load_network_file```](https://github.com/huangger/pyNBS/wiki/pyNBS.data_import_tools.load_network_file). 

#### K-Nearest Neighbors Network Construction Parameters (Used in network-regularized NMF)
* **reg_net_gamma** (_float_, _default=0.01_): Constant value to add to the diagonal of molecular network graph laplacian to calculate influence matrix for regularization network construction. This parameter is the ```gamma``` parameter in [```network_inf_KNN_glap```](https://github.com/huangger/pyNBS/wiki/pyNBS.pyNBS_core.network_inf_KNN_glap).
* **k_nearest_neighbors** (_int_, _default=11_): Number of nearest neighbors to add to the regularization network during construction. This parameter is the ```kn``` parameter in [```network_inf_KNN_glap```](https://github.com/huangger/pyNBS/wiki/pyNBS.pyNBS_core.network_inf_KNN_glap).
* **save_knn_glap** (_bool_,_default=False_): 

#### Data Subsampling Parameters
* **pats_subsample_p** (_float_, _default=0.8_): Proportion of rows (patients/samples) in ```sm_mat``` to subsample when performing subsampling. Range is (0.0-1.0] and the value must be able to be converted to a Python float. Setting this value to ```1``` will simply shuffle the ```sm_mat``` data rows, but not cause any subsampling of the rows. This parameter is used in function [```subsample_sm_mat```](https://github.com/huangger/pyNBS/wiki/pyNBS.pyNBS_core.subsample_sm_mat).
* **gene_subsample_p** (_float_, _default=0.8_): Proportion of columns (mutated genes) in ```sm_mat``` to subsample when performing subsampling. Range is (0.0-1.0] and the value must be able to be converted to a Python float. Setting this value to ```1``` will simply shuffle the ```sm_mat``` data columns, but not cause any subsampling of the columns. This parameter is used in function [```subsample_sm_mat```](https://github.com/huangger/pyNBS/wiki/pyNBS.pyNBS_core.subsample_sm_mat).
* **min_muts** (_int_, _default=10_): Minimum number of mutation counts for filtering. This parameter is used in function [```subsample_sm_mat```](https://github.com/huangger/pyNBS/wiki/pyNBS.pyNBS_core.subsample_sm_mat).

#### Network Propagation Parameters
* **prop_data** (_bool_, _default=True_): 
* **prop_alpha** (_float_, _default=0.7_): Propagation constant to use in the propagation of mutations over molecular network. Range is 0.0-1.0 exclusive. This parameter is the parameter ```alpha``` in function [```network_propagation```](https://github.com/huangger/pyNBS/wiki/pyNBS.network_propagation.network_propagation) and [```network_kernel_propagation```](https://github.com/huangger/pyNBS/wiki/pyNBS.network_propagation.network_kernel_propagation). 
* **prop_symmetric_norm** (_bool_, _default=False_): 
* **save_kernel** (_bool_, _default=False_):
* **save_prop** (_bool_, _default=False_):
* **qnorm_data** (_bool_, _default=True_):

#### Network-Regularized NMF Decomposition Parameters
* **netNMF_k** (_int_, _default=4_):
* **netNMF_gamma** (_int_, _default=200_):
* **netNMF_maxiter** (_int_, _default=250_):
* **netNMF_eps** (_float_, _default=1e-15_):
* **netNMF_err_tol** (_float_, _default=1e-4_):
* **netNMF_err_delta_tol** (_float_, _default=1e-8_):
* **save_H** (_float_, _default=False_):

#### Consensus Clustering Parameters
* **niter** (_int_, _default=100_):
* **hclust_linkage_method** (_str_, _default='average'_):
* **hclust_linkage_metric** (_str_, _default='euclidean'_):
* **save_cc_results** (_bool_, _default=True_):
* **save_cc_map** (_bool_, _default=True_):

#### Cluster Survival Analysis Parameters
* **plot_survival** (_bool_, _default=False_):
* **surv_file_delim**( _str_, _default='\t'_):
* **surv_lr_test** (_book_, _default=True_):
* **surv_tmax** (_int_, _default=0_):
