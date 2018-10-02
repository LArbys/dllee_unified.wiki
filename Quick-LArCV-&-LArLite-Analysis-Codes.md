## LArCV
Folders located in `$LARCV_BASEDIR/app/LArOpenCVHandle/ana`

* **`clip`** : Executes the `ROIClipper` module which cuts off the ROI at the image boundary. This module is required in the current version (10/02/2018) of the cosmic ray tagger since it can return a cROI which is outside the image.
* **`cosmic_ana`** : Executes the `CosmicPixelAna` module. This module profiles how often the ThruMu and StopMu tagging algorithms interact with true neutrino pixels. The `image2d_segment_tree` is required for this particular code.
* **`cosmic_xing`** : Executes the `CosmicTrackAna` module. This module dumps the various crossing points produced by the cosmic ray tagging code
* **`dead_patch`** : Tests out the code which fills in pixels across dead wire boundaries. Dumps an SSNet image with white pixels labelled as the filled-in pixels
* **`dead_wire`** : Executes the `DeadWireAna` module which can be used to analyze the true vertex location distance to dead wires
* **`dump_img`** : See Notes on 1e1p section of this wiki for full description. A collection of scripts to view the output of the vertexing algorithm
* **`entry_copy`** : A standalone C++ and python program to extract single TTree entries from a file containing LArCV & LArLite data products
* **`final_file`** : Production script to produce the TTree needed for LArSoft event weight module (`make_andy.py`) and to produce the final file in the DL production chain (`make_ttree.py`)
* **`good_runs`** : Text file location of where to find the good runs list
* **`intermediate_file`** : Python script to take an arbitrary pickle file and convert it to ROOT format
* **`likelihood`** : Production scripts to execute the 1e1p and 1mu1p analysis scripts
* **`mcdump`** : Executes the `LArbysImageMC` module to dump the same MC information which as is done in DL production
* **`pgraph_filter`** : Executes the `VertexFilter` module to filter the reconstructed `larcv::EventPGraph` and `larcv::EventPixel2D` based on a list of selected vertex
* **`pidimgmaker`** : Deprecated code
* **`pot`** : Scripts to dump the POT for a given MC file from either the `larlite` or the `analysistree` file
* **`rse`** : Scripts to correlate the run, subrun, and event with the TTree index and file name
* **`stage2`** : Production scripts to make the pickle files associated with each stage of DL production
* **`truth_match`** : Executes the `PGraphTruthMatch` module which correlated the reconstructed particle with the truth particle pixels. The `image2d_segment_tree` must be available.

## LArLite
Folders located in `$LARLITE_BASEDIR/UserDev`

* **`aho`**