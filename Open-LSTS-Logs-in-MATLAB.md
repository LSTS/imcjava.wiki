# Procedure

To view and edit LSTS log files (usually Data.lsf.gz) in MATLAB, you need to convert the data into a human-readable log format (LLF). Please contact LSTS to request a script that allows loading LLF files into MATLAB structures.

## 1 - Building binary

Inside imcjava folder

* ant lsf2llf

Convert LSF to LLF files

* Run lsf2llf inside log folder
 
## 2 - Using jar

Inside imcjava folder

* java -jar dist/lsf2llf.jar _PATH-TO-LOG_/Data.lsf.gz




