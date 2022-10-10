```console
virpipe [subcommand] ([subtask]) —-option1 —-option2 …
```

To run VirPipe, a subcommand should be written after main `virpipe` command. Depending on the chosen subcommand, subtask also should be specified after the subcommand. At the end of command line, options should be given. There are required and optional options. With the required options, VirPipe doesn't start its run and raise an error. Optional options can be used for changing some essential variables or databases as you want.

There are options either specific to a subcommand(or subtask) or shared by several subcommands. The options shared by all or some subcommands are introduced below.

# Shared options

## Required
- `--x`: (Path) Input file. The type or content of the input file can vary depending on the context. This options is required for all kinds of subcommands.
- `--x2`: (Path) Second input file. This option is only used for Illumina paired-end reads. `--x` for the first fastq file and `--x2` for the second.
- `--prefix` or `-p`: (String) Run name. All outputs are named with this prefix. This options is required for all kinds of subcommands.
- `--platform`: (String) The platform that was used for a sequencing. This options is required for the subcommands that behave differently up to the sequencing platform. (choices: `nanopore`, `illumina`)


## Optional
- `--outdir` or `-o`: (Path) Output directory. All outputs will be made in a directory named after the subcommand producing them under `outdir`. If the given path doesn't exist, it is newly created. If not given, output files are generated under the current directory.
- `--file-input` or `-f`: (Path) Multiple command lines can be executed sequentially by giving a file input. A table in csv or tsv format consists of columns that contains required options(`prefix`,`outdir`,`x`,`x2`, `reads`). Please specify the format by giving the proper extension(`.csv` or `.tsv`).  An example of valid file input:
```console
$cat file_input.csv
prefix,x,outdir
run1,input1.fastq,run1
run2,input2.fastq,run2
```
- `--resume` or `-r`: (Boolean) If a run has completed imperfectly, you can resume it from where your run left off by giving this option with the same command line before.
- `--modules-dir`: (Path) The directory in which VirPipe wrapper will seek for the nextflow scripts. The default is the virpipe/modules folder under Python [site-packages](https://stackoverflow.com/a/31384640) directory.
- `--config` or `-c`: (Path) Instead of reinstalling package, you can simply give another configuration by giving a path for [new configuration file to this parameter](https://github.com/KijinKims/VirPipe/wiki/Configuration#replacement-of-configuration-file-by-using-the-option---config-or--c). If not given, it will be looked for at the value path of `--modules-dir`.
- `--with-report`: (Path) [Nextflow's integrated execution report function](https://www.nextflow.io/docs/latest/tracing.html#execution-report) can be utilized. If a file name given, a HTML report for execution report is generated under the value path of `--outdir`
- `--with-trace`: (Path) [Nextflow's integrated trace report function](https://www.nextflow.io/docs/latest/tracing.html#trace-report) can be utilized. If a file name given, a HTML report for trace report is generated under the value path of `--outdir`
- `--with-timeline`: (Path) [Nextflow's integrated timeline report function](https://www.nextflow.io/docs/latest/tracing.html#timeline-report) can be utilized. If a file name given, a HTML report for timeline report is generated under the value path of `--outdir`