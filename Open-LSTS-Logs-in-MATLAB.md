# Procedure

## 1 - Building binary

Inside imcjava folder

* ant lsf2llf

Untar log files to get LSF. Assuming Data.lsf.gz,

* cd _PATH_TO_LOG_
* gunzip Data.lsf.gz

Convert LSF to LLF files

* Run lsf2llf in log folder
 

## 2 - Using jar

Inside imcjava folder

* java -jar dist/lsf2llf.jar _PATH_TO_LOG_/Data.lsf.gz




