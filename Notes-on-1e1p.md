Table of Contents
=================

  * [How can I learn what is possible with this software package?](#how-can-i-learn-what-is-possible-with-this-software-package)
  * [How to setup the dllee_unified software](#how-to-setup-the-dllee_unified-software)
  * [How to edit the singularity image file](#how-to-edit-the-singularity-image-file)
  * [How to run the LArCV event display](#how-to-run-the-larcv-event-display)
  * [How to run standalone vertexing](#how-to-run-standalone-vertexing)
  * [Dumping the image on your local machine](#dumping-the-image-on-your-local-machine)
  * [How to edit the vertexing code (where is it's home?)](#how-to-edit-the-vertexing-code-where-is-its-home)
  * [Converting the PKL file to a ROOT file](#converting-the-pkl-file-to-a-root-file)
  * [Location of 1e1p analysis code](#location-of-1e1p-analysis-code)
  * [What is this cosmic ray tagging algorithm?](#what-is-this-cosmic-ray-tagging-algorithm)
  * [Executing the 1e1p analysis outside DL production](#executing-the-1e1p-analysis-outside-dl-production)
  * [Running the LArLite based shower reco code](#running-the-larlite-based-shower-reco-code)
  * [Running the Flash Match after the 1e1p analysis](#running-the-flash-match-after-the-1e1p-analysis)
  * [1e1p analysis variables for nue selection](#1e1p-analysis-variables-for-nue-selection)
  * [Connecting to Tufts and Production Data Location](#connecting-to-tufts-and-production-data-location)
  * [Using the hopper machine](#using-the-hopper-machine)
  * [Playing with the 1e1p pickle file](#playing-with-the-1e1p-pickle-file)
  * [Cut based 1e1p analysis](#cut-based-1e1p-analysis)
  * [Dumping data from DL Production](#dumping-data-from-dl-production)
  * [Making the stacked plot](#making-the-stacked-plot)
  * [Using Zarko's tool](#using-zarkos-tool)
  * [Likelihood based 1e1p analysis](#likelihood-based-1e1p-analysis)

## How can I learn what is possible with this software package?
There is a tutorial for LArCV & LArOpenCV located on the MicroBooNE GPVM machines

`/uboone/data/users/vgenty/movies/DL_Tutorial_08162017`

## How to setup the `dllee_unified` software
Go into a container (this one we used for the 9/23/2018 tutorial)

`singularity shell singularity-dllee-unified-09242018_test20.img`

Next load the CERN ROOT environment

`source /usr/local/bin/thisroot.sh`

Finally go to the dllee_unified top level directory

`cd /usr/local/share/dllee_unified`

and setup the software package

`source configure.sh`

## How to edit the singularity image file
Pass the `--writeable` flag to the singularity program with root user permission

`sudo singularity shell --writable singularity-dllee-unified-09242018_test20.img`

## How to run the LArCV event display

The LArCV event display (or "RGB" display) can be used to visualize `larcv::EventImage2D` and `larcv::EventROI` data products. Setting the LArCV display up locally can be a challenge. The requirements are `Qt4`, `PyQt4` and `pyqtgraph`. If you are unable to build these three libraries please feel free to contact Vic or Lauren to use a Nevis resource as detailed below.

* Connect to the `lee` machine at Nevis labs with X forwarding
* Type `larbys` to load the environment
* Build LArCV
* Execute the LArCV viewer script on a file containing LArCV data products: `python ~/sw/larcv/mac/view_rgb.py [larcv file]`

## How to run standalone vertexing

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

## Dumping the image on your local machine

* Navigate to `$LARCV_BASEDIR/app/LArOpenCVHandle/ana/dump_img/local/` and locate two python scripts

  * Use `dump_ssnet.py` to dump the reconstructed vertex location on top of the "SSNet image". The SSNet image is an image which pixels labelled as either track (yellow) or shower (cyan).

  * Use `dump_img.py` to dump the reconstructed vertex location on top of the ADC image with `cmap='jet'`.

* Make a temporary folder for the output `png` files.
* Execute either of the two scripts described above
* You will see three images produced with the reconstructed vertex denoted by a yellow star. You should also see the colored outline for each reconstructed cluster. 

## How to edit the vertexing code (where is it's home?)
* The LArCV module which executes the vertex reconstruction code is called `LArbysImage` and is located in the `$LARCV_BASEDIR/app/LArOpenCVHandle` directory. This LArCV module does not execute the vertex finding code but rather prepares the image for the vertex finding algorithms. The image is translated from 4 bytes floating point `larcv::Image2D` format to 1 bytes unsigned integer `cv::Mat` format. 
* The vertexing core algorithms are in the `LArOpenCV` framework located [here](https://github.com/NevisUB/LArOpenCV/tree/fmwk_update). The algorithms of interest are detailed in the instructional video located on the MicroBooNE GPVMs. If you just want the details now, the following codes reconstruct the vertex from track-track or track-shower seeds
  
   * [Shower vertex finding](https://github.com/NevisUB/LArOpenCV/blob/fmwk_update/LArOpenCV/ImageCluster/AlgoModule/ShowerVertexScan.cxx)
   * [Track vertex finding](https://github.com/NevisUB/LArOpenCV/blob/fmwk_update/LArOpenCV/ImageCluster/AlgoModule/TrackVertexScan.cxx)
   * [Vertex scan 3D](https://github.com/NevisUB/LArOpenCV/blob/fmwk_update/LArOpenCV/ImageCluster/AlgoClass/VertexScan3D.cxx)

* You can find the full list of module executed by the vertex finding code in one of the production configuration files. Take a look at the `ImageClusterManager` configuration block.

## Converting the PKL file to a ROOT file
* You can convert the pickle file into a ROOT file using a tool located in the ana directory of LArOpenCVHandle. Head to `$LARCV_BASEDIR/app/LArOpenCVHandle/ana/intermediate_file` and execute the `intermediate_file.py` script. The input arguments are the pickle file, a number (in DL production this represents the the `jobid`), and the output directory where you want the root file to be written to. The output files is called `intermediate_file_[NUM].root`

## Location of 1e1p analysis code
* The 1e1p reconstruction and analysis code is located inside the LLCVProcessor event analysis framework `$LARLITECV_BASEDIR/app/LLCVProcessor`
* The location of the 1e1p code is in the `InterTool` directory at `InterTool/Sel/NueID`. The function which executes the reconstruction and analysis is called `Select()`.
* The analysis TTree branch variables, variables for cut & likelihood based selections, are described at a wiki page [here](https://github.com/LArbys/dllee_unified/wiki/SelNueID-Branch-Variables)

## What is this cosmic ray tagging algorithm?
* The cosmic ray tagging algorithm, called `CosmicTag` attempts to follow lines starting at the image boundary. The header and source code for this algorithm are located in the `$LARLITECV_BASEDIR/app/LLCVProcessor/InterTool/Sel/NueID` folder.
* You can play around with the cosmic ray tagging algorithm using your own image by navigating to the `unit` directory. Inside you can execute the standalone cosmic ray tagging algorithm on an arbitrary input image and with an arbitrary dead wire configuration

## Executing the 1e1p analysis outside DL production
* Head over to the `$LARLITECV_BASEDIR/app/LLCVProcessor/InterTool/Sel/NueID/mac` directory and find the desired script given your set of input files. If you ssnet, tagger, and supera file are 3 separate files please use the `inter_ana_nue_server.py` script. If those 3 files are combined please use the `inter_ana_nue.py` script.
* You will need a configuration file to specify the run time parameters for the algorithm. The configuration files are located in the Production_Config repository located (here)[https://github.com/LArbys/Production_Config]. In particular if you are reconstructing MC events you should use (this)[https://github.com/LArbys/Production_Config/blob/master/cfg/nueid/inter_nue_mc.cfg] config. If you are reconstructing data events (no `image2d_segment_tree`)  use (this)[https://github.com/LArbys/Production_Config/blob/master/cfg/nueid/inter_nue_data.cfg] config.
* Executing the script requires a few inputs files. You will need the supera, tagger, ssnet, pgraph, and reco2d files.
* The script will produce three output files

   * `nueid_ana.root`: A flat TTree of analysis variables for 1e1p selection
   * `nueid_lcv_out.root` : A file containing larcv data products for the reconstructed particles, and the cosmic tagged image
   * `nueid_ll_out.root` : A file containing the larlite data products for the reconstruction showers and tracks. In this code we store a `larlite::track` object for each reconstructed cluster. The track holds the dQdx information and is used for flash matching

* There are a couple arguments at the end to note. You must specify whether the sample is MC or not. You must always provide a `NUM` which goes into the output file names
* If you open the script you will see an important function named `SetDebug(bool)` being called. When a true value is passed to this function an image is produced in the `cpng` directory. In this image you can see the reconstructed vertex location at the center of the image, the tagged cosmic rays, and the particle clusters
* If you open up the image you will see something like this:

![aho](https://www.nevis.columbia.edu/~vgenty/public/plane_img_7146_64_3219_0_0.png)

* This is a analysis 1e1p image. You see a variety of shapes and colors ontop on a black background.
   
  * Down is in the positive Z direction
  * Left to right is the positive X direction
  * The green line represents tagged cosmic rays, these are done per plane independently and does not use any 3D information
  * The vertex is always at the center of the image - that is what InterTool is meant to do, put the vertex at the center
  * There are two cyan colored lines coming out of the vertex, these are two optimized particle directions which best represent the project particle trajectory. These two cyan lines are used to match across planes.
 
    * To match across planes we use the IoU metric. It is essentially looking for time overlay between two objects  on different planes and maximizing the overlap.

  * There are two yellow triangles bounding the cyan lines. These triangles are used to create some analysis parameters such as getting the 2D width and length
  * There is also two red polygons on the image, these are the convex hulls for the reconstructed 2D objects. The convex hull is a minimally bounding polygon which is used to measure the defect locations and gives a sense of the overall shape of the cluster and can help us determine whether or not an object is shower like or not
  * There are two straight lines you can see (orange) on the image. These are created to estimate the 3D dQ/dx of the particle. We estimate the 3D direction using a code borrowed from shower reco, then we create a straight 3D line, project it onto the plane and then measure the dQ/dx along the line.
  * The darker blue triangles are pointed in the 2D direction of the particle cluster and is set as a fixed 60 pixels (18 centimeters) distance from the end of the cyan cluster. This number we will tune at some point but gives us some handle for knowing if there is detached charge.


## Running the LArLite based shower reco code
* You may want to run the larlite based shower reconstruction in standalone mode outside the DL production.
* The script is located in the `LLCVProcessor/DLHandshake/mac` directory.

  * Some scripts are un-related
  
    * `run_MCDump.py` - dumps the `EventMCINFO_DL` tree
    * `run_PMTPrecuts.py` - makes an analysis PMT precuts code
    * `run_TaggerDump.py` - analyzes the `larlite::event_userinfo` produced by the cosmic ray tagger

  * The main script is is `reco_recluster_shower.py` and required the following inputs
  
    * `PGRAPH_FILE` : the output of the 1e1p code, a file like `nueid_lcv_out.root` file
    * `HIT_FILE` : The file containing the `larlite::hit` data product. Recall the shower reconstruction is based on reconstructed hits.
    * `MCINFO_FILE` : not necessary, can provide the word "INVALID"
    * `OUTPUT_DIR` : the output directory location
    * `REQPDG` : not needed, provide any integer
    * `RECLUSTER` : 0 to not recluster, 1 to run reclustering
    * `IS_MC` : 0 if it's data, 1 if it's MC
    * `CONFIG` : config files from taken from the `Production_Config` repo
* Executing the script `python $LARLITECV_BASEDIR/app/LLCVProcessor/DLHandshake/mac/reco_recluster_shower.py`. The config file for the shower reco code is located (here)[https://github.com/LArbys/Production_Config/blob/master/cfg/shower/config_nueid.cfg]
   
    * This produces the larlite shower data product in a TTree called `shower_dl_tree`
    * You can view this file with `evd.py` event display

## Running the Flash Match after the 1e1p analysis

* The flash match code is run using reconstructed tracks from the 1e1p analysis as input to form a shape only chi2 between hypothesis and reconstructed flash
* The script is located here `$LARLITECV_BASEDIR/app/LLCVProcessor/InterTool/Sel/FlashMatch/mac` and is called `inter_ana_nue_flash.py` and requires the following arguments

   * `SUPERA_FILE` : file which contains the ADC `larcv::Image2D` data product
   * `PGRAPH_FILE` : The `vertexout.root` from the vertexing stage
   * `TRK_FILE` : The `nueid_ll_out.root` file which contains the larlite track data product for each reconstructed particle. The larlite tack particle contains the dQdx information
   * `FLASH_FILE` : The file containing the reconstructed flashes
   * `CONFIG` : From the Production_Config github repository under the folder labelled `flash`
   * `NUM` : A number to go into the output file name
   * `IS_MC` : either 0 or 1 it does not matter
   * `OUT_DIR` : The output directory for the analysis files
* The config we are using for MC is called `inter_nue_flash_mc.cfg`

## 1e1p analysis variables for nue selection
* The SelNueID TTree is located in `nueid_ana.root` file
* You can find the list located on this wiki (here)[https://github.com/LArbys/dllee_unified/wiki/SelNueID-Branch-Variables]

## Connecting to Tufts and Production Data Location
* `ssh [tufts_user_name]@[login|fastx-dev.cluster].tufts.edu`
* The shared space on Tufts is located here: `/cluster/kappa/90-days-archive/wongjiradlab`

   * Outside the container you need to use /cluster/kappa/90-days-archive/wongjiradlab`
   * Inside the container you need to use /cluster/kappa/wongjiradlab`

* The data lives in `/cluster/kappa/90-days-archive/wongjiradlab/larbys/data/db`
 
   * For each sample, there is a corresponding directory. For example, the current nue signal sample is `mcc8v7_nue_signal_overlay`. Within those directories, there are `stage1`, and `stage2` directories. `stage1` contains the supera, tagger, opreco, reco2d, ssnet, and mcinfo files. `stage2` contains any file produced by the vertexing algorithm and beyond.
   * If you look in the `stage21 folder, each production release has a label called `testXX` there `XX` is the major version number. It's called `test` because no one told Vic what to do in the beginning. The bare `testXX` directory contains the output of the vertexing code. You will also see `testXX_tracker_A`, `testXX_nueid_B`, and `testXX_likelihood_ABC` which are the 3D tracker output, the 1e1p reconstruction, and the combined cut and likelihood based selections output.

## Using the hopper machine
* Using the hopper machine is nice because of abundance of RAM and CPU cores. To use hopper effectively for the DL analysis you will need some python packages which are not preinstalled. You can place the following bash function into your bashrc to load the analysis environment. It's controlled by vic, but you all know the password.

  * 
```
loadnevis() { source /usr/nevis/adm/nevis-init.sh; module load root/06.08.06; module load opencv/3.1.0; source /data/vgenty/sw/virtualenv/venv/bin/activate; }
```

* You can go into a juypter shell by executing the following command `juypter notebook --no-browser`. 
* If you are on the Nevis labs internal network you can forward the port on hopper to your local machine by executing the following ssh command on your local machine: `ssh -N -f -L localhost:[port]:localhost:[port] [username]@hopper.nevis.columbia.edu`. It's a bit more annoying if you are offsite, but it can still be done using double hop trickery through houston: `ssh -L [port]:localhost:[port] [user]@houston.nevis.columbia.edu ssh -L [port]:localhost:[port] -N [user]@hopper.nevis.columbia.edu`
* You can then follow your own personal link given to you by juypter to open up the notebook environment.


## Playing with the 1e1p pickle file
* The 1e1p pickle file is called either `nue_selected_df.pkl` or `nue_ll_df.pkl` depending on whether you want to study the cut of likelihood based selections. You can find a list of available variables located (here)[https://github.com/LArbys/dllee_unified/wiki/1e1p-Analysis-Variables]
* This analysis is entirely done in the python library called pandas. Here are a few short cuts to get started

  * `df.query("cut_value")` to return a dataframe satisfying the cut value
  * `df.groupby(RSE).head(1)` to take the first vertex per event. RSE=['run','subrun','event']. Usually used to study the event wise efficiency
  * `def function(row,arg1): return 0.0`
  * `df.apply(functions,args=(arg1,),axis=1)` apply a function (bullet point above) for each row in pandas data frame
  * Combining two data frames on an index is easy: df2 = d0.join(df1)
  * Appending two data frames is easier df2 = d0.append(df1,ignore_index=True)

* We also use the python `matplotlib` library frequently inside the notebook

## Cut based 1e1p analysis
* At the workshop we played with some analysis file from the `test19` version of production. This was already copied for you to a directory on hopper: `/data/vgenty/dl/test19/likelihood_aa`.
* The cut based analysis is detailed at the following MicroBooNE docdb entry: [docid=17497](https://microboone-docdb.fnal.gov/cgi-bin/private/RetrieveFile?docid=17497)
* If you head over the the `LArOpenCVHandle/ana/likelihood/nue` directory you will find the nue selection script for the cut based analysis. You will also find the list of nominal cuts applied to the in the `txt` directory. In fact this text file lies in the Production_Config repository and can be configured at production runtime. The `nominal_cuts.txt` file is located (here)[https://github.com/LArbys/Production_Config/blob/master/cfg/postcuts/nominal_cuts.txt].

  * The first row of cuts: `(c01==1 & c02==1 & c34==1 & c36==1 & c37==1)` are for cosmic ray rejection

* You can refer to the 1e1p Analysis variables wiki page to see what all the variables are. Pay particular attention to the variables which start with "c" as these are the cut booleans. If you want the details have a look in `$LARCV_BASEDIR/app/LArOpenCVHandle/ana/likelihood/nue/lib/cuts.py`

## Dumping data from DL Production
* Head to the fastx-dev machine at Tufts, then to the following directory `/cluster/kappa/90-days-archive/wongjiradlab/larbys/data/db/rse`
* Make a new folder and call it anything

  * Inside the newly created folder make a text file with run/subrun/event comma separated with a new line denoting individual events
  * Make an output directory
  * Call `../extract_dl_new.py` with `python`. The first input is the text file containing the run/subrun/event.
  * You will also have to know the prefix of the file name you want to pull out and which particular stage they are produced in. Some examples are `supera` (1), `taggeroutv2-larcv` (1), `ssnetserveroutv2-larcv` (1),  `vertexout` (2), `reco2d` (1). Copy the data off to somewhere else to continue analysis. You can combine files together using `llhadd` (or `hadd`...)

## Making the stacked plot
* It was an interactive tutorial which required the `fluxrw`, `mc_information`, and `pot_scrape` files and a few more.
* Applying the good runs list is crucial to having decent Data/MC agreement

  * Take a look at this doc db post: [docid=13933](https://microboone-docdb.fnal.gov/cgi-bin/private/ShowDocument?docid=13933)
  * We simply loaded it up in pandas: `good_runs_df = pd.read_csv("goodruns_intersec_all_runs.txt")

* We also needed the PMT precuts for each data sample
* The example ipython notebook is located (here)[https://www.nevis.columbia.edu/~vgenty/public/stacked_example.ipynb]
* Selecting the "best vertex per event" in the cut based analysis
```
def select_one(df):
    flash_index = df.sort_values(['flash_chi2'],ascending=True).groupby(RSE).head(1).index
    return df.loc[flash_index]
```

## Using Zarko's tool
* This script allows you to calculate the POT for our data samples. For the BNB trigger sample, and EXT-BNB sample. With this script we learn how to normalize a (data) cosmic only sample. It only works on data samples. Do not use on MC. Normalization factors for the stacked plot. 
   
   * Setup uboonecode
   * Go to `/uboone/app/users/zarko`
   * `python getDataInfo.py -v2 --run-subrun-list [csv_txt_file]`
   * Docdb 15204 -- page 1 & 2 use either samdef or text file. The paragraph on page 2 goes into detail on how to normalize samples
   
     * EXT - number of hardware triggers
     * Tor860_wcut --  number of POT corresponding to text file for 
     * If it’s EXT-BNB (data…) that gives you the number of triggers
     * For bnb sample there are two numbers -- EXT and tor860_wcut
     * E1DNCT_wcut / EXT -- to normalize ext-bnb to 5e19

## Likelihood based 1e1p analysis
* We played around with the likelihood analysis during the workshop and it was based on (this)[https://microboone-docdb.fnal.gov/cgi-bin/private/RetrieveFile?docid=18046] talk.
* Comparing the ratio of two bayes factors -- it’s like a likelihood analysis
 
  * S - probability signal given observation
  * B - probability background given observation

* What is the conditional probability that I see S or B, the “ratio” is the likelihood
* Go into the container to the $LARCV_BASEDIR

  * `/usr/local/share/dllee_unified/LArCV/app/LArOpenCVHandle/ana/likelihood/nue`
  * [https://www.nevis.columbia.edu/~vgenty/public/revised_LLem_pdfs.root](https://www.nevis.columbia.edu/~vgenty/public/revised_LLem_pdfs.root)
  * [https://www.nevis.columbia.edu/~vgenty/public/revised_LLem_pdfs.root](https://www.nevis.columbia.edu/~vgenty/public/revised_LLem_pdfs.root)

* interactionType

  * (https://github.com/larlight/larlite/blob/dlreco/core/Base/MCConstants.h)[https://github.com/larlight/larlite/blob/dlreco/core/Base/MCConstants.h]

  




   
