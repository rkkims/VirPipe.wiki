```console
virpipe map --image IMAGE --prefix PREFIX [--outdir OUTDIR] [--resume] --platform [{illumina,nanopore}] --fastq FASTQ [--fastq2 FASTQ2] [--ref [REF ...]] [--dir-ref [DIR_REF]] [--min-avg-dep 1.0]
```

The task `map` is for mapping input reads onto given reference sequence(s). Reference(s) can be given as fasta files or a directory containing fasta files. Output files include 

# Employed tools
[Minimap2](https://github.com/lh3/minimap2), 
[Bamcov](https://github.com/fbreitwieser/bamcov), 
[Qulimap](http://qualimap.conesalab.org/)

# Options
- `--ref`: (File) Reference sequence(s) in FASTA format. Multiple files can be given by delimiting them with a blank. For example, `--ref virus1.fasta virus2.fasta`
- `--dir-ref`: (Directory) Reference sequence(s) given as a directory. All .fasta and .fa files under this directory will be given as references.
- `--min-avg-dep`: (Float, default 1.0) 
