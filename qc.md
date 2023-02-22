```console
virpipe qc --image IMAGE --prefix PREFIX [--outdir OUTDIR] \
                  [--resume] --platform [{illumina,nanopore}] \
                  --fastq FASTQ [--fastq2 FASTQ2] \
                  [--nanopore-min-read-quality 8] \
                  [--nanopore-min-read-length 200]
```

The task `qc` is for producing a quality control report for input reads.

# Employed tools
- Nanopore: [NanoPlot](https://github.com/wdecoster/NanoPlot)
- Illumina: [FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/), [MultiQC](https://multiqc.info/)

# Options

- `--nanopore-min-read-quality`: (Int, default 8) For nanopore reads, QC statistics are calculated only with the reads over this quality score.
- `--nanopore-min-read-length`: (Int, default 200) For nanopore reads, QC statistics are calculated only with the reads over this read length.