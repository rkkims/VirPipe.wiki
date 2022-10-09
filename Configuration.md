# Change the default setting
Once you install the VirPipe, it has a default setting for each command that was used for the running of sample dataset. However, one setting cannot be best for every input data because each has different properties e.g. number of reads, average read length. So, you might want to adjust some parameters to fit your needs. 

Configuration of VirPipe can be done by modifying the Nextflow configuration file under [src/virpipe/nextflow_modules](https://github.com/KijinKims/VirPipe/tree/master/src/virpipe/nextflow_modules). They have the extension `.config`.

```console
cd virpipe
cd src/virpipe/nextflow_modules
ls *config
```

Each subcommand (or subtask) has its own configuration file, so you need to modify the correct one. ~The configuration files have comment lines for each parameter that explains its role and the effect of change in the value.~(not done yet)

**Important!!** After giving changes in configuration files, **VirPipe needs to be reinstalled!** 

```console
conda activate virpipe #Don't forget to switch the conda environment.
cd src
sh install.sh
```

If you complete it, VirPipe will run with the changed default setting.

The reason why VirPipe should be reinstalled is related to the internal workflow of VirPipe. If you want to know more, please read below.

# Internal workflow of VirPipe

Once a VirPipe command is executed, VirPipe's Python wrapper builds the Nextflow command line by assembling 1) the path of the Nextflow script responsible for the given subcommand, 2) the path of the configuration file matching to the Nextflow script and 3) forwarded parameters from the VirPipe command. 

At this point, **VirPipe locates 1) and 2) at [site-packages](https://stackoverflow.com/questions/31384639/what-is-pythons-site-packages-directory/31384640#31384640) directory not at src/virpipe/nextflow_modules.** Therefore, we should move the modified configuration files into site-packages directory by reinstalling the package. Otherwise, VirPipe uses the old configuration file under site-packages and your modification will not be reflected.

# Replacement of configuration file by using the option `--config` or `-c`

There can be situations when you don't want to make a permanent change in configurations. In those cases, you can explicitly designate the configuration file you wish to use for your run.

Say, your run couldn't produce the proper result for first attempts and you suspect that some parameters need to be fixed. You may need several trial runs of the pipeline with distinct parameter sets to find the most suitable one. In such cases, it must be annoying to reinstall the package iteratively.

Instead, you can give the option `--config` or `-c` with the path of a configuration file. Then, Python wrapper will use this configuration instead of the one under site-packages directory. For the configuration file, you can either use the configuration files under [src/virpipe/nextflow_modules](https://github.com/KijinKims/VirPipe/tree/master/src/virpipe/nextflow_modules) after making some changes to them or copy them to other locations and then give changes. In the latter case, they can be collected and reused for future runs.

For example:
```console
#copy the configuration file
cp virpipe/src/virpipe/nextflow_modules/all.config /some/location/modified_all.config

# open the configuration file
vi /some/location/modified_all.config
# make changes and save

# execute VirPipe command with modified configuration file by feeding its path to the option -c
virpipe all -c /some/location/modified_all.config ...(other options)
```

# Order of precedence (Configuration vs. Command line options)

Most of the variables that can be configured are also can be given by command line options. In every case, a command line option is prioritized over configuration setting.