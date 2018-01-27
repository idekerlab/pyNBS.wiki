This function uses the [Lifelines](https://lifelines.readthedocs.io/en/latest/) Python package to plot a Kaplan-Meier (KM) plot of the survival profile of each patient cluster. After plotting the survival curve for each cluster, this function can also perform a multi-class log-rank test to determine if the clusters are prognostically different from one another. This function requires a file describing the overall survival of patients in the cohort to be plotted. A detailed explanation of the file format for the required survival data is described [here][surv_data_file_fmt]. 

---
  #### Function Call:
  **```cluster_KMplot(```**_```cluster_assign, clin_data_fn, delimiter='\t', lr_test=True, tmax=-1, verbose=True, **save_args```_**```)```**

  #### Parameters:  
   * **cluster_assign** (required, _pandas.Series_): A pandas Series with an index of all patients and values as the cluster assignments for each patient. The ```cluster_assign``` output from the [```consensus_hclust_hard```][cc_fxn_doc] function is generally expected here. 
   * **clin_data_fn** (required, _str_): This is a string of the file path to a valid patient survival file. See the [survival data file format page][surv_data_file_fmt] for additional details. 
   * **delimiter** (optional, _str_, _default='\t'_): Delimiter used in the [patient survival data file][surv_data_file_fmt] between columns.
   * **lr_test** (optional, _bool_, _default='True'_): Determination of whether or not to perform a multi=-variate log-rank test on the full set (over the full length) of survival curves in the resulting KM plot. If True, this function will return the p-value of the log-rank test and add it to the title of the plot, otherwise, only the plot will be generated. 
   * **tmax** (optional, _int_, _default=-1_): The number of days to cut off the KM plot display. The default (-1) shows the full length of all survival data, otherwise, tmax should be a positive integer. Making a shorter ```tmax``` will not affect the log-rank test p-values. 
   * **verbose** (optional, _bool_, _default=True_): Verbosity flag to report intermediate results (such as the log-rank p-value) and indicate when the function is done running.
   * **\*\*save_args** (optional, _dict_, _default=None_): Dictionary of strings for saving results.
     * ```save_args['outdir']```: A string containing the directory path of which to save the KM plot. If this parameter is given within **save_args, the function will automatically write the KM plot as a .png to this location.
     * ```save_args['job_name']```: A string containing a file prefix for the KM plot saved in ```save_args['outdir']```. Otherwise the base file name will default to ```KM_plot.png```. The `job_name` will also show up in the title of the plot.

  #### Returns:
   * **p** (_float_): If the parameter for ```lr_test``` is True, then the function will return the p-value of the log-rank test performed. Otherwise, the function will return nothing.

---
##### Additional notes about this function:
This function is only currently produces .png files. Other image file extensions are not currently supported.


[cc_fxn_doc]: https://github.com/huangger/pyNBS/wiki/pyNBS.consensus_clustering.consensus_hclust_hard
[cmap_fxn_doc]: https://github.com/huangger/pyNBS/wiki/pyNBS.pyNBS_plotting.cluster_color_assign
[NBS_single_fxn_doc]: https://github.com/huangger/pyNBS/wiki/pyNBS.pyNBS_single.NBS_single
[surv_data_file_fmt]: https://github.com/huangger/pyNBS/wiki/Patient-Survival-Data-File-Format