## use miniconda
It is lightweight and expandable so that you don't download packages that you don't need

* Download the latest installer from [here](https://docs.conda.io/en/latest/miniconda.html#latest-miniconda-installer-links)
* use the instructions [here](https://conda.io/projects/conda/en/latest/user-guide/install/index.html) to install

## Use [conda-forge](https://conda-forge.org/)
Conda-forge is community run and is more updated in terms of wide package support. So in the base env type:
* `conda config --add channels conda-forge`
* `conda config --set channel_priority strict`

This will create a ~/.condarc file that will control the channel priority.

Once this is set, do an update so that all your default packages are replaced by the conda-forge ones:
* `conda update --all`

## Use [mamba](https://github.com/mamba-org/mamba)
Just install mamba on the base env:
* `conda install mamba`

from now on when you need to install a package use: 
* `mamba install <package>`

## Use the base env for running Jupyterlab
The idea is that you have multiple conda envs served to a single Jupyterlab instance running from the base. So
* on the base install jupyterlab: 
* `mamba install jupyterlab`

Also here you install all extensions if there are any.

