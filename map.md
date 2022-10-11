```console
virpipe map --platform [nanopore|illumina] --prefix (String) --x (Path) [--ref (Path) --file-ref (Path) --dir-ref (Path)]
```
- input: input read file in `.fastq` format
- output: bam file containing alignment information, summary of alignment in tsv format

The subcommand `map` is for mapping input reads onto given reference sequence(s). Reference(s) can be given by any of three options below. Two or three options can be used together.

# Employed tools
[Minimap2](https://github.com/lh3/minimap2), 
[Bamcov](https://github.com/fbreitwieser/bamcov), 
[Qulimap](http://qualimap.conesalab.org/)

# Options
## Optional
- `--ref`: (Path) Reference sequence(s) in FASTA format. Multiple files can be given by delimiting them with a blank. For example, `--ref virus1.fasta virus2.fasta`
- `--file-ref` or `-fr`: (Path) Reference sequence(s) given as a list. File reference should have an absolute path of a reference sequence FASTA at each line. For example, `--file-ref file_ref.list`
```console
$cat file_ref.list
/your/reference/location/virus1.fasta
/your/reference/location/virus2.fasta
```
- `--dir-ref` or `-dr`: (Path) Reference sequence(s) given as a directory. All fasta files under this directory will be given as references.