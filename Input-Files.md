# File formats
## Behavioral data
Behavioral data should be stored in a CSV file with a row of headers. The file must contain a column with the header row “Registry Code.” This column should contain the names of each subject in the analysis, and should correspond to lesion filenames (without the NiFTI extension). Other columns should contain relevant behavioral data. Since lesion size is calculated at runtime, it is not necessary to include lesion size in this file.
## Lesion files
Lesions should be in NiFTI (nii) format, and not gzipped. The location of a lesions is delineated in a file by any value greater than zero. Lesion files should all be of the same image dimensions. 
