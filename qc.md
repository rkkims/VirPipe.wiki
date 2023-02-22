```console
virpipe qc --image IMAGE --prefix PREFIX [--outdir OUTDIR] [--resume] --platform [{illumina,nanopore}] --fastq FASTQ [--fastq2 FASTQ2] [--nanopore-min-read-quality 8] [--nanopore-min-read-length 200]
```

The task `qc` is for producing a quality control report for input reads.

# Employed tools
- Nanopore: [NanoPlot](https://github.com/wdecoster/NanoPlot)
- Illumina: [FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/) and [MultiQC](https://multiqc.info/)

# Options

`--nanopore-min-read-quality`
`--nanopore-min-read-length`