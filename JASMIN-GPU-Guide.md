The [JASMIN GPU cluster](https://help.jasmin.ac.uk/article/4951-gpu-testing) consists of 3 GPU nodes - two nodes with 2 Nvidia V100 GPUs each (V100s have 32GB VRAM), and one node with 4 V100s. Jobs are submitted through SLURM and the GPUs can be used in both interactive (a terminal with access to the GPU) and batch mode (submit a predefined script to the GPU). Currently, you are required to contact JASMIN support in order to use the GPUs.

The most important software on the nodes is:

- CUDA drivers 10.1, and CUDA libraries 10.0 and 10.1

- cuDNN (Deep Neural Network Library)

- NVIDIA container runtime - this is `nvidia-docker`, a container runtime that allows access to GPUs

- Singularity 3.4.1 - a container manager for clusters that supports GPU containers

It is recommended that you use packages compatible with CUDA 10.1 (located in `/usr/bin/cuda-10.1/` in the GPU cluster's filesystem), since this seems to be the main driver installation. For example, `conda install -c pytorch torchvision cudatoolkit=10.1 pytorch` will install Pytorch compatible with CUDA 10.1.

The simplest way of running programs on the GPU nodes is to first submit a job to the `lotus_gpu` queue, then within the job activate a `conda` environment installed in your home directory and run your program. Alternatively, you can open a Singularity container within the job with the dependencies you want and run your program, but this is more complex.

## Interactive mode guide

#### 1. Accessing a GPU node

Once you have access to the `lotus_gpu` queue, you can launch an interactive terminal on a GPU node with the command

`srun --gres=gpu:1 --partition=lotus_gpu --account=lotus_gpu --pty /bin/bash`

You are now in a GPU node (use `nvidia-smi` to see the specs and ignore the "CUDA Version 11.0" label there, you are by default using CUDA 10.1). The full JASMIN filesystem is available from here (home dir, group workspaces, CEDA archive, etc). If you followed the instructions in the [Conda configuration tutorial](https://github.com/ai4er-cdt/resources/wiki/Conda-configuration-on-JASMIN), then `conda` should automatically activate, and you can run your programs from here on the GPU as you would expect.

## Batch mode guide

TODO

## Libraries that integrate with SLURM

### Submitit

### Weights and Biases

### Hydra

### Pytorch Lightning

## Singularity

Singularity is a way of running your programs inside containers on a compute cluster. It has some nice features to be aware of:

- The home directory is automatically mounted, so unlike Docker you aren't working in the isolated container's filesystem by default. Other directories like the AI4ER group workspace can be mounted manually.
- Singularity has its own container library, but most importantly it can pull containers from Dockerhub and use them as Singularity containers. This means you will usually want to use standard Docker containers with a Python installation, like the Anaconda/Pytorch/Tensorflow latest.
- Singularity is designed to easily run jobs across multiple *nodes*, using MPI. The usual way this is done is to use the MPI installation from outside the container (on the GPU cluster), to automatically distribute tasks inside the container according to the number of nodes and GPUs requested in the SLURM queue.

More details on the benefits of Singularity to do GPU computing are [here](https://developer.nvidia.com/blog/how-to-run-ngc-deep-learning-containers-with-singularity/) and [here](https://developer.nvidia.com/blog/docker-compatibility-singularity-hpc/). The Singularity documentation can be found [here](https://sylabs.io/guides/3.7/user-guide/).

### Retrieving Singularity Containers

Although it just saves the container to your home directory, it is sometimes necessary for large containers to download them from the GPU node rather than from the sci server. Use the command

`singularity pull <container-name>.sif docker://<docker-container-tag>`

Replace `docker://` with `shub://` to pull from the Singularity container hub.

### Running Singularity Containers

There are then two important Singularity commands: `shell` and `exec`. Both these commands have two important flags: `--nv` and `-B`. The first enables NVIDIA GPU support inside the container - this is VERY IMPORTANT so you should always use it. The second allows you to mount a directory to the container.

`shell` will run your container and go to an interactive shell inside it. For example:

`singularity shell --nv -B /gws/nop4/j04/ai4er pytorch-latest.sif`

The above command will open a shell inside the `pytorch-latest` container which I pulled from Dockerhub, enable GPU support and mount the AI4ER group workspace to the same path (`/gws/nop4/j04/ai4er`) inside the container, although you can change this path to something simpler like `/ai4er` by adding a colon between the two paths after the `-B` flag, e.g. `/gws/nop4/j04/ai4er:/ai4er`.

`exec` will launch a container then execute the command appended to it. This is the standard way of running programs in containers without using an interactive shell. For example:

`singularity exec --nv pytorch-latest.sif python main.py --mode=train --learning_rate=1e-3 --batch_size=256 --data_dir=/data/imagenet`

The above command will run the container with GPU support and execute the python command inside the container with the specified arguments. You may need to install dependencies which are not in your container image, of course - this can be done by making a bash script which installs dependencies then runs the program, and calling the bash script at the end of `singularity exec`.

The above commands can be used in interactive mode and in batch mode (inside a script).