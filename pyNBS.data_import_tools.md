## Module Description
```data_import_tools``` is a module that contains functions for loading various types of files used in the core pyNBS algorithm as well as other helper or sub-functions relating to the loading of the somatic mutation data or the molecular network.
## Functions in this module
This module contains the following functions (bolded functions are key pyNBS functions):
+ [```degree_shuffNet```](https://github.com/huangger/pyNBS/wiki/pyNBS.data_import_tools.degree_shuffNet)
+ [```filter_weighted_network```](https://github.com/huangger/pyNBS/wiki/pyNBS.data_import_tools.filter_weighted_network)
+ [```label_shuffNet```](https://github.com/huangger/pyNBS/wiki/pyNBS.data_import_tools.label_shuffNet)
+ [**```load_binary_mutation_data```**](https://github.com/huangger/pyNBS/wiki/pyNBS.data_import_tools.load_binary_mutation_data): This function helps load binary somatic mutation data into a Pandas DataFrame usable by the pyNBS algorithm. The file format required for this function can be found [here](https://github.com/huangger/pyNBS/wiki/Molecular-Network-File-Format).
+ [**```load_network_file```**](https://github.com/huangger/pyNBS/wiki/pyNBS.data_import_tools.load_network_file): This function helps load the molecular network from a text edgelist into a NetworkX Graph object usable by the pyNBS algorithm. The file format required for this function can be found [here](https://github.com/huangger/pyNBS/wiki/Somatic-Mutation-Data-File-Format).
+ [**```load_params```**](https://github.com/huangger/pyNBS/wiki/pyNBS.data_import_tools.load_params): This function is used in the command line execution of pyNBS to read and set internal parameters for the pyNBS algorithm from a pre-specified file. The file format required for this function can be found [here](https://github.com/huangger/pyNBS/wiki/Parameters-File-Format).
+ [```process_TCGA_MAF```](https://github.com/huangger/pyNBS/wiki/pyNBS.data_import_tools.process_TCGA_MAF)
