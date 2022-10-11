```console
virpipe assembly --platform [nanopore|illumina] --prefix (String) --x (Path) [--tool (flye|megahit|canu|spades)
```
- input: input read file in `.fastq` format
- output: FASTA file containing contigs

The subcommand `qc` is for producing quality control report for input reads.

# Employed tools
- Nanopore: [Flye](https://github.com/fenderglass/Flye), [MEGAHIT](https://github.com/voutcn/megahit), [Canu](https://github.com/marbl/canu)
- Illumina: [Spades](https://cab.spbu.ru/software/spades/)

# Options
## Optional
- `--tool` or `-t`: (choices: flye, megahit, canu, spades)