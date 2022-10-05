NOTE! VirPipe is intended to run on **Linux**. It is highly likely not to run on other OS.

The requirements of VirPipe are [Git](https://git-scm.com), [Conda](https://conda.io) and [Docker](https://www.docker.com).

The installation of VirPipe consists of the steps as follows:

[Clone the git repository](#clone)

[Create the Conda environment](#conda)

[Configure and build a Python package](#package)

[Download Docker containers](#docker)

[Link to databases](#database)

Each step only has very few commands to execute. You could make it just by following the instructions as described here.

# Clone the git repository <a name="clone"></a>

You need to clone the [VirPipe git repository](https://github.com/KijinKims/virpipe) to install it. There is no pre-compiled Python package at package distribution repository such as PyPI yet.

You can clone the repo by typing

```console
git clone https://github.com/KijinKims/virpipe
cd virpipe
```

or if you already cloned it before but want to update it

```console
git fetch
git pull origin master
```

# Create the Conda environment <a name="conda"></a>

Even though most of the component programs can be installed by [downloading Docker containers via Dockerhub](#docker), some programs need to be installed locally via Conda.

```console
conda create -f environment.yml
```

# Configure and build a Python package <a name="package"></a>

The ability to be configured with ease is another feature of VirPipe.

How to configure the Pipeline is described at [Configuration](https://github.com/KijinKims/VirPipe/wiki/Configuration) page. If you are okay with a default configuration, you can skip it.

VirPipe is installed by moving [Nextflow](https://www.nextflow.io) scripts that actually contains the workflow for analyses under Python [site-packages](https://stackoverflow.com/a/31384640) directory. When it runs, compiled Python wrapper code executes the proper Nextflow script.
In practice, [sdist](https://docs.python.org/3/distutils/sourcedist.html) option of setuptools let VirPipe's package include the Nextflow scripts.

This step can be done simply by executing the shell script 'install.sh' under src folder.

**Note! don't forget to switch to the Conda environment to** `virpipe` **(or other environment where you want to install VirPipe).**
```console
conda activate virpipe
cd src
sh install.sh
```

# Download Docker containers <a name="docker"></a>

[Docker](https://www.docker.com) container technologies allows us to avoid installing many component programs, which could cause conflicts between programs that necessitates some resources to resolve them.

**Note! Docker should be installed and the user must have a permission to access Docker. If you already installed it but don't have access, try the command below.**
```console
newgrp docker
```
VirPipe utilizes Docker images uploaded at [Dockerhub](https://hub.docker.com).  You can easily download them by executing a shell script.
```console
cd ..
sh docker_pull_list_of_images.sh docker_images.list
```

# link to databases <a name="database"></a>
Please refer to [Link to databases](https://github.com/KijinKims/VirPipe/wiki/Link-to-database).

If you completed all steps above, you are ready to use VirPipe. You can test the installation by [testing the program](https://github.com/KijinKims/VirPipe/wiki/testing).