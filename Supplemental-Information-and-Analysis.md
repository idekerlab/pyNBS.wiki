This page will house information on supplemental notebooks in the repository

1. [Constructing the Cancer Subnetwork][CSN_notebook]
    * In this [notebook][CSN_notebook], we demonstrate how to use various collections of cancer-related genes to construct a cancer-specific subnetwork that can be used in the pyNBS algorithm to stratify patients with sparse mutational profiles. 
    * This [notebook][CSN_notebook] uses the [```gene_conversion_tools```](https://github.com/huangger/pyNBS/wiki/pyNBS.gene_conversion_tools) module to convert gene names from these various collections to a unified gene naming system.
    * Data used in this notebook can be found in [```~/Supplementary_Notebooks/Supplementary_Notebook_Data/CancerSubnetwork_Data/```](https://github.com/huangger/pyNBS/tree/master/Supplementary_Notebooks/Supplementary_Notebook_Data/CancerSubnetwork_Data).
2. pyNBS algorithm analysis
    * In this [notebook](https://github.com/huangger/pyNBS/blob/master/Supplementary_Notebooks/pyNBS%20Algorithm%20Analysis.ipynb), we use the TCGA Bladder Cancer (BLCA) cohort as the example to explore how various decisions to use different underlying data or choosing not to execute certain parts of the pyNBS algorithm will affect the final clustering results. 
    * Data used in this notebook can be found in [```Supplementary_Notebook_Data```](https://github.com/huangger/pyNBS/tree/master/Supplementary_Notebooks/Supplementary_Notebook_Data)
3. pyNBS Stochasticity and Parameter Benchmarking
    * In this [notebook](https://github.com/huangger/pyNBS/blob/master/Supplementary_Notebooks/pyNBS%20Stochasticity%20and%20Parameter%20Benchmarking.ipynb), we explore the the stochasticity of pyNBS and the effect of changing alpha and k on the survival log-rank p-value. 
    * The benchmarking results used to construct figures in this notebook can be found in [```Supplementary_Notebook_Results/Benchmark_Results```](https://github.com/huangger/pyNBS/tree/master/Supplementary_Notebooks/Supplementary_Notebook_Results/Benchmark_Results).

[CSN_notebook]: https://github.com/huangger/pyNBS/blob/master/Supplementary_Notebooks/Cancer%20Subnetwork%20Construction.ipynb