This function is a helper function used to construct a [somatic mutation data file](https://github.com/huangger/pyNBS/wiki/Somatic-Mutation-Data-File-Format) usable by pyNBS from the mutation annotation file (MAF) file format from The Broad Institute's Firehose.

---
  #### Function Call:
  **```process_TCGA_MAF(```**_```maf_file, save_path, filetype='matrix', gene_naming='Symbol', verbose=False```_**```)```**

  #### Parameters:  
   * **maf_file** (required, _str_): File path to the to-be-processed TCGA MAF file.
   * **save_path** (required, _str_): File path to save where the converted mutation file. 
   * **filetype** (optional, _str_, default='matrix'): File type to  be converted to. The function can produce 2 types of filetypes: ```matrix``` and ```list```. ```Matrix``` is a full samples-by-genes binary csv, ```list``` is a sparse representation of ```matrix```.
   * **gene_naming** (optional, _str_, default='Symbol'): Gene naming in MAF file. There are two options: ```Symbol``` and ```Entrez```. ```Symbol``` stands for "Hugo_Symbol" and ```Entrez``` stands for "Entrez_gene_Id". 

   * **verbose** (optional, _bool_, default=False): Verbosity flag for reporting on function progress.
  #### Returns:
   * **None** 
