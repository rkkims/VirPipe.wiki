Some subcommands of VirPipe make use of database file(s) for its running. If it doesn't exist, VirPipe will stop the execution and raise an error. So, please make sure that you prepare the database and put it in an exact location as described below.

VirPipe looks for every database files under `$VP_DB`, which is an environment variable. Please set the value of `$VP_DB` with the location where database files will be saved. For example:

```console
export VP_DB=~/VP_DB # '~' means user's home folder
```

Keep in mind that this change only applies to the current terminal, if you want to let the change persist for every terminal to be spawned in the future:

```console
echo 'export VP_DB=~/VP_DB' >> ~/.bash_profile # or any shell profile file if you are using other than bash
```

If you don't set any value to `$VP_DB`, VirPipe assumes `$VP_DB` as `~/VP_DB`.

If you want to set another location as the database folder, you can give it to `$VP_DB`:

```console
export VP_DB=/another/location/for/database/folder
# consider below command if you want the effect lasts
echo 'export VP_DB=/another/location/for/database/folder' >> ~/.bash_profile
```

Then, close and reopen the terminal.

If you want to change a default location directly not via environment variable `$VP_DB`, you can do it by [configuring the Virpipe](https://github.com/KijinKims/VirPipe/wiki/Configuration).

# Reference sequences
Subcommand `map` requires the reference sequences onto which input reads are mapped.

As a default, VirPipe regards every `.fasta` and `.fa` file in the directory `$VP_DB/references` as a reference. Put sequences you want to use as a reference into this directory.

Some alternative ways to add references by giving command line options are described at `map`'s [manual page](https://github.com/KijinKims/VirPipe/wiki/map).

# Kraken2 Database
VirPipe employs [Kraken2](https://ccb.jhu.edu/software/kraken2/) for [taxonomic classification](https://github.com/KijinKims/VirPipe/wiki/tax_classify). The default location for Kraken2 database is set as `$VP_DB/kraken2`.

Kraken2 database can be downloaded at [Kraken2 Refseq index page](https://benlangmead.github.io/aws-indexes/k2) or built as explained at [official kraken2 github](https://github.com/DerrickWood/kraken2/wiki/Manual#custom-databases).

To connect the Kraken2 database to VirPipe, copy all files under downloaded or built kraken2 database folder into `$VP_DB/kraken2`.

For example,
```console
mkdir -p $VP_DB/kraken2 && cd $VP_DB/kraken2
# Download the viral Refseq index (NOTE! below address is not valid. copy the correct address from Kraken2 Refseq index page)
wget https://genome-idx.s3.amazonaws.com/kraken/k2_viral_xxxxxx.tar.gz && tar -xzvf https://genome-idx.s3.amazonaws.com/kraken/k2_viral_xxxxxx.tar.gz
```

# BLAST Database
VirPipe runs BLAST as a [post assembly](https://github.com/KijinKims/VirPipe/wiki/postassembly) analysis. The default location of BLAST database is set as `$VP_DB/blast`.


## Download the prebuilt BLAST database
As NCBI uploads prebuilt BLAST database to its [ftp server](ftp://ftp.ncbi.nlm.nih.gov/blast/db/v5/v5/), you could download it and move all files to `$VP_DB/blast`. Then, set `blast_db_name` variable to the prefix of the BLAST database you have downloaded by giving option `--blast-db-name` or [configuration](https://github.com/KijinKims/VirPipe/wiki/Configuration).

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
sed '1d' nucl_gb.accession2taxid | awk '{print $2" "$3}' > taxidmapfile
```

3. Collect sequences to be contained in database to one fasta file
```console
cat virus_1.fasta virus_2.fasta > viruses.fasta
```

4. Set database name. This name should be given to VirPipe afterwards, so please remember it.
```
blast_dbname=viruses
```

5. Build BLAST database
```console
makeblastdb -in viruses.fasta -parse_seqids -taxid_map taxidmapfile -dbtype nucl -out $VP_DB/blast/$blast_dbname
```

If you successfully complete until the last command, you are done with building BLAST database. You can run the blast by giving the option `--blast-db-name`. For instance:
```console
virpipe postassembly blast --prefix test --x input.fastq --blast-db-name viruses
```
or by setting the `blast-db-name` variable of [BLAST configuration file](https://github.com/KijinKims/VirPipe/blob/master/src/virpipe/modules/postassembly_blast.config) to the dbname you used.

# Taxonomy Database
VirPipe annotates BLAST result with taxonomy information. This is possible by utilizing [taxnomizr](https://cran.r-project.org/package=taxonomizr) package in R. The default path of taxonomizr database is set as `$VP_DB/taxonomizr/accessionTaxa.sql`.

You can simply download it [here](https://drive.google.com/file/d/1Hbs1Pvuo5gakCrf-NBwCPS3iPNJhQ2vj/view?usp=sharing)(6.07GB) and move to the default location.
```console
mkdir -p $VP_DB/taxonomizr
gunzip accessionTaxa.sql.gz
mv accessionTaxa.sql $VP_DB/taxonomizr
```