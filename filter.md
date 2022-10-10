```console
virpipe filter [subtask]
```

The subcommand `filter` is used for filtering various input file that is dependent on the subcommand.

# Subtasks

## `reads`
```console
virpipe filter reads --platform --prefix --x [--illumina-min-read-quality --nanopore-min-read-quality --nanopore-min-read-length]
```
- input: input read file in `.fastq` format
- output: filtered read file in `.fastq` format

### Employed tools
- Nanopore: [NanoFilt](https://github.com/wdecoster/nanofilt)

- Illumina: [PrinSeq](https://prinseq.sourceforge.net/), [Trimmomatic](http://www.usadellab.org/cms/?page=trimmomatic)

### Options
#### Optional
- `--illumina-min-read-quality` or `-iq`: (Integer)
- `--nanopore-min-read-quality` or `-nq`: (Integer)
- `--nanopore-min-read-length` or `-nl`: (Integer)

## `host`

### Options
#### Required
- `--host-genome`:

## `map`

### Options
#### Optional
- `--min-map-out-avg-dep` or `-dep`:

## `contigs`

### Options
#### Optional
- `--min-contig-length` or `-l`:

## `blast`

### Options
#### Optional
- `min-blast-aln-len`: