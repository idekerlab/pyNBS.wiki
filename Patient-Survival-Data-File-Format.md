The patient survival data file is a five-column csv file. The first column represents the TCGA patient ID, and the following columns are vital_status, days_to_death, days_to_last_followup and overall_survival. The following table is a small excerpt of a patient survival data file:  


```
              vital_status    days_to_death    days_to_last_followup    overall_survival
TCGA-2F-A9KT    0               0                2991                     2991
TCGA-4Z-AA7M    0               0                405                      405
TCGA-4Z-AA7Q    1               510              0                        510
TCGA-4Z-AA84    0               0                460                      460
TCGA-4Z-AA89    0               0                1029                     1029

```
All patient survival data used on our examples can be found [here](https://github.com/huangger/pyNBS/tree/master/Examples/Example_Data/Clinical_Files). 