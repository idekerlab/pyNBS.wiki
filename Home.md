# pyNBS: A Python implementation for network-based stratification of tumor mutations
Welcome to the documentation homepage for pyNBS. This wiki will explain in detail all of the modules and functions available in pyNBS as well as describe how to execute the pyNBS code from the command line. pyNBS walkthroughs using Jupyter notebooks can be found in the ```Examples/``` folder in the repository.

## pyNBS Overview
pyNBS is a Python 2.7 implementation of the network-based stratification (NBS) algorithm formerly described by Hofree et al. [(Nature Methods 2013)](https://www.nature.com/articles/nmeth.2651). The NBS algorithm leverages information from molecular interaction networks to guide the stratification of tumor somatic mutation profiles into clinically relevant subtypes. Tumor somatic mutation profiles are generally quite sparse, and clustering tumors based only on this information has proven to be difficult due to their genomic heterogeneity between samples. The NBS algorithm attempts to address the challenges of stratifying sparse binary somatic mutation profiles by using a consensus clustering framework and molecular network information to aggregate samples with mutations in genes near one another in the molecular network. The underlying assumption driving NBS is that the same exact genes do not need to be disrupted to drive cancer, but rather simply genes involved in the same pathways and molecular mechanisms need to be disrupted to give rise to cancer. pyNBS adapts the original Matlab code provided by Hofree et al in 2013 into Python while improving the transparency, modularity, and flexibility of the algorithm.

## Running pyNBS

## The pyNBS Algorithm
The following list is a step-by-step list of the key steps in the NBS algorithm. For additional details of each step, please refer to the function description of the linked module page. These steps closely reflect the individual steps described in the Jupyter Notebook walkthroughs of pyNBS.

### 1. Loading pyNBS required files
  * Load somatic mutation data (see ```load_binary_mutation_data()``` in [```data_import_tools```](https://github.com/huangger/pyNBS/wiki/data_import_tools))
  * Load molecular network (see ```load_network_file()``` in [```data_import_tools```](https://github.com/huangger/pyNBS/wiki/data_import_tools))

### 2. Pre-computing regularization network*
  * Compute regularization network graph laplacian (see ```network_inf_KNN_glap()``` in [```pyNBS_core```](https://github.com/huangger/pyNBS/wiki/pyNBS_core))
### 3. Pre-computing network propagation influence matrix*
  * Compute random-walk based influence of all genes to all other genes (see ```network_propagation()``` in [```network_propagation```](https://github.com/huangger/pyNBS/wiki/network_propagation))
### 4. Calculating multiple patient stratifications for consensus clustering
  * Subsample binary somatic mutation data (see ```subsample_sm_mat()``` in [```pyNBS_core```](https://github.com/huangger/pyNBS/wiki/pyNBS_core))
  * Propagate subsampled data over molecular network (see ```network_propagation()``` or ```network_kernel_propagation()``` in [```network_propagation```](https://github.com/huangger/pyNBS/wiki/network_propagation))
  * Quantile normalization of network-smoothed data (see ```qnorm()``` in [```pyNBS_core```](https://github.com/huangger/pyNBS/wiki/pyNBS_core))
  * Network-regularized non-negative matrix factorization (netNMF) (see ```mixed_netNMF()``` in [```pyNBS_core```](https://github.com/huangger/pyNBS/wiki/pyNBS_core))
### 5. Consensus Clustering
  * Construct consensus patient clusters (see ```mixed_netNMF()``` in [```pyNBS_core```](https://github.com/huangger/pyNBS/wiki/pyNBS_core))
### 6. pyNBS Clustering Plots
  * Consensus co-clustering map (see ```plot_cc_map()``` in [```pyNBS_plotting```](https://github.com/huangger/pyNBS/wiki/pyNBS_core))
  * Kaplan-Meier survival plots of clusters (see ```cluster_KMplot()``` in [```pyNBS_plotting```](https://github.com/huangger/pyNBS/wiki/pyNBS_core))

## Supplementary Notebooks
1. Constructing the Cancer Subnetwork
    * Uses the [```gene_conversion_tools```](https://github.com/huangger/pyNBS/wiki/gene_conversion_tools) module
2. pyNBS algorithm analysis

## Miscellaneous Modules
1. Gene naming system conversions <br>
    Modules: [gene_conversion_tools](https://github.com/huangger/pyNBS/wiki/gene_conversion_tools)
## [pyNBS Parameters](https://github.com/huangger/pyNBS/wiki/pyNBS-Parameters)

## [pyNBS Command Line Execution](https://github.com/huangger/pyNBS/wiki/pyNBS-Command-Line-Execution)