```console
virpipe preprocess --image IMAGE --prefix PREFIX [--outdir OUTDIR] [--resume] --platform [{illumina,nanopore}] --fastq FASTQ [--fastq2 FASTQ2] [--save-preprocessed] [--illumina-min-read-quality 8] [--nanopore-min-read-quality 8] [--nanopore-min-read-length 200]
```

The task `preprocess` is for filtering input reads depending on the quality or read length and trimming adapter sequences.

# Subtasks

## `reads`

```console
virpipe filter reads --platform [nanopore|illumina] --prefix (String) --x (Path) [--illumina-min-read-quality (Integer) --nanopore-min-read-quality (Integer) --nanopore-min-read-length (Integer)]
```

- input: input read file in `.fastq` format
- output: filtered read file in `.fastq` format

### Employed tools

- Nanopore: [[NanoFilt](https://github.com/wdecoster/nanofilt)](https://github.com/wdecoster/nanofilt)

- Illumina: [[PrinSeq](https://prinseq.sourceforge.net/)](https://prinseq.sourceforge.net/), [[Trimmomatic](http://www.usadellab.org/cms/?page=trimmomatic)](http://www.usadellab.org/cms/?page=trimmomatic)

### Options

#### Optional

- `--illumina-min-read-quality` or `-iq`: (Integer)
- `--nanopore-min-read-quality` or `-nq`: (Integer)
- `--nanopore-min-read-length` or `-nl`: (Integer)

## `host`

```console
virpipe filter host --platform [nanopore|illumina] --prefix (String) --x (Path) --host-genome (Path)
```

- input: input read file in `.fastq` format
- output: host-filtered read file in `.fastq` format

### Employed tools

[[Minimap2](https://github.com/lh3/minimap2)](https://github.com/lh3/minimap2), [[bedtools](https://bedtools.readthedocs.io/en/latest/)](https://bedtools.readthedocs.io/en/latest/), [[samtools](http://www.htslib.org/)](http://www.htslib.org/)

### Options

#### Required

- `--host-genome`: (Path)

## `map`

```console
virpipe filter map --prefix (String) --x (Path) [--min-map-out-avg-dep (Float)]
```

- input: map result file in `.tsv` from [[map](https://github.com/KijinKims/VirPipe/wiki/map)](https://github.com/KijinKims/VirPipe/wiki/map) subcommand
- output: filtered `.tsv` file

### Options

#### Optional

- `--min-map-out-avg-dep` or `-dep`: (Float, default=1.0)

## `contigs`

```console
virpipe filter contigs --prefix (String) --x (Path) [`--min-contig-length` (Integer)]
```

- input: FASTA file containing contigs
- output: FASTA file containing filtered contigs

### Employed tools

[[bbmap](https://jgi.doe.gov/data-and-tools/software-tools/bbtools/bb-tools-user-guide/bbmap-guide/)](https://jgi.doe.gov/data-and-tools/software-tools/bbtools/bb-tools-user-guide/bbmap-guide/)


### Options

#### Optional

- `--min-contig-length` or `-l`: (Integer)

## `blast`

```console
virpipe filter blast --prefix (String) --x (Path) [`--min-blast-aln-len` (Integer)]
```

- input: BLAST result file
- output: filtered BLAST result file

### Options

#### Optional

- `--min-blast-aln-len`: (Integer)