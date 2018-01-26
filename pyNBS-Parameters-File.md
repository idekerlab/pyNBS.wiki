# Parameter File Format
The parameter configuration file is a 2-column comma-separated text file where the first column is the parameter name, and the second column is the parameter value. The delimiter for this file must be a comma.

### Notes about the parameter file:
 - The usage of this parameter file will be for the [command line script]() execution of pyNBS.
 - This file will be read in by the [```load_parameter_file```]() function.
 - If no parameter file path is given, default parameters will be set instead (see documentation for details and default values). 
 - Blank lines and lines starting with "#" will be ignored.
 - The parameter file may include as many or as few of the parameters from the pyNBS overall parameter space (see all possible parameters below). For examples of two parameter files see: ```./OV_run_pyNBS_Hofree_params.csv``` VS ```./run_pyNBS_default_params.csv```

An excerpt of the the full default parameters file is given below:  
```
################################  
#   Overall pyNBS parameters   #  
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

# Parameter details
All parameters that can be edited by this file are described below. For additional details of each parameter, please see the linked function.

#### Overall pyNBS parameters
* **verbose** (_bool_, _default=True_)
* **job_name** (_str_, _default = ‘pyNBS’_)
* **outdir** (_str_,_default = ‘./Results/’_)
#### Data Loading Parameters
* **net_filedelim** (_str_, _default='\t'_): Delimiter used in network file between columns. This parameter is the ```delimiter``` parameter in [```load_network_file```](https://github.com/huangger/pyNBS/wiki/pyNBS.data_import_tools.load_network_file). 
* **mut_filetype** (_str_, _default= 'matrix'_): File structure of binary mutation data. There are two options: matrix or list. This parameter is used by [```load_binary_mutation_data```](https://github.com/huangger/pyNBS/wiki/pyNBS.data_import_tools.load_binary_mutation_data).
* **mut_filedelim** (_str_, default= ','): Delimiter used in binary mutation file. This parameter is used by [```load_binary_mutation_data```](https://github.com/huangger/pyNBS/wiki/pyNBS.data_import_tools.load_binary_mutation_data).
* **degree_preserved_shuffle** (_bool_,default=False)
* **node_label_shuffle** (_bool_, default=False)

#### K-Nearest Neighbors Network Construction Parameters (Used in network-regularized NMF)
#### Data Subsampling Parameters
#### Network Propagation Parameters
#### Network-Regularized NMF Decomposition Parameters
#### Consensus Clustering Parameters
#### Cluster Survival Analysis Parameters
