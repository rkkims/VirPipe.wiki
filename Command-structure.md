```console
virpipe [subcommand] ([subtask]) —-option1 —-option2 …
```

To run VirPipe, a subcommand should be written after main `virpipe` command. Depending on the chosen subcommand, subtask also should be specified after the subcommand. At the end of command line, options should be given. There are required and optional options. With the required options, VirPipe doesn't start its run and raise an error. Optional options can be used for changing some essential variables or databases as you want.

There are options either specific to a subcommand(or subtask) or shared by several subcommands. The options shared by all or some subcommands are introduced below.

# Shared options

## Required
- `--x`: Input file. The type or content of the input file can vary depending on the context.
- `--x2`: Second input file. This option is only used for Illumina paired-end reads. `--x` for the first fastq file and `--x2` for the second.
- `--prefix` or `-p`: Run name. All outputs are named with this prefix.
- `--platform`(choices: `nanopore`, `illumina`) : The platform that was used for a sequencing.


## Optional
- `--outdir` or `-o`:
- `--file-input` or `-f`:
- `--resume` or `-r`:
- `--modules-dir`:
- `--config` or `-c`:
- `--with-report`:
- `--with-trace`:
- `--with-timeline`: