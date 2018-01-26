This is a helper function that performs row-wise quantile normalization on a data matrix. The code for this function was adapted from this [GitHub code](https://github.com/ShawnLYU/Quantile_Normalize/blob/master/quantile_norm.py) which uses an implementation described originally [here](https://en.wikipedia.org/wiki/Quantile_normalization). This step typically follows the network propagation step in the NBS algorithm. The general steps performed by this quantile normalization function is as follows:

**Steps to construct quantile normalized data:**
1. Rank each gene's value (columns) for each patient (rows).
2. Average the value of each column and assign a rank to each averaged value for each gene.
3. Replace the rank values of each column for each row with the associated average value for each rank from (2) for each row.

---
  #### Function Call:
  **```qnorm(```**_```data```_**```)```**

  #### Parameters:  
   * **data** (required, _pandas.DataFrame_): A patients-by-genes pandas DataFrame that contains either the binary or propagated somatic mutation profiles of patients to be quantile normalized. 

  #### Returns:
   * **qnorm_data** (_pandas.DataFrame_): The quantile normalized patients-by-genes pandas ```data``` DataFrame.

---
##### Additional notes about this function:
This function is not required to perform the NBS algorithm specifically, but this function is called within the [```NBS_single```][NBS_single_fxn_doc] function. The quantile normalization step can be skipped in the [```NBS_single```][NBS_single_fxn_doc] function by setting ```'qnorm_data'``` to ```'False'``` in the ```**kwargs``` dictionary.

[NBS_single_fxn_doc]: https://github.com/huangger/pyNBS/wiki/pyNBS.pyNBS_single.NBS_single