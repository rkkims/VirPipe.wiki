```console
virpipe polish --image IMAGE --prefix PREFIX [--outdir OUTDIR] \
                      [--resume] --fasta FASTA --reads READS
```
- input: FASTA file containing contigs
- output: FASTA file containing polished contigs

# Employed tools
[Racon](https://github.com/fenderglass/Flye), [Medaka](https://github.com/voutcn/megahit)

# Options

- `--tool`, `-t`: (choices: racon, medaka)
- `--reads`: (Path)