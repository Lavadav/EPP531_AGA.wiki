## RepeatModeler and RepeatMasker
### Dependencies Needed
1. Prerequisites: Perl 5.8.0 or higher, Python 3.
2. Databases: [Dfam](https://dfam.org/home), [Repbase](https://www.girinst.org/repbase/)

### 1. Building Database
```
/pickett_shared/software/RepeatModeler-2.0.3/BuildDatabase -name Redbud -engine ncbi Redbud_Genome_Hap2.fasta
```
### 2. RepeatModeler
```
/pickett_shared/software/RepeatModeler-2.0.3/RepeatModeler -pa 3 -engine ncbi -database Redbud 2>&1 | tee 00_Redbud_repeatmodeler.log
```