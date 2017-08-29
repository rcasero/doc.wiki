
**(Work in progress) The fork is not working yet. I'm writing my notes and modifying code little by little.**


# Table of Contents

   * [Table of Contents](#table-of-contents)
   * [Motivation](#motivation)
   * [GPU drivers and python package manager](#gpu-drivers-and-python-package-manager)
   * [Create conda virtual environments](#create-conda-virtual-environments)
   * [Checking your GPU set-up](#checking-your-gpu-set-up)
   * [Preparing virtual environment to run DeepCell (with Keras 1)](#preparing-virtual-environment-to-run-deepcell-with-keras-1)
   * [Checking your python set-up](#checking-your-python-set-up)
   * [References](#references)

Created by [gh-md-toc](https://github.com/ekalinin/github-markdown-toc)

# Motivation

[DeepCell](https://simtk.org/projects/deepcell) is python code that implements the Convolutional Neural Network (CNN) architectures from van Valen et al. (2016).

I had some trouble getting the original code by David van Valen working on a fresh Ubuntu Xenial 16.04. These are my notes, an alternative to the official instructions ["DeepCell: Getting Started"](https://covertlab.github.io/DeepCell/starting/), to get DeepCell running.

DeepCell works with the outdated version 1 of Keras.

# GPU drivers and python package manager

1. Make sure you are using the nVIDIA drivers, instead of `xserver-xorg-video-nouveau`.
1. Install NVIDIA CUDA development files

       sudo apt-get install nvidia-cuda-dev nvidia-cuda-toolkit
1. Install [conda](https://conda.io/docs/intro.html)
   1. Download the [Miniconda bash installer](https://conda.io/miniconda.html) (e.g. for linux 64-bit, `Miniconda2-latest-Linux-x86_64.sh`).
   1. Make the script executable and run it as root

          cd ~/Downloads
          chmod u+x Miniconda2-latest-Linux-x86_64.sh
          sudo ./Miniconda2-latest-Linux-x86_64.sh
   1. When it asks for the install destination, select `/opt/miniconda2`, rather than the default `/home/rcasero/miniconda2`.
   1. "Do you wish the installer to prepend the Miniconda2 install location to PATH in your /home/rcasero/.bashrc ? [yes|no]". Select yes.

# Create `conda` virtual environments

The official [Getting Started with DeepCell](https://covertlab.github.io/DeepCell/starting/) wiki uses `pyenv` to create virtual environments. We are going to use `conda` instead (e.g. it makes it easier to install current versions of Keras with the `pygpu` package dependency).

1. Create a conda environment for DeepCell, making sure it uses python 2.x

       conda create --name DeepCell python=2
1. Activate the conda environment that you intend to run

       source activate DeepCell

# Checking your GPU set-up

1. Check that you have a working GPU

       (DeepCell) $ nvidia-smi
       Mon Jun 19 10:29:03 2017      
       +-----------------------------------------------------------------------------+
       | NVIDIA-SMI 375.66                 Driver Version: 375.66                    |
       |-------------------------------+----------------------+----------------------+
       | GPU  Name        Persistence-M| Bus-Id        Disp.A | Volatile Uncorr. ECC |
       | Fan  Temp  Perf  Pwr:Usage/Cap|         Memory-Usage | GPU-Util  Compute M. |
       |===============================+======================+======================|
       |   0  Quadro K4000        Off  | 0000:01:00.0      On |                  N/A |
       | 30%   43C    P8    12W /  87W |    667MiB /  3016MiB |      0%      Default |
       +-------------------------------+----------------------+----------------------+
                                                                                       
       +-----------------------------------------------------------------------------+
       | Processes:                                                       GPU Memory |
       |  GPU       PID  Type  Process name                               Usage      |
       |=============================================================================|
       |    0      1372    G   /usr/lib/xorg/Xorg                             365MiB |
       |    0      1974    G   compiz                                         154MiB |
       |    0      2283    G   ...el-token=493C1790BE0AE309A3CB57689C7C3E71   146MiB |
       +-----------------------------------------------------------------------------+

# Preparing virtual environment to run DeepCell (with Keras 1)

1. Install Ubuntu package dependencies if you don't already have them

       sudo apt-get -y update
       sudo apt-get install -y git curl g++ make build-essential libssl-dev zlib1g-dev libbz2-dev libreadline-dev libsqlite3-dev
1. Install python dependencies

       conda install keras=1.1.1 pywavelets=0.5.2 scikit-learn=0.18.1 scikit-image=0.13.0 matplotlib=2.0.2 \
       ipython=5.3.0 cudnn=5.1 spyder
       conda install -c conda-forge mahotas=1.4.3 palettable=3.0.0
1. Configure Keras in one of two ways:
   * If you want the same Keras configuration in all your environments, create/edit file `~/.keras/keras.json` to have the contents

          {
              "image_dim_ordering": "th",
              "epsilon": 1e-07,
              "floatx": "float32",
              "backend": "theano"
          }
   * If you want to have different configurations in each project, add this code to your project (e.g. at the top of your python script)

          import os
          import keras
          os.environ['KERAS_BACKEND'] = 'theano'
          reload(keras.backend)
          keras.backend.set_image_dim_ordering('th')
          keras.backend.set_epsilon(1e-07)
          keras.backend.set_floatx('float32')
1. Configure Theano to use the GPU, creating/editing `~/.theanorc` (changing `/home/rcasero` below to your own home path)

       [global]
       device = cuda0
       floatX = float32
       
       [lib]
       cnmem=0.5
       
       [dnn]
       enabled = True
       include_path = /home/rcasero/.conda/pkgs/cudnn-5.1-0/include
       library_path = /home/rcasero/.conda/pkgs/cudnn-5.1-0/lib
       
       [nvcc]
       flags = -D_FORCE_INLINES
   **Note 1:** `cnmem=0.5` instructs to use 50% of the GPU's memory.

   **Note 2:** `dnn.enabled = True` enables use of the NVIDIA CUDA Deep Neural Network library (cuDNN).

   **Note 3:** `nvcc.flags = -D_FORCE_INLINES` fixes the error `/usr/include/string.h:652:42: error: ‘memcpy’ was not declared in this scope`.

1. Clone the DeepCell Github repository by running the command

       git clone https://github.com/CovertLab/DeepCell.git
1. Add DeepCell code to the python path.
   1. In Spyder, Tools -> PYTOHNPATH manager -> Add path -> `/home/rcasero/Software/DeepCell/keras_version`.
   1. Tools -> Update modules names list.
   1. You may have to close and launch Spyder again.

# Checking your python set-up

1. Check that theano can be imported in python by running from the bash

       (DeepCell) $ python -c 'import theano; theano.test()'

# References

Van Valen DA, Kudo T, Lane KM, Macklin DN, Quach NT, DeFelice MM, et al. (2016) "Deep Learning Automates the Quantitative Analysis of Individual Cells in Live-Cell Imaging Experiments", PLoS Comput Biol 12(11): e1005177, doi: [10.1371/journal.pcbi.1005177](https://doi.org/10.1371/journal.pcbi.1005177).
