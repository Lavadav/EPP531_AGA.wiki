## 10. 3D-DNA

### Create new folder
```
mkdir 3D-DNA
cd 3D-DNA
```

### Link the Fasta and Juicer output.
```
ln -s Path_to/Juicer/aligned/merged_nodups.txt .
ln -s Path_to/Juicer/references/*fasta .
```

### Load Parallel
```
spack load /acgsl7y
```


