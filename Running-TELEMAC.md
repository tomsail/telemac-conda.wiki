# Check that the package works 
This package has been built with the same architecture as the [openTELEMAC repository](https://gitlab.pam-retd.fr/otm/telemac-mascaret).

To check that the environment is correctly installed, first activate your conda environment :

    mamba activate telemac
then try to compile the binaries from the sources: 

    compile_telemac.py

# Run an example 
For the sake of space, this package does **not** comport the examples & notebooks.

We suggest to download the latest tag **v8p4** on the [openTELEMAC repository](https://gitlab.pam-retd.fr/otm/telemac-mascaret/-/tree/v8p4r0?ref_type=tags): 

    git clone https://gitlab.pam-retd.fr/otm/telemac-mascaret.git`
    cd telemac-mascaret
    git checkout -b v8p4r0`
    git pull origin v8p4r0`


go to any example and run it: 

    cd examples/tomawac/Manche
    tomawac.py tom_manches.cas




