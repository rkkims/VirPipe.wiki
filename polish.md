```console
virpipe polish --image IMAGE --prefix PREFIX [--outdir OUTDIR] \
                      [--resume] --fasta FASTA --reads READS
```

The task `polish` is for correcting errors in contigs assembled from nanopore reads using the reads again. VirPipe polishes contigs with the combination of Racon and Medaka.

# Used tools
[Racon](https://github.com/fenderglass/Flye), [Minimap2](https://github.com/lh3/minimap2), [Medaka](https://github.com/voutcn/megahit)

# Options

- `--reads`: (File) FASTQ file containing nanopore reads. It should be the same with the reads assembled into contigs.