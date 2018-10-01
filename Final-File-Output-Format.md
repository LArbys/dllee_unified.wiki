### Introduction
<img align="right" width="20%" height="20%" 
 src="https://www.nevis.columbia.edu/~vgenty/public/pandas_root2.png">
There are 6 steps in the reconstruction and analysis chain:

1. Optical PreCuts
2. Cosmic Tagging & ROI Finding
3. SSNet Pixel Labeling
4. Candidate Vertex Finding
5. 3D Reconstruction
6. Selection

At each stage of a number of larcv data products and analysis files are produced. These analysis files contain variables of interest to experts for a particular analysis chain stage, however the primary file of interest to new analyzers will be a consolidated 'final' ROOT file which is produced at the end. This ROOT file is not fully inclusive of all analysis variables generated in the chain, but contains a curated selection of useful variables for final analysis. 

### Final TTree

The ROOT file contains a set of high level MC truth and various reconstructed variables. In production this file is named `dllee_analysis_%d.root`. This file contains **four** trees. 

1. `numu_ana_tree` -- Likelihood based 1mu1p analysis
2. `nue_cut_ana_tree` -- Cut based 1e1p analysis
3. `nue_ll_ana_tree` -- Likelihood based 1e1p analysis
4. `segment_tree` -- MC information

A single event is stored per TTree entry with the variables listed below. 

Each entry in the TTree corresponds to a single reconstructed event and reconstructed vertex. While upstream there may have been multiple vertices found for a given event, there will be only one vertex per event in this final TTree as only the 'best' candidate vertex has been copied into this file.

**What if I don't see a variable in this final file that I think would be super useful for my analysis?**

Join our group and become an expert in one of the two analysis. Alternatively you can ask a DL group member to see if we can accommodate your request.

**Identifiers**

| **Key**  | **Value** | **Description**  |
| -------- | ----------| ---------------- |
|run       | `int`     | Run ID|
|subrun    | `int`     | Subrun ID|
|event     | `int`     | Event ID|
|num_croi  | `int`     | Number of cROI|
|num_vertex| `int`     | Number of reco vertex for this event|

**MC Truth - segment_tree**

| **Key**  | **Value** | **Description**  |
| -------- | ----------| ---------------- |
| nu_pdg   |   `int`   | Neutrino [PDG code](https://www.nevis.columbia.edu/~vgenty/public/nu_pdgs.png) |
| selected1L1P|`int`   | is this event 1L1P at MC truth level |
| true_nu_E|   `float` | True neutrino energy (MeV) |
| true_vertex| `float[3]`| True neutrino interaction vertex |
| true_vertex_sce| `float[3]`| SCE corrected true neutrino interaction vertex |
| inter_type|  `int`   | Neutrino interaction type code (CCQE,DIS,CCpi0, ect) (https://github.com/LArbys/LArCV/wiki/ROI-Interaction-Information-Codes) |
| inter_mode|  `int`   | Neutrino interaction mode (CC-0 or NC-1)| 
| true_proton_E | `float` |  True proton deposited energy (MeV) |
| true_lepton_E | `float` | True lepton deposited energy (MeV)|
| true_proton_P | `float[3]` | True proton 3 momentum |
| true_lepton_P | `float[3]` | True lepton 3 momentum|

**Reco-Truth Match**

| **Key**  | **Value** | **Description**  |
| -------- | ----------| ---------------- |
| XXX | `float` | XXX |

**Reconstruction**

| **Key**  | **Value** | **Description**  |
| -------- | ----------| ---------------- |
| vertex_id        | `int` | Selected vertex ID |
| scedr            | `float` | Distance between reco vertex and true vertex (SCE corrected) |
| reco_selected    | `int` | Vertex is selected |
| reco_passed_cuts | `int` | Vertex passed some type of precuts |
| reco_vertex      | `float[3]`| Reconstructed vertex location |
| reco_close       | `int` | Reco vertex is 5cm from MC |
| reco_on_nu       | `int` | Reco vertex is on Neutrino pixels |

***NuMu Analysis - numu_ana_tree***

| **Key**  | **Value** | **Description**  |
| -------- | ----------| ---------------- |
| CosmicLL      | `float`| NuMu v. cosmic likelihood |
| NuBkgLL       | `float`| NuMu v. background likelihood |
| PassCuts      | `int`  | Passes all selection cuts*|
| VtxAlgo       | `int`  | Algorithm ID for reco vertex (track = 3, shower = 4)|
| NTracks       | `int`  | Number of reconstructed tracks |
| N5cmTracks    | `int`  | Number of reconstructed tracks |
| InFiducial    | `int`  | Vertex inside fiducial volume |
| Good3DReco    | `int`  | Well reconstructed according to Adrien |
| AnythingRecod | `int`  | Did the 3D track reco find anything near the vertex |
| Muon_id        | `int`  | Muon track id |
| Muon_PhiReco   | `float`| Muon thi|
| Muon_ThetaReco  | `float`| Muon theta |
| Muon_TrackLength | `float`| Muon track length|
| Muon_dQdx        | `float`| Muon dQdx|
| Muon_E           | `float`| Muon energy |
| Proton_id        | `int`  | Proton track id|
| Proton_PhiReco   | `float`| Proton phi |
| Proton_ThetaReco | `float`| Proton theta |
| Proton_TrackLength |`float`| Proton track length |
| Proton_dQdx        |`float`| Proton dQdx|
| Proton_E           |`float`| Proton energy |

* The numu selection cuts occur before a LL value is computed and requires a vertex to have been found by the track algorithm (VtxAlgo == 3), have precisely 2 tracks > 5cm (NTracks == 2 && N5cmTracks ==2), and be inside the 10 cm fiducial volume (InFiducial == 1).
* Muon and proton are the longest and shortest tracks respectively.

***Cut Based Nue Analysis - nue_cut_ana_tree***

| **Key**  | **Value** | **Description**  |
| -------- | ----------| ---------------- |
| reco_proton_id| `int`   | Proton track id|
| reco_proton_E | `float` | Proton energy |
| reco_electron_id   | `int`   | Electron particle id|
| reco_electron_E    | `float` | Electron energy |
| reco_total_E    | `float` | Sum of reconstructed proton and electron energy |

***LL Based Nue Analysis - nue_ll_ana_tree***

| **Key**  | **Value** | **Description**  |
| -------- | ----------| ---------------- |
| XXX| `int`   | XXX|
