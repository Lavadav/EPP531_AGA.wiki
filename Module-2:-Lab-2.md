# Hifiasm Assembly 

## 1. Convert Hifiasm output to FASTA file
```
# convert gfa to fasta - primary haplotype
awk '/^S/{print ">"$2;print $3}' \
Sassafras_V1.0_with_Hi-C_30X.hic.hap1.p_ctg.gfa\
> Sassafras_V1.0_with_Hi-C_30X.hic.hap1.p_ctg.fasta

# convert gfa to fasta - alternative haplotype
awk '/^S/{print ">"$2;print $3}' \
Sassafras_V1.0_with_Hi-C_30X.hic.hap2.p_ctg.gfa\
> Sassafras_V1.0_with_Hi-C_30X.hic.hap2.p_ctg.fasta
```

## 2. Generate stats for the Hifiasm assembly
```
/sphinx_local/software/bbmap/stats.sh -Xmx20g \
in=Sassafras_V1.0_with_Hi-C_30X.hic.hap1.p_ctg.fasta \
> Sassafras_V1.0_with_Hi-C_30X.hic.hap1.p_ctg.stats.txt

/sphinx_local/software/bbmap/stats.sh -Xmx20g \
in=Sassafras_V1.0_with_Hi-C_30X.hic.hap2.p_ctg.fasta \
> Sassafras_V1.0_with_Hi-C_30X.hic.hap2.p_ctg.stats.txt
```
### Notes on Bbmap stats
1. N/L50
2. N/L90

## 3. Troubleshooting with (-s) and (-u) parameters
```
/sphinx_local/software/hifiasm/hifiasm \
-o Sassafras_V1.0_with_Hi-C \
-t 3 \
-s (<0.55) \
-u \
--hg-size 800m \
--h1 salbidum01_1334141_S3HiC_R1.fastq.gz \
--h2 salbidum01_1334141_S3HiC_R2.fastq.gz \
sassafras_samtools_HiFI_reads.fq
```