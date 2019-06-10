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
Submodule 'Geo2D' (https://github.com/LArbys/Geo2D) registered for path 'Geo2D'
Submodule 'LArCV' (https://github.com/LArbys/LArCV) registered for path 'LArCV'
Submodule 'LArOpenCV' (https://github.com/NevisUB/LArOpenCV) registered for path 'LArOpenCV'
Submodule 'cilantro' (https://github.com/nutufts/cilantro) registered for path 'cilantro'
Submodule 'larlite' (https://github.com/LArLight/larlite) registered for path 'larlite'
Submodule 'larlitecv' (https://github.com/LArbys/larlitecv) registered for path 'larlitecv'
[ tmw@uboonebuild01 dllee_unified ]$ git submodule update
```

## Setup dependencies using UPS

Versions as of 6/9/2019 based off of products for uboonecode v08_00_00_13a. (setup implicitly gcc v7_3_0)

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

    setup opencv v3_4_6 -q e17
    

## Configure the shell (should do this each time you use the repo)

```
source setup_fnal.sh
source configure.sh
```

## Build

    source build_for_ups.sh


