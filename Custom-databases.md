[Kraken2 Database](#kraken)

[Centrifuge Database](#centrifuge)

[BLAST Database](#blast)

[Taxonomy Database](#taxonomy)

# Kraken2 Database <a name="kraken"></a>
VirPipe employs [Kraken2](https://ccb.jhu.edu/software/kraken2/) for [taxonomic classification](https://github.com/KijinKims/VirPipe/wiki/classify-taxonomy) of Illumina reads. 

Kraken2 database can be downloaded at [Kraken2 Refseq index page](https://benlangmead.github.io/aws-indexes/k2) or built as explained at [official kraken2 github](https://github.com/DerrickWood/kraken2/wiki/Manual#custom-databases).

# Centrifuge Database <a name="centrifuge"></a>
VirPipe employs [Centrifuge](https://ccb.jhu.edu/software/centrifuge/index.shtml) for [taxonomic classification](https://github.com/KijinKims/VirPipe/wiki/classify-taxonomy) of Nanopore reads. 

Some prebuilt centrifuge databases can be downloaded at the [program's homepage](https://ccb.jhu.edu/software/centrifuge/index.shtml). But no database only for viral sequences is provided and should be built on the user's end. We have built a database only with refseq viral sequences and shared it via [Zenodo](https://zenodo.org/record/7662919).

# BLAST Database <a name="blast"></a>
VirPipe runs [BLAST](https://blast.ncbi.nlm.nih.gov/) as a post-assembly analysis. 

## Download the prebuilt BLAST database
As NCBI uploads the prebuilt BLAST databases to its [ftp server](https://ftp.ncbi.nlm.nih.gov/blast/db/v5/v5/), you could download whichever database you want to deploy.

## Build a new BLAST database
Instead, you could build new BLAST database with your own sequences. In this case, you need to install blast+ locally. Follow the instructions below:

0. Install BLAST+ (if you have not done before)
```console
conda create -n blast blast && conda activate blast
```

1. Download accession2taxid from NCBI and decompress the file
```console
# Download can take several minutes
wget ftp://ftp.ncbi.nih.gov/pub/taxonomy/accession2taxid/nucl_gb.accession2taxid.gz && tar -xzvf nucl_gb.accession2taxid.gz
```

2. Parse accession2taxid to make taxidmap
```console
sed '1d' nucl_gb.accession2taxid | awk '{print $2" "$3}' > taxidmapfile # can take several hours
```

3. Collect sequences to be contained in database to one fasta file
```console
cat virus_1.fasta virus_2.fasta > viruses.fasta
```

4. Set database name.
```
blast_dbname=viruses
```

5. Build BLAST database
```console
makeblastdb -in viruses.fasta -parse_seqids -taxid_map taxidmapfile -dbtype nucl -out $blast_dbname
```

# Taxonomy Database <a name="taxonomy"></a>
VirPipe annotates BLAST results with taxonomy information. This is possible by utilizing [taxnomizr](https://cran.r-project.org/package=taxonomizr) package in R. A database that associates accessions with taxonomies is needed in the process, and you can download it on [Zenodo](https://zenodo.org/record/7662919) repository.