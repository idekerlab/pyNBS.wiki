This function construct a valid "Hlist" from a folder containing multiple H matrices for  [```concensus_hclust_hard```](https://github.com/huangger/pyNBS/wiki/pyNBS.consensus_clustering.consensus_hclust_hard) to use. 

---
  #### Function Call:
  **```Hlist_constructor_from_folder(```**_```folder, ext='.csv', normalize_H=False, verbose=False```_**```)```**

  #### Parameters:  
   * **folder** (required, _str_): File directory in which the "H matrices" are saved. 
   * **ext** (optional, _str_, _default='.csv'_): File extension of the saved "H matrices" in folder.
   * **normalize_H** (optional, _bool_, default=False): Determines whether or not to normalize H matrices. Normalization of H matrices is only needed if it has not been done in [```mixed_netNMF```](https://github.com/huangger/pyNBS/wiki/pyNBS.pyNBS_core.mixed_netNMF) decomposition step. 
   * **verbose** (optional, _bool_, _default=False_): Verbosity flag for reporting on function progress.
   
     
  #### Returns:
   * **Hlist** (_list_): A list of "H matrices" that can be further used by [```consensus_hclust_hard```](https://github.com/huangger/pyNBS/wiki/pyNBS.consensus_clustering.consensus_hclust_hard) function. __Hlist__ should be the same as that produced from [```mixed_netNMF```](https://github.com/huangger/pyNBS/wiki/pyNBS.pyNBS_core.mixed_netNMF) function. Each "H matrix" is a Pandas DataFrame of size p by k, where p is the number of patients and k is the number of clusters.
