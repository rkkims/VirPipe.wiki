```console
virpipe postassembly blast --prefix (String) --x (Path) [--tool (blastn|megablast) --blast-db-dir (Path) --blast-db-name (String)]
```
- input: FASTA file containing contigs
- output: blast result files

### Employed tools
[BLAST](https://www.ncbi.nlm.nih.gov/BLAST/)

### Options
- `--tool` or `-t`: (choices: blastn, megablast)
- `--blast-db-dir` or `-d`: (Path)
- `--blast-db-name` or `-n`: (String)