```console
virpipe map --image IMAGE --prefix PREFIX [--outdir OUTDIR] [--resume] --platform [{illumina,nanopore}] --fastq FASTQ [--fastq2 FASTQ2] [--ref [REF ...]] [--dir-ref [DIR_REF]] [--min-avg-dep 1.0]
```

The task `map` is for mapping input reads onto given reference sequence(s). Reference(s) can be given as fasta files or a directory containing fasta files.

# Employed tools
[Minimap2](https://github.com/lh3/minimap2), 
[Bamcov](https://github.com/fbreitwieser/bamcov), 
[Qulimap](http://qualimap.conesalab.org/)

# Options
- `--ref`: (Path) Reference sequence(s) in FASTA format. Multiple files can be given by delimiting them with a blank. For example, `--ref virus1.fasta virus2.fasta`
- `--file-ref` or `-fr`: (Path) Reference sequence(s) given as a list. File reference should have an absolute path of a reference sequence FASTA at each line. For example, `--file-ref file_ref.list`
```console
$cat file_ref.list
/your/reference/location/virus1.fasta
/your/reference/location/virus2.fasta
```
- `--dir-ref` or `-dr`: (Path) Reference sequence(s) given as a directory. All fasta files under this directory will be given as references.