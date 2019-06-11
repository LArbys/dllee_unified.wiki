*IMPORTANT*: You need to be able to log into `uboonebuild02.fnal.gov`.

This machine runs *SL7*, which is required for running `pytorch`.

# Starting a new build

## Create a new folder for your code

This should probably be in your `/uboone/app` folder: `/uboone/app/users/[your username]`

    cd /uboone/app/users/neutrinoperson
    mkdir uboonecode
    cd uboonecode

setup uboone cvmfs

    source /cvmfs/uboone.opensciencegrid.org/products/setup

We setup `uboonecode`. Note that the version used below is current as of 6/11/2019. This updates over time.  You can get a list of versions using

```
[ neutrinoperson@uboonebuild02 uboonecode ]$ ups list -aK+ uboonecode
...
"uboonecode" "v08_00_00_13a" "Linux64bit+3.10-2.17" "e17:prof" "" 
...
```

To setup uboonecode

    setup uboonecode v08_00_00_13a -q e17:prof

Next, get the source code, as we'll be setting up a non-tagged branch (for now). Note that this will get merged into the main tagged brances at some point. Go to the `srcs` directory and

    cd srcs
    mrb g uboonecode
    mrb g ubcv
    cd uboonecode 
    git checkout -b v08_00_00_13a v08_00_0013a
    cd ../ubcv
    git checkout feature/tmw_ubdl_ssnetintegration
    git submodule init
    git submodule update

Now, we build the module

    mrb i

## Running the module


    



    