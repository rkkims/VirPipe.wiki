NOTE! VirPipe is intended to run on **Linux** and **Mac OS**. It is highly likely not to run on Windows.

The requirements of VirPipe are Python, [Git](https://git-scm.com), [Docker](https://www.docker.com) and [Git LFS](https://git-lfs.com/)(Only for zoonotic rank).

The installation of VirPipe consists of the steps as follows:

[Clone the git repository](#clone)

[Build Docker image](#docker)

[Create the Conda environment](#conda)

[Download databases](#database)

[Install python wrapper with package manager](#wrapper)

Each step only has very few commands to execute. You could make it just by following the instructions as described here.

# Clone the git repository <a name="clone"></a>

You need to clone the [VirPipe git repository](https://github.com/KijinKims/virpipe) to install it.

You can clone the repo by typing

```console
git clone --recurse-submodules https://github.com/KijinKims/virpipe
cd virpipe
```

If Git LFS is installed on your computer, large files used by zoonotic rank will be cloned too. (About 720MB) If you won't use zoonotic rank, you don't need to clone them and can circumvent it by the command below.
```console
GIT_LFS_SKIP_SMUDGE=1 git clone --recurse-submodules https://github.com/KijinKims/virpipe
```

If you already cloned it before but want to update it

```console
git fetch
git pull origin master
```

# Build Docker image <a name="docker"></a>

**Note! Docker should be installed and the user must have a permission to access Docker. You can test the installation with [hello-world official image](https://hub.docker.com/_/hello-world).
```console
docker run hello-world
```

If you already installed it but don't have access to Docker, try the command below.**
```console
newgrp docker
```

VirPipe consists of docker container and a wrapper program that forward the parameters to the container. Docker image should be built and the containers instantiated from this image will work as workspaces that everything will happen. You can build the image with the commands below.

```console
cd build_image
docker build -t virpipe --build-arg USER_ID=$(id -u) --build-arg GROUP_ID=$(id -g) .
```

# Download databases <a name="database"></a>
For user's convenience, VirPipe periodically uploads ready-made databases to [Zenodo](https://zenodo.org/record/7639032).

# Install python wrapper with package manager <a name="wrapper"></a>

## pip
```console
pip install VirPipe==1.0
```

## conda
```console
conda create -n virpipe -c skkujin virpipe
conda activate virpipe
```