# Install the package 
to install the package, we recommend to use mamba (see link) and choose the channel tomsail where the package has been uploaded

    mamba install -c tomsail telemac

# Create an environment with TELEMAC 

    mamba create -n telemac -c tomsail telemac

# Create an environment with the examples 

    mamba create -n telemac-test -c tomsail telemac-examples
    mamba activate telemac-test