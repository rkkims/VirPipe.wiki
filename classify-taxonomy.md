```console
virpipe taxclassify --platform [nanopore|illumina] --prefix (String) --x (Path) [--kraken2-db (Path) ]
```
- input: input read file in `.fastq` format
- output: kraken result in krona chart and heatmaps

# Employed tools
[Kraken2](https://ccb.jhu.edu/software/kraken2/), [Krona](https://github.com/marbl/Krona), [MetaComp](https://github.com/seninp-bioinfo/MetaComp)

# Options
## Optional
- `--kraken2-db`: (Path)