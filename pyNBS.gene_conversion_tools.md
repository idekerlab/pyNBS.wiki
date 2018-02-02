```gene_conversion_tools``` is a module that contains functions for constructing the Cancer Subnetwork and mapping gene names to HGNC symbols.

## Functions in this module
This module contains the following functions:
+ [```exclude_id```](https://github.com/huangger/pyNBS/wiki/pyNBS.gene_conversion_tools.exclude_id): This function is used to determine if id to be input is a valid gene name. A valid gene name should not contain parentheses or quotations or whitespace.
+ [```get_identifier_without_prefix```](https://github.com/huangger/pyNBS/wiki/pyNBS.gene_conversion_tools.get_identifier_without_prefix): Remove the naming system prefix, if there is one. 

+ [```query_constructor```](https://github.com/huangger/pyNBS/wiki/pyNBS.gene_conversion_tools.query_constructor): Construct string for bach query to MyGene.Info v3.0.0 API
+ [```query_batch```](https://github.com/huangger/pyNBS/wiki/pyNBS.gene_conversion_tools.query_batch): Function for posting batch query to MyGene.info v3.0.0 API
+ [```construct_query_map_table```](https://github.com/huangger/pyNBS/wiki/pyNBS.gene_conversion_tools.construct_query_map_table): Construct matched queries maps
+ [```filter_query_edgelist```](https://github.com/huangger/pyNBS/wiki/pyNBS.gene_conversion_tools.filter_query_edgelist): Filter edgelist to remove all genes that contain invalid query names. This function is only required if there are any invalid genes found by [```query_constructor```](https://github.com/huangger/pyNBS/wiki/pyNBS.gene_conversion_tools.query_constructor)
+ [```convert_edgelist```](https://github.com/huangger/pyNBS/wiki/pyNBS.gene_conversion_tools.convert_edgelist): Convert network edge lists. Third column is for weights if desired to pass weights forward. 
+ [```convert_custom_namelist```](https://github.com/huangger/pyNBS/wiki/pyNBS.gene_conversion_tools.convert_custom_namelist):Sometimes each node needs to be converted by its best match if there are multiple names per node. This function uses the match_table constructed earlier to convert genes to either symbol or entrez format only.
+ [```filter_converted_edgelist```](https://github.com/huangger/pyNBS/wiki/pyNBS.gene_conversion_tools.filter_converted_edgelist): Filter converted edge lists
+ [```write_edgelist```](https://github.com/huangger/pyNBS/wiki/pyNBS.gene_conversion_tools.write_edgelist): Write edgelist to file.