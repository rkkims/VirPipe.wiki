# Subtasks

## `blast`
```console
virpipe postassembly blast --prefix (String) --x (Path) [--tool (blastn|megablast) --blast-db-dir (Path) --blast-db-name (String)]
```
- input: FASTA file containing contigs
- output: blast result files

### Employed tools
[BLAST](https://www.ncbi.nlm.nih.gov/BLAST/)

### Options
#### Optional
- `--tool` or `-t`: (choices: blastn, megablast)
- `--blast-db-dir` or `-d`: (Path)
- `--blast-db-name` or `-n`: (String)

## `zoonosis`
```console
virpipe postassembly zoonosis --prefix (String) --x (Path) [--tool (blastn|megablast) --blast-db-dir (Path) --blast-db-name (String)]
```
- input: FASTA file containing contigs
- output: zoonotic rank result files

### Employed tools
[Zoonotic rank](https://github.com/Nardus/zoonotic_rank), [Prodigal](https://github.com/hyattpd/Prodigal)
### Options
`zoonosis` subtask has no subtask-specific option.