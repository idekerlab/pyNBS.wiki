This function is used to determine if id to be input is a valid gene name. A valid gene name should not contain parentheses or quotations or whitespace. This function also optionally removes strings that is not desired in the input. This function is a helper function of [```query_constructor```](https://github.com/huangger/pyNBS/wiki/pyNBS.gene_conversion_tools.query_constructor)

---
  #### Function Call:
  **```exclude_id(```**_```name, bad_prefixes=None```_**```)```**

  #### Parameters:  
   * **name** (required, _str_): A string of interest to be checked by the function.
   * **bad_prefixes** (optional, _str_, default=None): Prefix that is not desired in the input name. 
  #### Returns:
   * **valid_name** (_str_): A string that is a valid gene name and does not include undesired string. 