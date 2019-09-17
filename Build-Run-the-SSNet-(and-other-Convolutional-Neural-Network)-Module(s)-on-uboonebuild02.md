**IMPORTANT**: You need to be able to log into `uboonebuild02.fnal.gov`.

**UPDATES**: 

* The code has been moved to a new branch and rebased to uboonecode v08_00_00_20. Please recheckout and rebuild your code. The instructions below have been updated accordingly.
* There are now more than one Network that can be run.  Please make sure the example driver fcl file, `dl_driver.fcl', has 'DoNotRun' for all networks except for SSNet. The relevant portion of the fcl file should look like:

        SSNetMode:           "DoNotRun"
        LArFlowMode:         "DoNotRun"
        InfillMode:          "DoNotRun"
        CosmicMRCNNMode:     "DoNotRun"
        SparseSSNetMode:     "PyTorchCPU"


This machine runs *SL7*, which is required for running `pytorch`.

# Re-setup the build

If you have already built, to setup the code to run (or to do more dev and rebuild), do the following steps.

      source /cvmfs/uboone.opensciencegrid.org/products/setup_uboone.sh
      cd [the folder the code lived in]
      source localProducts_larsoft_v08_05_00_08_e17_prof/setup
      mrbsetenv

If no errors are reported, you are good to go. :partyparrot:

Note: its important not to `setup uboonecode`. Right now, since this is a special branch with different UPS dependencies, if you setup uboonecode, you'll setup old larcv, which will cause problems. (See section on issues below.)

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
"uboonecode" "v08_00_00_21" "Linux64bit+3.10-2.17" "e17:prof" "" 
...
```

To setup uboonecode

    setup uboonecode v08_00_00_21 -q e17:prof

and then setup a new build environment

     mrb newDev

Setup the local products folder (note that the version will change)

    source localProducts_larsoft_v08_05_00_08_e17_prof/setup

Next, get the source code, as we'll be setting up a non-tagged branch (for now). Note that this will get merged into the main tagged brances at some point. Go to the `srcs` directory and

    cd srcs
    mrb g uboonecode
    mrb g ubcv
    mrb g ublite
    cd uboonecode 
    git checkout -b v08_00_00_dl_br_rc0 v08_00_00_dl_br_rc0
    cd ../ubcv
    git checkout -b v08_00_00_dl_br_rc0 v08_00_00_dl_br_rc0
    cd ../ublite
    git checkout -b v08_00_00_dl_br_rc0 v08_00_00_dl_br_rc0

Setup the environment

    mrbsetenv
    

Now, we build the module

    mrb i -j4

## Running the module: CPU mode

This will cover instructions to run it interactively (again on uboonebuild02).

An example driver fcl file is located in the module's directory: `ubcv/ubcv/ubdlintegration`

    lar -c dl_driver.fcl -s /pnfs/uboone/overlay/uboone/reconstructed/prod_v08_00_00_13/prodgenie_bnb_nu_uboone_overlay_mcc9.0/run1_reco2/PhysicsRun-2016_8_2_10_36_38-0007026-00160_20160813T070149_ext_unbiased_20160813T111553_merged_gen_20190525T040107_g4_detsim_mix_r1a_r1b_postdlmctruth_440a0ea3-9911-41ad-bd28-f581baeb8e2d.root

The fcl that configures the module is `microboone_ubdl_module.fcl`

Here are the parameters

|  Parameter | explanation |
| ---------- | ----------- |
|  module_type  |  Name of art producer: "DLInterface" |
| Verbosity | Level of verbosity: 2=Normal, 1=Info, 0=Debug |      0
| WireProducerName |  art data product that contains (deconvolved) wire responses. [Default: "butcher"] |
| OutputProducerName| name of art data product [Default: "ssnet"] |
| larliteOutputFile | name of output larlite file [Default: "larlite_larflow.root"] |
| SuperaConfigFile |  configuration file for processes to convert art data into LArCV data [Default: "supera_ssnetinterface.fcl" ] |
| PixelThresholdsForSavedScoresPerPlane | only save SSNet scores for pixels above these values for each plane. [Default: [10.0,10.0,10.0] ] |
| DoWholeImageCrop | |
| DoFlashROICrop | |
| OpFlashProducerName | [Default: "simpleFlashBeam"] |
| SSNetCropMethod | Default[ "FlashCROI" ] |
| UBCropConfig |   "ubcrop.fcl" |
| SaveDetsplitImagesInput |  false |
| SaveNetOutSplitImagesOutput | false |
| SSNetMode |    "DoNotRun" |
| LArFlowMode |  "DoNotRun" |
| InfillMode  |  "PyTorchCPU" |
| CosmicMRCNNMode | "PyTorchCPU" |
| SparseSSNetMode | "PyTorchCPU" |
| ServerConfiguration | ```{
    BrokerAddress: "tcp://nudot.lns.mit.edu"
    BrokerPort: "6000"
    RequestTimeoutSecs: 300
    RequestMaxTries: 3
    MaxBrokerReconnects: 3
  }``` |
| MCC8SSNetScript | ```["mcc8_caffe_ubssnet_plane0.pytorchscript",
                    "mcc8_caffe_ubssnet_plane1.pytorchscript",
                    "mcc8_caffe_ubssnet_plane2.pytorchscript"]``` |
| CosmicMRCNN_WeightFiles | ```["mcc8_mrcnn_plane0_weightsonly.pt",
                            "mcc8_mrcnn_plane1_weightsonly.pt",
                            "mcc8_mrcnn_plane2_weightsonly.pt"]``` |
| CosmicMRCNN_ConfigFiles | ```["mills_config_0.yaml",
                            "mills_config_1.yaml",
                            "mills_config_2.yaml"]``` |
| SparseInfill_WeightFiles | ```["sparseinfill_uplane_test.tar",
                             "sparseinfill_vplane_test.tar",
                             "sparseinfill_yplane_test.tar"]``` |
| SparseInfillOnlyCROI | true |
| InfillCropConfig |  "infill_split.fcl" |
| SparseSSNet_WeightFiles | ```["sparse_uresnet_plane0_16filter_6layers_22999.ckpt",
                            "sparse_uresnet_plane1_16filter_6layers_31999.ckpt",
                            "sparse_uresnet_plane2_16filter_6layers_36999.ckpt"]``` |

## "Quickly" Check out the image output

We will do this in python, using the `larcv` python bindings

```
python
import ROOT as rt
from larcv import larcv
import os
os.system("ls") # this is just to look for the file name if you forgot
io = larcv.IOManager()
io.add_in_file("out_larcv_test.root")
io.initialize()
io.read_entry(0)
ev_shower = io.get_data(larcv.kProductImage2D,"ssnetshower")
larcv.load_rootutil() # simple utilities for visualizing
hshower = larcv.as_th2d( ev_shower.Image2DArray().at(2), "hshower" )
c = rt.TCanvas("c","",800,600) # hope you logged in with -X and have a fast connction
c.Draw()
hshower.Draw("colz")
```

# Known errors

## Symbol from old larcv library (`larcv.so`) being imported.

```
---- FatalRootError BEGIN
  Fatal Root Error: @SUB=TInterpreter::ReadRootmapFile
  class  larcv::CCIncFilter found in liblarcv.so  is already in libLArCVApp_Filter.so 
---- FatalRootError END
```

Also shows up as a mess of ROOT cling errors and warnings whern running `from larcv import larcv` in python.

If this happens, try exiting your terminal and resetting up the build using the instructions in the first section.  Often, when you first setup and build, you'll have this issue.


    