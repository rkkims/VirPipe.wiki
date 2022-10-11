```console
virpipe all --platform [nanopore|illumina] --prefix (String) --x (Path) [--host-genome (Path) --assembly-tool (flye|megahit|canu|spades) --skip-qc --skip-filter-reads --skip-filter-host --skip-map --skip-taxclassify --skip-assembly --skip-blast --skip-zoonosis]
```

`all` subcommand executes all tasks available in VirPipe in a reasonable order.

# Workflow
Below is the workflow diagram showing what tasks are executed in which order.


<img src="https://github.com/KijinKims/VirPipe/blob/master/img/workflow_figure.png" width="500">

# Options
## Optional
- `--host-genome`: (Path)
- `--assembly-tool`: (choices: flye, megahit, canu, spades)
- `--skip-*`: (qc, filter-reads, filter-host, map, taxclassify, assembly, blast, zoonosis)