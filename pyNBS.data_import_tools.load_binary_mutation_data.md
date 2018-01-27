This function loads binary mutation data from a file. The binary mutation data can be in either ```matrix``` or ```list``` format. See [Somatic Mutation Data File Format][sm_data_file_fmt] for details on mutation data format. The resulting DataFrame constructed by this function will be used throughout the pyNBS algorithm.

---
  #### Function Call:
  **```load_binary_mutation_data(```**_```filename, filetype='list', delimiter='\t', verbose=True```_**```)```**

  #### Parameters:  
   * **filename** (required, _str_): Path to [binary mutation matrix file][sm_data_file_fmt]. May be a csv or 2-column list where each line is a sample and the gene mutated separated by a common delimiter.
   * **filetype** (optional, _str_, default='list'): File structure of binary mutation data. There are two options: ```matrix``` or ```list```. See [Somatic Mutation Data File Format](https://github.com/huangger/pyNBS/wiki/Somatic-Mutation-Data-File-Format) for details on mutation data format.
   * **delimiter** (optional, _str_, _default='\t'_): Delimiter used in [binary mutation file][sm_data_file_fmt].
   * **verbose** (optional, _bool_, default=False): Verbosity flag for reporting on function progress.
  #### Returns:
   * **binary_mat** (_Pandas.DataFrame_):  Pandas DataFrame of binary mutation matrix with header. Rows are samples/patients, columns are genes.


[sm_data_file_fmt]: https://github.com/huangger/pyNBS/wiki/Somatic-Mutation-Data-File-Format