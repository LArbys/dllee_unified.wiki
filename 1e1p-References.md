### How to setup the `dllee_unified` software
Go into the container we used for the 9/23/2018 tutorial

`singularity shell singularity-dllee-unified-09242018_test20.img`

Next load the CERN ROOT environment

`source /usr/local/bin/thisroot.sh`

Finally go to the dllee_unified top level directory

`cd /usr/local/share/dllee_unified`

and setup the software package

`source configure.sh`

### How to edit the singularity image file
Pass the `--writeable` flag to the singularity program with root user permission

`sudo singularity shell --writable singularity-dllee-unified-09242018_test20.img`

