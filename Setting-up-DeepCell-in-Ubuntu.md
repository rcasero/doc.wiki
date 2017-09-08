## Table of Contents

      * [Summary](#summary)
      * [Install dependencies (from the shell in linux)](#install-dependencies-from-the-shell-in-linux)
      * [Keras/Theano configuration](#kerastheano-configuration)
      * [Checks](#checks)
      * [Working with DeepCell code](#working-with-deepcell-code)

Created by [gh-md-toc](https://github.com/ekalinin/github-markdown-toc)

## Summary

[DeepCell](https://github.com/CovertLab/DeepCell) is a python toolbox with CNNs (Convolutional Neural Networks) and post-processing methods for semantic segmentation of cellular images. This code corresponds to the paper:

Van Valen DA, Kudo T, Lane KM, Macklin DN, Quach NT, DeFelice MM, et al. (2016) "Deep Learning Automates the Quantitative Analysis of Individual Cells in Live-Cell Imaging Experiments", PLoS Comput Biol 12(11): e1005177, doi: [10.1371/journal.pcbi.1005177](https://doi.org/10.1371/journal.pcbi.1005177).

The current implementation (28 Jun 2017, [commit b72ee72](https://github.com/CovertLab/DeepCell/tree/b72ee72e972192ceba43b1997b4543dfeb24b568)) is coded for Keras 1 with Theano as the backend.

Here are some brief instructions on how to install the debian packages, create a conda local environment, and install the necessary python packages to work with DeepCell code in Ubuntu 17.04 (Zesty Zapus). This is an alternative to the official instructions ["DeepCell: Getting Started"](https://covertlab.github.io/DeepCell/starting/).


## Install dependencies (from the shell in linux)

    # nVIDIA CUDA drivers and toolkit
    sudo apt install -y nvidia-cuda-dev nvidia-cuda-toolkit
    
    # build tools
    sudo apt install -y cmake
    
    # BLAS library, development version, so that Theano code can be compiled with it
    sudo apt install -y libblas-dev

    # Conda package manager
    if hash conda 2>/dev/null; then
        tput setaf 1; echo "** Conda already installed"; tput sgr0
    else
        tput setaf 1; echo "** Installing conda"; tput sgr0
        
        # download installer
        if [ ! -e Miniconda3-latest-Linux-x86_64.sh ]
        then
            wget https://repo.continuum.io/miniconda/Miniconda3-latest-Linux-x86_64.sh
        fi
        # install conda
        chmod u+x Miniconda3-latest-Linux-x86_64.sh
        sudo ./Miniconda3-latest-Linux-x86_64.sh -b -p /opt/miniconda3
        source ~/.bashrc
    fi
    
    # create conda local environment
    conda create -y --name DeepCell python=2.7
    source activate DeepCell
    
    # install Keras 1
    conda install -y keras=1.1.1 theano=0.9.0
    conda install -y Cython cudnn=5.1 pygpu=0.6.9
    
    # install gcc in conda to avoid CUDA compilation problems
    conda install -y gcc
    
    # install other python packages
    conda install -y matplotlib pillow spyder
    conda install -y scikit-image scikit-learn h5py
    conda install -y -c conda-forge tifffile mahotas
    conda install -y nose pytest
    
    # clear Theano cache. Previous runs of Keras may cause CUDA compilation/version compatibility problems
    theano-cache purge

## Keras/Theano configuration

You can configure Keras in file `~/.keras/keras.json` and Theano in file `~/.theanorc`. I personally find it more reproducible to include the configuration in each python script instead. For example,

    import os
    os.environ['KERAS_BACKEND'] = 'theano'
    
    # access to python libraries
    if 'LIBRARY_PATH' in os.environ:
        os.environ['LIBRARY_PATH'] = os.environ['CONDA_PREFIX'] + '/lib:' + os.environ['LIBRARY_PATH']
    else:
        os.environ['LIBRARY_PATH'] = os.environ['CONDA_PREFIX'] + '/lib'
    
    # configure Theano global options
    os.environ['THEANO_FLAGS'] = 'floatX=float32,device=cuda0'
    
    # configure Theano
    if os.environ['KERAS_BACKEND'] == 'theano':
        import theano
        theano.config.enabled = True
        theano.config.dnn.include_path = os.environ['CONDA_PREFIX'] + '/include'
        theano.config.dnn.library_path = os.environ['CONDA_PREFIX'] + '/lib'
        theano.config.blas.ldflags = '-lblas -lgfortran'
        theano.config.nvcc.fastmath = True
        theano.config.nvcc.flags = '-D_FORCE_INLINES'
        theano.config.cxx = os.environ['CONDA_PREFIX'] + '/bin/g++'
    else :
        raise Exception('No configuration found when the backend is ' + os.environ['KERAS_BACKEND'])
    
    # import and check Keras version
    import keras
    import keras.backend as K
    from keras import __version__ as keras_version
    from pkg_resources import parse_version
    if (parse_version(keras_version) >= parse_version('2.0')):
        raise RuntimeError('DeepCell requires Keras 1 to run')
    
    # configure Keras, to avoid using file ~/.keras/keras.json
    K.set_image_dim_ordering('th') # theano's image format (required by DeepCell)
    K.set_floatx('float32')
    K.set_epsilon('1e-07')


**Note:** `nvcc.flags = -D_FORCE_INLINES` fixes the error `/usr/include/string.h:652:42: error: ‘memcpy’ was not declared in this scope`.

## Checks

Check that you have a working GPU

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

Check that theano can be imported in python by running from the bash

       (DeepCell) $ python -c 'import theano; theano.test()'

## Working with DeepCell code

1. Clone the DeepCell Github repository by running the command

       git clone https://github.com/CovertLab/DeepCell.git
1. Add DeepCell code to the python path.
   1. In Spyder, Tools -> PYTHONPATH manager -> Add path -> `/home/rcasero/Software/DeepCell/keras_version`.
   1. Tools -> Update modules names list.
   1. You may have to close and launch Spyder again.
