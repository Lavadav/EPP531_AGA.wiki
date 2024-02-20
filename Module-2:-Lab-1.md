## Sassafras Genome Assembly Pipeline

### Step 1: QC of Hifi Data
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
apptainer exec -B $PWD /sphinx_local/images/longqc_latest.sif* longQC.py sampleqc -x pb-hifi -p 3 -o longqc_out/ m84109_240206_204137_s2.hifi_reads.bc2017.bam
```

### Step 2: Convert BAM to Fastq
```
bedtools bamtofastq -i m84109_240206_204137_s2.hifi_reads.bc2017.bam -fq sassafras_bedtools_HiFI_reads.fq
```
or
```
samtools bam2fq m84109_240206_204137_s2.hifi_reads.bc2017.bam > sassafras_samtools_HiFI_reads.fq
```

### Stem 3: QC of Hi-C Data 
Load FastQC
```
spack load fastqc
```
Run FastQC on Hi-C Files
```
fastqc *fastq.gz -o Hi-C_fastqc
```

### Step 4: Genome Assembly with Hifi Data (No Hi-C)
```
/sphinx_local/software/hifiasm/hifiasm \
-o Sassafras_V1.0_no_Hi-C \
-t 4
--hg-size 800m \
sassafras_samtools_HiFI_reads.fq
```

### Step 5: Genome Assembly with Hifi + Hi-C Data
```
/sphinx_local/software/hifiasm/hifiasm \
-o Sassafras_V1.0_with_Hi-C \
-t 4
--hg-size 800m \
--h1 salbidum01_1334141_S3HiC_R1.fastq.gz
--h2 salbidum01_1334141_S3HiC_R2.fastq.gz
sassafras_samtools_HiFI_reads.fq
```
