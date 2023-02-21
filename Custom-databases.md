# Reference sequences
Subcommand `map` requires the reference sequences onto which input reads are mapped.

# Kraken2 Database
VirPipe employs [Kraken2](https://ccb.jhu.edu/software/kraken2/) for [taxonomic classification](https://github.com/KijinKims/VirPipe/wiki/tax_classify). 

Kraken2 database can be downloaded at [Kraken2 Refseq index page](https://benlangmead.github.io/aws-indexes/k2) or built as explained at [official kraken2 github](https://github.com/DerrickWood/kraken2/wiki/Manual#custom-databases).

# BLAST Database
VirPipe runs BLAST as a [post assembly](https://github.com/KijinKims/VirPipe/wiki/postassembly) analysis. 

## Download the prebuilt BLAST database
As NCBI uploads prebuilt BLAST database to its [ftp server](ftp://ftp.ncbi.nlm.nih.gov/blast/db/v5/v5/), you could download it.

## Build a new BLAST database
Unfortunately, NCBI doesn't provide virus-specific BLAST database except for Betacoronavirus. Instead, you could build new BLAST database with your own sequences. In this case, you need to install blast+ locally. Follow the instructions below:

0. Install BLAST+ (if you have not done before)
```console
conda create -n blast blast && conda activate blast
```

1. Download accession2taxid from NCBI and uncompress the file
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

# Taxonomy Database
VirPipe annotates BLAST result with taxonomy information. This is possible by utilizing [taxnomizr](https://cran.r-project.org/package=taxonomizr) package in R.