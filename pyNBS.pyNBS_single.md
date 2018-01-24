```pyNBS_single``` is a single-function module that wraps many of the functions from [```pyNBS_core```](https://github.com/huangger/pyNBS/wiki/pyNBS.pyNBS_core) to perform a single iteration of the pyNBS algorithm. It's outputs can be compiled into a list for use by the [```consensus_cluster```](https://github.com/huangger/pyNBS/wiki/pyNBS.pyNBS_core) set of actions from within the contains functions for executing many of the key internal steps used in the pyNBS algorithm. This module is wrapped by the [```pyNBS_single```](https://github.com/huangger/pyNBS/wiki/pyNBS.pyNBS_single.pyNBS_single) function.

## Functions in this module
This module contains the following functions (bolded functions are key pyNBS functions):

+ [**```mixed_netNMF```**](https://github.com/huangger/pyNBS/wiki/pyNBS.pyNBS_core.mixed_netNMF): This is the main function that performs the network-regularized non-negative matrix factorization (netNMF) at the center of the pyNBS algorithm.

+ [```mixed_netNMF_debug```](https://github.com/huangger/pyNBS/wiki/pyNBS.pyNBS_core.mixed_netNMF_debug): This is the same function as [```mixed_netNMF```](https://github.com/huangger/pyNBS/wiki/pyNBS.pyNBS_core.mixed_netNMF) with the exception that this function reports many more internal variables that can be tracked during the multiplicative update steps of [```mixed_netNMF```](https://github.com/huangger/pyNBS/wiki/pyNBS.pyNBS_core.mixed_netNMF).

+ [**```network_inf_KNN_glap```**](https://github.com/huangger/pyNBS/wiki/pyNBS.pyNBS_core.network_inf_KNN_glap): This function constructs a K-nearest neighbors network using a network's influence matrix (not to be confused with the "network kernel" from random-walk network propagation). The graph laplacian of the network constructed by this function is used as the regularizer in [```mixed_netNMF```](https://github.com/huangger/pyNBS/wiki/pyNBS.pyNBS_core.mixed_netNMF).

+ [```qnorm```](https://github.com/huangger/pyNBS/wiki/pyNBS.pyNBS_core.qnorm): This is a helper function that performs quantile normalization (row-wise) on a given pandas DataFrame.

+ [**```subsample_sm_mat```**](https://github.com/huangger/pyNBS/wiki/pyNBS.pyNBS_core.subsample_sm_mat): This function is used for subsampling the binary somatic mutation data in the context of the genes in the given molecular network. This function returns a reduced binary somatic mutation matrix for pyNBS.
