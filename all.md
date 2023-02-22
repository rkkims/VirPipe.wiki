```console
virpipe all --image IMAGE --prefix PREFIX [--outdir OUTDIR] \
                   [--resume] --platform [{illumina,nanopore}] \
                   --fastq FASTQ [--fastq2 FASTQ2] \
                   [--save-preprocessed] [--save-host-removed] \
                   [--illumina-min-read-quality 8] \
                   [--nanopore-min-read-quality 8] \
                   [--nanopore-min-read-length 200] \
                   [--host-genome [HOST_GENOME]] \
                   [--ref [REF ...]] [--dir-ref [DIR_REF]] \
                   [--save-map-bam] [--min-avg-cov 1.0] \
                   [--kraken2-confidence-threshold 0.1] \
                   [--kraken2-db [KRAKEN2_DB]] \
                   [--centrifuge-db [CENTRIFUGE_DB]] \
                   [--assembly-tool [{spades,megahit,canu,flye}]] \
                   [--min-contig-length 600] [--reads READS] \
                   [--blast-db [BLAST_DB]] [--min-evalue 1.0e-5] \
                   [--min-blast-aln-len 100] \
                   [--taxonomizr-db [TAXONOMIZR_DB]] \
                   [--skip-qc] [--skip-preprocess] \
                   [--skip-remove-host] [--skip-map] \
                   [--skip-classify-taxonomy] [--skip-assemble] \
                   [--skip-polish] [--skip-blast] [--do-zoonotic-rank]
```

**or**

```console
virpipe all --image IMAGE --prefix PREFIX [--outdir OUTDIR] \
                   [--resume] --platform [{illumina,nanopore}] \
                   --fastq FASTQ [--fastq2 FASTQ2] \
                   [--args-from-file [ARGS_FROM_FILE]]
```

The task `all` executes all tasks available in VirPipe in a reasonable order.

# Workflow
Below is the workflow diagram showing what tasks are executed in which order.


<img src="https://github.com/KijinKims/VirPipe/blob/master/img/workflow_figure.png" width="500">

# Options
- `--save-preprocessed`: (Boolean) The flag to indicate whether preprocessed FASTQ will be saved in the output directory.
- `--save-host-removed`: (Boolean) The flag to indicate whether host-removed FASTQ will be saved in the output directory.
- `--save-map-bam`: (Boolean) The flag to indicate whether intermediate BAM files generated during `map` task will be saved in the output directory.
- `--skip-*`: (Boolean) The flag to indicate whether the specified task will be skipped.
- `--do-zoonotic-rank`: (Boolean) The flag to indicate whether the task `zoonotic-risk` will be skipped. As a default, the task `zoonotic-risk` is skipped because of too long processing time.