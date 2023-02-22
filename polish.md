```console
virpipe polish --image IMAGE --prefix PREFIX [--outdir OUTDIR] \
                      [--resume] --fasta FASTA --reads READS
```
- input: FASTA file containing contigs
- output: FASTA file containing polished contigs

# Employed tools
[Racon](https://github.com/fenderglass/Flye), [Minimap2](https://github.com/lh3/minimap2), [Medaka](https://github.com/voutcn/megahit)

# Options

- `--reads`: (File)