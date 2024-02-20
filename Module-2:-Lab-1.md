## Sassafras Genome Assembly Pipeline

### Step 1: Convert BAM to Fastq
```
bedtools bamtofastq -i m84109_240206_204137_s2.hifi_reads.bc2017.bam -fq sassafras_HiFI_reads.fq
```

### Step 2: QC of Hifi Data

### Stem 3: Genome Assembly with Hifi Data (No Hi-C)