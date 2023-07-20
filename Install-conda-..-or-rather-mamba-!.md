# Use miniconda
It is lightweight and expandable so that you don't download packages that you don't need

* Download the latest installer from [here](https://docs.conda.io/en/latest/miniconda.html#latest-miniconda-installer-links)
* use the instructions [here](https://conda.io/projects/conda/en/latest/user-guide/install/index.html) to install

# Use [conda-forge](https://conda-forge.org/)
Conda-forge is community run and is more updated in terms of wide package support. So in the base env type:

    conda config --add channels conda-forge
    conda config --set channel_priority strict

This will create a ~/.condarc file that will control the channel priority.

Once this is set, do an update so that all your default packages are replaced by the conda-forge ones:

    conda update --all

# Use [mamba](https://github.com/mamba-org/mamba)
We recommend to use as it is much faster than the conda package. 

`mamba` is a reimplementation of the conda package manager in C++. The implementations that make it faster are:
* parallel downloading of repository data and package files using multi-threading
* libsolv for much faster dependency solving, a state of the art library used in the RPM package manager of Red Hat, Fedora and OpenSUSE
* core parts of mamba are implemented in C++ for maximum efficiency
(Find out more [here](https://github.com/mamba-org/mamba))

To install mamba, use:

    conda install mamba

from now on when you need to install a package use: 

    mamba install <package>

# JupyterLab
## Use the base env for running Jupyterlab
The idea is that you have multiple conda envs served to a single Jupyterlab instance running from the base. 
So on the base install jupyterlab: 

    mamba install jupyterlab

Also here you install all extensions if there are any.
## Multiple labs
If you need multiple versions of jupyterlab you can create envs for that. In that case, you don't mess with the base but instead

    mamba create -n jlab2 jupyterlab<3 
    mamba create -n jlab3 jupyterlab=3

then activate the one you want and run jupyterlab as you would

    conda activate jlab2
    jupyter lab

## Use environment yaml files
Document your envs in a file so that you can replicate fast if you need.

A typical **myenv.yml** file is :

    name: myenv
    channels:
     - conda-forge"
     - "gbrey" # additional channels if need be
    dependencies:
     - "numpy"
     - "xarray"
     - "pandas"
     - "ipykernel"

More info [here](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html#creating-an-environment-from-an-environment-yml-file)
**Make sure ipykernel is there.**

You can create the env with:

    mamba env create -f myenv.yml`

Once it is created:

    conda activate myenv`
    python -m ipykernel install --name myenv --user`

The last command will create a hook in Jupyterlab.

## Use kernel hooks for any env you've created (see above)
You should run jupyterlab from the base env:

    jupyter lab

Then open a Notebook and choose the kernel (top right) where your previously defined myenv should be present.

## Tips
Don't mix **pypi** and **conda**
When you sense instability delete the env:

    conda env remove -n myenv`

and build it again.
