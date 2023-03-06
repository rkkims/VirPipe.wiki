### Download input files
Download input fastq files from NCBI Genbank with given accession IDs in the publication

### Run with `all` task
Reference sequences can be downloaded from [Zenodo repository](https://zenodo.org/record/7700950).

Provided that VirPipe is installed as written in [installation page](https://github.com/KijinKims/VirPipe/wiki/Installation), you can make sample results with the command below with `[fastq]`, `[fastq2]`, and `[prefix]` replaced by a wanted prefix and the actual paths of input files.

#### For Nanopore input,
```console
virpipe all --image virpipe --platform nanopore \
--blast-db databases/ref_viruses_rep_genomes/ref_viruses_rep_genomes \
--taxonomizr-db databases/accessionTaxa.sql --dir-ref ref_seq/ \
--centrifuge-db databases/centrifuge_db/abv \
--prefix [prefix] --fastq [fastq]
```

#### For Illumina input,
```console
virpipe all --image virpipe --platform illumina \
--blast-db databases/ref_viruses_rep_genomes/ref_viruses_rep_genomes \
--taxonomizr-db databases/accessionTaxa.sql --dir-ref ref_seq/ \
--kraken2-db databases/k2_viral \
--prefix [prefix] --fastq [fastq] --fastq2 [fastq2]
```