```console
virpipe [subcommand] —-option1 —-option2 …
```

To run VirPipe, a subcommand should be written after main `virpipe` command. At the end of command line, options should be given. There are required and optional options. Without the required options, VirPipe doesn't start its run and raise an error. Optional options can be used for changing some essential variables or databases as you want.

There are options either specific to a subcommand or shared by several subcommands.

# Shared options

## Required
- `--image`: (String) The name of the Docker image from which a container for running will be instantiated. If you follow the installation step without modifying image name, it will be always `virpipe`.
- `--fastq`: (Path) Input fastq file.
- `--fastq2`: (Path) Second input file. This option is only used for Illumina paired-end reads. `--fastq` for the first fastq file and `--fastq2` for the second.
- `--fasta`: (Path) Input fasta file.
- `--prefix` or `-p`: (String) Run name. All outputs are named with this prefix. This options is required for all kinds of subcommands.
- `--platform`: (String) The platform that was used for a sequencing. This options is required for the subcommands that behave differently up to the sequencing platform. (choices: `nanopore`, `illumina`)


## Optional
- `--outdir` or `-o`: (Path) Output directory. All outputs will be made in a directory named after the subcommand producing them under `outdir`. If the given path doesn't exist, it is newly created. If not given, output files are generated under the current directory.
- `--resume` or `-r`: (Boolean) If a run has completed imperfectly, you can resume it from where your run left off by giving this option with the same command line before.