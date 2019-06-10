## Setup a new uboonecode development environment

setup the uboone cvmfs

    source /cvmfs/uboone.opensciencegrid.org/products/setup_uboone.sh

Make a folder somewhere in your `/uboone/app` location

    cd /uboone/app/users/tmw/
    mkdir -p larbys/ubdlintegration
    cd larbys/ubdlintegration
  
Setup uboonecode version you want

    setup uboonecode v08_00_00_13a -q e17:prof

Start a new dev environment for MRB

    mrb newDev

Setup the local products folder

    source localProducts/something/setup

Get the sources

    cd srcs
    mrb g uboonecode
    mrb g ubcv

The key repository is `ubcv`. This contains the integration modules.

Go into `uboonecode` and `ubcv` and setup the right branches

    cd uboonecode
    git checkout -b v08_00_00_13a v08_00_00_13a
    cd ../ubcv
    git checkout tmw_dllee_integration

Setup the environment

    mrbsetenv

Build and install

    mrb i



  