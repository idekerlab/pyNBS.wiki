The following list is a step-by-step list of the key steps in the NBS algorithm. For additional details of each step, please refer to the function description of the linked module page. These steps closely reflect the individual steps described in the Jupyter Notebook walkthroughs of pyNBS.

### 1. Loading pyNBS required files
  * Load somatic mutation data (see [```load_binary_mutation_data```](https://github.com/huangger/pyNBS/wiki/pyNBS.data_import_tools.load_binary_mutation_data) in [```data_import_tools```](https://github.com/huangger/pyNBS/wiki/pyNBS.data_import_tools))
  * Load molecular network (see [```load_network_file```](https://github.com/huangger/pyNBS/wiki/pyNBS.data_import_tools.load_network_file) in [```data_import_tools```](https://github.com/huangger/pyNBS/wiki/pyNBS.data_import_tools))

### 2. Pre-computing regularization network*
  * Compute regularization network graph laplacian (see [```network_inf_KNN_glap```](https://github.com/huangger/pyNBS/wiki/pyNBS.pyNBS_core.network_inf_KNN_glap) in [```pyNBS_core```](https://github.com/huangger/pyNBS/wiki/pyNBS.pyNBS_core))
### 3. Pre-computing network propagation influence matrix*
  * Compute random-walk based influence of all genes to all other genes (see [```network_propagation```](https://github.com/huangger/pyNBS/wiki/pyNBS.network_propagation.network_propagation) in [```network_propagation```](https://github.com/huangger/pyNBS/wiki/pyNBS.network_propagation))
### 4. Calculating multiple patient stratifications for consensus clustering
  * Subsample binary somatic mutation data (see [```subsample_sm_mat```](https://github.com/huangger/pyNBS/wiki/pyNBS.pyNBS_core.subsample_sm_mat) in [```pyNBS_core```](https://github.com/huangger/pyNBS/wiki/pyNBS.pyNBS_core))
  * Propagate subsampled data over molecular network (see [```network_propagation```](https://github.com/huangger/pyNBS/wiki/pyNBS.network_propagation.network_propagation) or [```network_kernel_propagation```](https://github.com/huangger/pyNBS/wiki/pyNBS.network_propagation.network_kernel_propagation) in [```network_propagation```](https://github.com/huangger/pyNBS/wiki/pyNBS.network_propagation))
  * Quantile normalization of network-smoothed data (see [```qnorm```](https://github.com/huangger/pyNBS/wiki/pyNBS.pyNBS_core.qnorm) in [```pyNBS_core```](https://github.com/huangger/pyNBS/wiki/pyNBS.pyNBS_core))
  * Network-regularized non-negative matrix factorization (netNMF) (see [```mixed_netNMF```](https://github.com/huangger/pyNBS/wiki/pyNBS.pyNBS_core.mixed_netNMF) in [```pyNBS_core```](https://github.com/huangger/pyNBS/wiki/pyNBS.pyNBS_core))
### 5. Consensus Clustering
  * Construct consensus patient clusters (see [```mixed_netNMF```](https://github.com/huangger/pyNBS/wiki/pyNBS.pyNBS_core.mixed_netNMF) in [```pyNBS_core```](https://github.com/huangger/pyNBS/wiki/pyNBS.pyNBS_core))
### 6. pyNBS Clustering Plots
  * Consensus co-clustering map (see [```plot_cc_map```](https://github.com/huangger/pyNBS/wiki/pyNBS.pyNBS_plotting.plot_cc_map) in [```pyNBS_plotting```](https://github.com/huangger/pyNBS/wiki/pyNBS.pyNBS_plotting))
  * Kaplan-Meier survival plots of clusters (see [```cluster_KMplot```](https://github.com/huangger/pyNBS/wiki/pyNBS.pyNBS_plotting.cluster_KMplot) in [```pyNBS_plotting```](https://github.com/huangger/pyNBS/wiki/pyNBS.pyNBS_plotting))