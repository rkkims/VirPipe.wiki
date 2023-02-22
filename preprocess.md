```console
virpipe preprocess --image IMAGE --prefix PREFIX [--outdir OUTDIR] \
                          [--resume] --platform [{illumina,nanopore}] \
                          --fastq FASTQ [--fastq2 FASTQ2] \
                          [--illumina-min-read-quality 8] \
                          [--nanopore-min-read-quality 8] \
                          [--nanopore-min-read-length 200]
```

The task `preprocess` is for filtering input reads depending on their quality or read length and trimming adapter sequences.

# Used tools
- Nanopore: [Nanofilt](https://github.com/wdecoster/nanofilt)
- Illumina: [PrinSeq](https://prinseq.sourceforge.net/), [Trimmomatic](http://www.usadellab.org/cms/?page=trimmomatic)

# Options
- `--illumina-min-read-quality`: (Int, default 8) For nanopore reads, the threshold for read quality filtering.
- `--nanopore-min-read-quality`: (Int, default 8) For nanopore reads, the threshold for read length filtering.
- `--nanopore-min-read-length `: (Int, default 200) For illumina reads, the threshold for read quality filtering.