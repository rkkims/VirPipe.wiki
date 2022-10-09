Some subcommands of VirPipe make use of database file(s) for its running. If it doesn't exist, VirPipe will stop the execution and raise an error. So, please make sure that you prepare the database and put it in an exact location as described below.

VirPipe looks for every database under the location `$VP_DB`, which is an environment variable. As a default, `$VP_DB` is set with `~/VP_DB`. (`~` means user's home folder) 

If you want to set another location as the database folder, you can change the value of `$VP_DB` like below:

```console
export VP_DB=/another/location/for/database/folder
```

But keep in mind that this change only applies to the current terminal, if you want to let the change persist:

```console
echo 'export VP_DB=/another/location/for/database/folder' >> ~/.bash_profile # any shell profile file if you are using other than bash
```

Then, close and reopen the terminal.

If you want to change a default location itself other than `$VP_DB`, you can do it by [configuring the Virpipe](https://github.com/KijinKims/VirPipe/wiki/Configuration).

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
VirPipe runs BLAST as a [post assembly](https://github.com/KijinKims/VirPipe/wiki/post_assembly) analysis. The default location of BLAST database is set as `$VP_DB/blast`.

As NCBI uploads prebuilt BLAST database to its [ftp server](ftp://ftp.ncbi.nlm.nih.gov/blast/db/v5/v5/), you could download it and move all files to `$VP_DB/blast`. Then, set `blast_db_name` variable to the prefix of the BLAST database you have downloaded by giving option `--blast-db-name` or [configuration](https://github.com/KijinKims/VirPipe/wiki/Configuration).

Unfortunately, NCBI doesn't provide virus-specific BLAST database except for Betacoronavirus. Instead, you could build new BLAST database with your own sequences. Follow the instructions below:

1. 

# Taxonomy Database