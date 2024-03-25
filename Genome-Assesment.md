## 6. BUSCO Analysis
```
mkdir Busco
cd Busco
```

### Symbolically link the fasta file to the current directory
```
ln -s <path to file.fasta> .
```

### Check if BUSCO is loaded by singualirity
```
singularity exec -B $PWD /sphinx_local/images/ezlabgva-busco-v5.6.1_cv1.img busco --help
```

### Run BUSCO
```
singularity exec -B $PWD /sphinx_local/images/ezlabgva-busco-v5.6.1_cv1.img busco -i Genome.fasta -m genome -l embryophyta -c 5 -o busco_results
```

