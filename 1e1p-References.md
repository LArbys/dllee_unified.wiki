### How to setup the `dllee_unified` software
Go into a container (this one we used for the 9/23/2018 tutorial)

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

### How to run the LArCV event display

The LArCV event display (or "RGB" display) can be used to visualize `larcv::EventImage2D` and `larcv::EventROI` data products. Setting the LArCV display up locally can be a challenge. The requirements are `Qt4`, `PyQt4` and `pyqtgraph`. If you are unable to build these three libraries please feel free to contact Vic or Lauren to use a Nevis resource as detailed below.

* Connect to the `lee` machine at Nevis labs with X forwarding
* Type `larbys` to load the environment
* Build LArCV
* Execute the LArCV viewer script on a file containing LArCV data products: `python ~/sw/larcv/mac/view_rgb.py [larcv file]`
