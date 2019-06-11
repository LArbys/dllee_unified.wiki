*IMPORTANT*: You need to be able to log into `uboonebuild02.fnal.gov`.

This machine runs *SL7*, which is required for running `pytorch`.

# Starting a new build

## Create a new folder for your code

This should probably be in your `/uboone/app` folder: `/uboone/app/users/[your username]`

    cd /uboone/app/users/neutrinoperson
    mkdir uboonecode
    cd uboonecode

setup uboone cvmfs

    source /cvmfs/uboone.opensciencegrid.org/products/setup_uboone.sh

We setup `uboonecode`. Note that the version used below is current as of 6/11/2019. This updates over time.  You can get a list of versions using

```
[ neutrinoperson@uboonebuild02 uboonecode ]$ ups list -aK+ uboonecode
...
"uboonecode" "v08_00_00_13a" "Linux64bit+3.10-2.17" "e17:prof" "" 
...
```

To setup uboonecode

    setup uboonecode v08_00_00_13a -q e17:prof

and then setup a new build environment

     mrb newDev

Setup the local products folder (note that the version will change)

    source localProducts_larsoft_v08_05_00_06_e17_prof/setup

Next, get the source code, as we'll be setting up a non-tagged branch (for now). Note that this will get merged into the main tagged brances at some point. Go to the `srcs` directory and

    cd srcs
    mrb g uboonecode
    mrb g ubcv
    cd uboonecode 
    git checkout -b v08_00_00_13a v08_00_00_13a
    cd ../ubcv
    git checkout feature/tmw_ubdl_ssnetintegration
    git submodule init
    git submodule update

Setup the environment

    mrbsetenv
    


Now, we build the module

    mrb i

## Running the module: CPU mode

This will cover instructions to run it interactively (again on uboonebuild02).

A path to an example file can be found here (for now):

    /pnfs/uboone/overlay/uboone/reconstructed/prod_v08_00_00_13/prodgenie_bnb_nu_uboone_overlay_mcc9.0/run1_reco2

First, we need to place the weight files. Copies are stored at:

```
[ tmw@uboonebuild01 ubssnet ]$ pwd
/uboone/app/users/tmw/dl_model_files/ubssnet
[ tmw@uboonebuild01 ubssnet ]$ ls -lh
total 354M
-rw-r--r-- 1 tmw microboone 59M Mar  7 19:01 mcc8_caffe_ubssnet_plane0.pytorchscript
-rw-r--r-- 1 tmw microboone 59M Mar  7 19:01 mcc8_caffe_ubssnet_plane1.pytorchscript
-rw-r--r-- 1 tmw microboone 59M Mar  7 19:01 mcc8_caffe_ubssnet_plane2.pytorchscript
```

When the code runs, these files will be searched for in the `FHICL_FILE_PATH` (until someone asks us to do this in a less hacky way).
    



    