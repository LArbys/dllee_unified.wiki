### How can I learn what is possible with this software package?
There is a tutorial for LArCV & LArOpenCV located on the MicroBooNE GPVM machines

`/uboone/data/users/vgenty/movies/DL_Tutorial_08162017`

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

### How to run standalone vertexing

* The vertexing code "main function" is a python script: `$LARCV_BASEDIR/app/LArOpenCVHandle/cfg/mac/run_reco.py`. If you execute this script you should see the following output. 
```
CFG     = str(sys.argv[1])
ANAFILE = str(sys.argv[2])
PGRFILE = str(sys.argv[3])
INFILE  = str(sys.argv[4])
OUTDIR  = str(sys.argv[5])
```
The input arguments are as follows
1. Vertexing configuration file, which can be found in the `Production_Config` repository in the LArbys group located [here](https://github.com/LArbys/Production_Config/tree/master/cfg). The configs for the vertexing code start with `prod_fullchain_ssnet_combined_newtag`. There are two strings to remember. The first is `extbnb` in the name means that its for data files. These are larcv files which do not have the `image2d_segment_tree` TTree. The second is `base` which means the `image2d_segment_tree` exists. Do not assume this tree exists because your files is MC. Always open the supera file and confirm whether or not you see this TTree.
2. Analysis file output name. In the production code this argument is "vertexana". This file contains vertex analysis TTrees for analysis.
3. LArCV file output name. In the production code this argument is "vertexout". This file contains the reconstructed vertex in a `larcv::EventPGraph` data product.
4. Input file to vertexing. This file must contain a `larcv::EventROI` data product which represents the cROI, a collection of `larcv::Image2D` which represents the SSNet image, and a single `larcv::Image2D` which represents the ADC image.
5. The output directory where you want the output analysis and larcv files to end up

* Modifying the vertexing configuration is simple. The configuration block we care about is `LArbysImage`. Here we can change things like the ADC image producer, whether or not to mask thoroughgoing or stopping cosmic ray pixels. The `ImageClusterManager` block defines the specific modules located in `LArOpenCV` which will reconstruct the vertex based on the ADC, track, and shower images.

* If you open up the analysis output file `vertexana.root` you will find a few TTrees.
 
  * `NuFilterTree`

    * `selected1L1P` - topological check for exactly 1 lepton (>35 MeV) and 1 proton (>60 MeV) at truth level (no consistent cuts on neutral particles)
  * `MCTree`

    * `energyInit` - true neutrino energy in MeV

    * `energyDeposit` - un-validated parameter

  * `ShapeAnalysis` - superseded in the 1e1p analysis

  * `MatchAnalysis` - superseded in the 1e1p analysis

  * `SecondShowerAnalysis` - Only currently used in the 1mu1p analysis

  * `VertexTree`

    * `tx`,`ty`,`tz` - true vertex position

    * `scex`, `scey`, `scez` - true vertex position after space charge correction

    * `x`,`y`,`z` - reconstructed vertex position

    * `scedr` - distance between space charge corrected true vertex position and reco vertex position

### Dumping the image on your local machine

* Navigate to `$LARCV_BASEDIR/app/LArOpenCVHandle/ana/dump_img/local/` and locate two python scripts

  * Use `dump_ssnet.py` to dump the reconstructed vertex location on top of the "SSNet image". The SSNet image is an image which pixels labelled as either track (yellow) or shower (cyan).

  * Use `dump_img.py` to dump the reconstructed vertex location on top of the ADC image with `cmap='jet'`.

* Make a temporary folder for the output `png` files.
* Execute either of the two scripts described above
* You will see three images produced with the reconstructed vertex denoted by a yellow star. You should also see the colored outline for each reconstructed cluster. 
