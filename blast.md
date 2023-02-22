```console
virpipe blast --image IMAGE --prefix PREFIX [--outdir OUTDIR] \
                     [--resume] --fasta FASTA \
                     --blast-db [BLAST_DB] [--min-evalue 1.0e-5] \
                     [--min-blast-aln-len 100 \
                     --taxonomizr-db [TAXONOMIZR_DB]
```

The task `blast` is for

# Employed tools
[BLAST](https://www.ncbi.nlm.nih.gov/BLAST/), [taxonomizr](https://github.com/sherrillmix/taxonomizr)

# Options
- `--blast-db`: (Path)
- `--min-evalue`: (String, default 1.0e-5)
- `--min-blast-aln-len`: (Int, default 100)
- `--taxonomizr-db`: (File)