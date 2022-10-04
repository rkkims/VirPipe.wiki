# Change the default setting
Once you install the VirPipe, it has a default setting for each command that was used for the running of sample dataset. However, the default setting cannot be appropriate for every input data because each has different properties e.g. number of reads, average read length. So, you might want to adjust some parameters of your pipeline to fit your needs well. 

Configuration of VirPipe can be done by modifying the Nextflow configuration file under [src/virpipe/nextflow_modules](https://github.com/KijinKims/VirPipe/tree/master/src/virpipe/nextflow_modules). They have the extension `.config`.

```console
cd virpipe
cd src/virpipe/nextflow_modules
ls *config
```

Each subcommand (or subtask) has its own configuration file, so you need to modify the correct one. ~The configuration files have comment lines for each parameter that explains its role and the effect of change in the value.~(not done yet)

**Important!!** After giving some changes in configuration files, **VirPipe needs to be reinstalled!** 
Note! Don't forget to switch the conda environment.
```console
conda activate virpipe
cd src
sh install.sh
```

If you complete it, VirPipe will run with the changed default setting.

The reason why VirPipe should be reinstalled related to the internal workflow of VirPipe. If you want to know more, please read below.

# Internal workflow of VirPipe

Once a VirPipe command is executed, VirPipe's Python wrapper build the Nextflow command line by assembling 1) the path of the Nextflow script responsible for the given subcommand, 2) the path of the configuration file matching to the Nextflow script and 3) forwarded parameters from the VirPipe command. 1) and 2) are located under [site-packages](https://stackoverflow.com/questions/31384639/what-is-pythons-site-packages-directory/31384640#31384640) directory. This is why we should reinstall the package for every change in configuration files. Otherwise, VirPipe uses the old configuration file, then your modification will not be reflected.

# Replacement of configuration file by using the option `--config` or `-c`

There can be situations when you don't want to make a permanent change in configurations. In those cases, you can explicitly designate the configuration file you wish to use for your run.

Say, your run couldn't produce the proper result for first attempts and you suspect that some parameters need to be fixed. You may need several trial runs of the pipeline with distinct parameter sets to find the most suitable parameter set. In such cases, it would be annoying to reinstall the package iteratively.

Instead, you can give the option `--config` or `-c` with the path of a configuration file. Then, Python wrapper will use this configuration instead of the one under site-packages directory. For the configuration file, you can either use the configuration files under [src/virpipe/nextflow_modules](https://github.com/KijinKims/VirPipe/tree/master/src/virpipe/nextflow_modules) after making some changes to them or copy them to other locations and then give changes. In the latter case, they can be collected and reused for future runs.