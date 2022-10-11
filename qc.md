```console
virpipe qc --platform [nanopore|illumina] --prefix (String) --x (Path)
```
- input: input read file in `.fastq` format
- output: QC report for the input reads

The subcommand `qc` is for producing quality control report for input reads.

# Employed tools
- Nanopore: [NanoPlot](https://github.com/wdecoster/NanoPlot)
- Illumina: [FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/) and [MultiQC](https://multiqc.info/)

# Options

`qc` subcommand has no subcommand-specific option.