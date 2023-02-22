```console
virpipe assemble [-h] --image IMAGE --prefix PREFIX [--outdir OUTDIR] \
                        [--resume] --platform [{illumina,nanopore}] \
                        --fastq FASTQ [--fastq2 FASTQ2] \
                        [--assembly-tool [{spades,megahit,canu,flye}]] \
                        [--min-contig-length 600]
```

The task `assemble` is for 

# Employed tools
- Nanopore: [Flye](https://github.com/fenderglass/Flye), [MEGAHIT](https://github.com/voutcn/megahit), [Canu](https://github.com/marbl/canu)
- Illumina: [Spades](https://cab.spbu.ru/software/spades/)

# Options
- `--assembly-tool`: (choices: flye, megahit, canu, spades)
- `--min-contig-length`: (Int, default 600)