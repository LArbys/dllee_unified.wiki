This page contains instructions for building the repository on the GPVMs.

## Get the Code

First, clone the repository and setup the submodules. Best to work on `/uboone/app`. (You only do this the first time you build this repo.)

```
[ tmw@uboonebuild01 larbys ]$ git clone https://github.com/larbys/dllee_unified
...
```

## Setup the submodules (only do this the first time you build the repo.)

Go into the `dllee_unified` folder.

```
[ tmw@uboonebuild01 larbys ]$ cd dllee_unified
[ tmw@uboonebuild01 dllee_unified ]$ git submodule init
[ tmw@uboonebuild01 dllee_unified ]$ git submodule update
```

## Setup dependencies using UPS

Versions as of 6/9/2019 based off of products for uboonecode v08_00_00_13a. (setup implicitly gcc v7_3_0).

Note, running `setup_fnal.sh` sets the following products up. Please run that. You can move onto the next step at that point.

First setup the uboonecode CVMFS product folder


    source /cvmfs/uboone.opensciencegrid.org/products/setup_uboone.sh


TL;DR

```
setup root v6_12_06a -q e17:prof
setup python v2_7_14b
setup numpy v1_14_3 -q e17:p2714b:prof
setup opencv v3_4_2 -q e17
```

### ROOT

    setup root v6_12_06a -q e17:prof

### Python

    setup python v2_7_14b

### Numpy

    setup numpy v1_14_3 -q e17:p2714b:prof

### OpenCV

    setup opencv v3_4_2 -q e17
    

## Configure the shell (should do this each time you use the repo)

```
source configure.sh
```

Note, when running the code or rebuilding, you need to also run

```
source setup_fnal.sh
```

again.

## Build

    source build_fnal.sh


