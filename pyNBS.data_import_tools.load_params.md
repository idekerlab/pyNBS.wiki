This function loads any non-default optional parameters that may be used in the pyNBS pipeline.

---
  #### Function Call:
  **```load_params(```**_```params_file=None```_**```)```**

  #### Parameters:  
   * **params_file** (optional, _str_, default=None):  Path to parameter file which allows user to specify non-default optional parameters. See [Parameters File Format](https://github.com/huangger/pyNBS/wiki/Parameters-File-Format) for formatting details. If no file is given, all default values will be set. If only some parameters are given in parameter file, default values will be used for all other parameters. Full parameter documentation is given in [pyNBS parameters page](https://github.com/huangger/pyNBS/wiki/pyNBS-Parameters).

  #### Returns:
   * **run_pyNBS_params** (_dictionary_):  Dictionary contains all non-default optional parameters set by the user.

