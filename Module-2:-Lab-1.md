## Sassafras Genome Assembly Pipeline

### Step 1: Convert BAM to Fastq
```
bedtools bamtofastq -i m84109_240206_204137_s2.hifi_reads.bc2017.bam -fq sassafras_bedtools_HiFI_reads.fq
```
or
```
samtools bam2fq m84109_240206_204137_s2.hifi_reads.bc2017.bam > sassafras_samtools_HiFI_reads.fq
```

### Step 2: QC of Hifi Data
Put the following in your bash script:
```
export PATH=$PATH:/pickett_shared/software/apptainer_unprivileged/bin/
```
Apply the change:
```
source ~/.bashrc
```
Test Longqc
```
apptainer exec -B $PWD /sphinx_local/images/longqc_latest.sif* longQC.py --version
```
Run LongQC
```
apptainer exec -B $PWD /sphinx_local/images/longqc_latest.sif* longQC.py sampleqc -x pb-hifi -p 10 -o longqc_out/ m84109_240206_204137_s2.hifi_reads.bc2017.bam
```

### Stem 3: Genome Assembly with Hifi Data (No Hi-C)