```console
virpipe classify-taxonomy --image IMAGE --prefix PREFIX \
                                 [--outdir OUTDIR] [--resume] \
                                 --platform [{illumina,nanopore}] \
                                 --fastq FASTQ [--fastq2 FASTQ2] \
                                 [--kraken2-confidence-threshold 0.1] \
                                 [--kraken2-db [KRAKEN2_DB]] \
                                 [--centrifuge-db [CENTRIFUGE_DB]]
```
The task `classify-taxonomy` is 

# Employed tools
- Nanopore: [Centrifuge](https://ccb.jhu.edu/software/centrifuge/)
- Illumina: [Kraken2](https://ccb.jhu.edu/software/kraken2/)
- [Krona](https://github.com/marbl/Krona), [MetaComp](https://github.com/seninp-bioinfo/MetaComp)

# Options
- `--kraken2-confidence-threshold`: (Float, default 0.1) 
- `--kraken2-db`: (Directory) 
- `--centrifuge-db `: (Path) 