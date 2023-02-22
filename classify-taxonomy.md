```console
virpipe taxclassify --platform [nanopore|illumina] --prefix (String) --x (Path) [--kraken2-db (Path) ]
```



# Employed tools
- Nanopore: [Centrifuge](https://ccb.jhu.edu/software/centrifuge/)
- Illumina: [Kraken2](https://ccb.jhu.edu/software/kraken2/)
- Common: [Krona](https://github.com/marbl/Krona) and [MetaComp](https://github.com/seninp-bioinfo/MetaComp)

# Options
## Optional
- `--kraken2-db`: (Path)