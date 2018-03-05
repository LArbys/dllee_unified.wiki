### Introduction
<img align="right" width="20%" height="20%" 
 src="https://www.nevis.columbia.edu/~vgenty/public/pandas_root2.png">
There are 6 steps in the reconstruction and analysis chain:

1. Optical PreCuts
2. Cosmic Tagging & ROI Finding
3. SSNet Pixel Labeling
4. Candidate Vertex Finding
5. 3D Reconstruction (track, shower, +PID)
6. Selection

At each stage of a number of larcv data products and analysis files are produced. These analysis files contain variables of interest to experts for a particular analysis chain stage, however the primary file of interest to new analyzers will be a consolidated 'final' ROOT file which is produced at the end. This ROOT file is not fully inclusive of all analysis variables generated in the chain, but contains a curated selection of potentially useful variables for final analysis. 

### Final TTree

The ROOT file contains a set of high level MC truth and various reconstructed variables. In production this file is named `dllee_analysis_%d.root`. This file contains two trees. 

* The first tree is called `nue_ana_tree` and contains reconstructed information for nue vertex candidates. 
* The second tree is called `numu_ana_tree` and contains reconstructed information for numu vertex candidates. 

A single event is stored per TTree entry with the variables listed below. 

Each entry in the TTree corresponds to a particular reconstructed vertex. While upstream there may have been multiple vertices found for a given event, there will be only one vertex per event in this final TTree as only the 'best' candidate vertex has been copied into this file. Best as defined by the vertex with higher likelihood.

**What if I don't see a variable in this final file that I think would be super useful for my analysis???**

Ask Jarrett or Vic (numu or nue respectively)! There is a chance this variable exists and simply didn't occur to us as likely being useful, and so was not copied into the final TTrees for the sake of keeping them trim. If this is the case we can easily add it to these trees. Otherwise we can work together on the best way to obtain a new variable that you think will be useful.      


**Identifiers**

| **Key**  | **Value** | **Description**  |
| -------- | ----------| ---------------- |
|run       | `int`     | Run ID|
|subrun    | `int`     | Subrun ID|
|event     | `int`     | Event ID|
|num_croi  | `int`     | Number of cROI|
|num_vertex| `int`     | Number of reco vertex for this event|

**MC Truth**

| **Key**  | **Value** | **Description**  |
| -------- | ----------| ---------------- |
| nu_pdg   |   `int`   | Neutrino [PDG code](https://www.nevis.columbia.edu/~vgenty/public/nu_pdgs.png) |
| selected1L1P|`int`   | is this event 1L1P at MC truth level |
| true_nu_E|   `float` | True neutrino energy (MeV) |
| true_vertex| `int[3]`| True neutrino interaction vertex |
| inter_type|  `int`   | Neutrino interaction type code (CCQE,DIS,CCpi0, ect) (https://github.com/LArbys/LArCV/wiki/ROI-Interaction-Information-Codes) |
| inter_mode|  `int`   | Neutrino interaction mode (CC-0 or NC-1)| 
| true_proton_E| `float`|  True proton deposited energy (MeV) |
| true_electron_E| `float`| True electron deposited energy (MeV) (nue only, mcshower) |
| true_muon_E| `float`| True muon deposited energy (MeV) (numu only, mctrack) |
| true_proton_theta| `float`| True proton angle w.r.t beam |
| true_muon_theta| `float`| True proton angle w.r.t beam (numu only)|
| true_electron_theta| `float`| True electron angle w.r.t beam (nue only)|
| true_proton_phi| `float`| True proton planar angle |
| true_muon_phi| `float`| True proton planar angle (numu only)|
| true_electron_phi| `float`| True electron planar angle (nue only)|
| true_opening_angle| `float`| True lepton - proton opening angle |
| true_proton_ylen| `float`| True proton length projected onto Y plane |

**Reco-Truth Match**

| **Key**  | **Value** | **Description**  |
| -------- | ----------| ---------------- |
| reco_mc_proton_E | `float` | Reconstructed energy from track associated with true proton pixels |
| reco_mc_muon_E | `float` | Reconstructed energy from shower associated with true muon pixels |
| reco_mc_electron_E | `float` | Reconstructed energy from shower associated with true electron pixels |
| reco_mc_total_E | `float` | Sum of previous two |

**Reconstruction**

| **Key**  | **Value** | **Description**  |
| -------- | ----------| ---------------- |
| vertex_id       | `int` | Selected vertex ID |
| scedr           | `float` | Distance between reco vertex and true vertex (SCE corrected) |
| reco_selected   | `int` | Vertex is selected |
| reco_vertex     | `float[3]`| Reconstructed vertex location |
| reco_close      | `int` | Reco vertex is 5cm from MC |
| reco_on_nu      | `int` | Reco vertex is on Neutrino pixels |

***NuMu Analysis***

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
|Muon_id        | `int`  | Muon track id |
|Muon_PhiReco   | `float`| Muon thi|
|Muon_ThetaReco  | `float`| Muon theta |
|Muon_TrackLength | `float`| Muon track length|
|Muon_dQdx        | `float`| Muon dQdx|
|Muon_Trunc_dQdx1 | `float`| Muon truncated dQdx 1 sigma|
|Muon_Trunc_dQdx3 | `float`| Muon truncated dQdx 3 sigma|
|Muon_IonPerLen   | `float`| Muon ionization per length|
|Muon_E           | `float`| Muon energy |
|Proton_id        | `int`  | Proton track id|
|Proton_PhiReco   | `float`| Proton phi |
|Proton_ThetaReco | `float`| Proton theta |
|Proton_TrackLength |`float`| Proton track length |
|Proton_dQdx        |`float`| Proton dQdx|
|Proton_Trunc_dQdx1 |`float`| Proton truncated dQdx 1 sigma|
|Proton_Trunc_dQdx3 |`float`| Proton truncated dQdx 3 sigma|
|Proton_IonPerLen   |`float`| Proton ionization per length |
|Proton_E           |`float`| Proton energy |

* The numu selection cuts occur before a LL value is computed and requires a vertex to have been found by the track algorithm (VtxAlgo == 3), have precisely 2 tracks > 5cm (NTracks == 2 && N5cmTracks ==2), and be inside the 10 cm fiducial volume (InFiducial == 1).
* Muon and proton are the longest and shortest tracks respectively.

***Nue Analysis***

| **Key**  | **Value** | **Description**  |
| -------- | ----------| ---------------- |
| LL_dist       | `float`| Distance between cut and (`LLc_e`,`LLc_p`) point (positive is more nue like)
| LLc_e         | `float` | Cosmic likelihood for electron particle (positive is more nue like) |
| LLc_p         | `float` | Cosmic likelihood for proton particle (positive is more nue like) |
| LLe_e         | `float` | Electron likelihood for electron particle (positive is more electron like) |
| LLe_p         | `float` | Electron likelihood for proton particle (positive is more electron like) |
| reco_proton_id| `int`   | Proton track id|
| reco_proton_E | `float` | Proton energy |
| reco_proton_theta|`float`| Proton theta|
| reco_proton_phi| `float` | Proton phi|
| reco_proton_dEdx| `float` | Proton dE/dx @ start of track|
| reco_proton_len| `float` | Proton length |
| reco_electron_id   | `int`   | Electron particle id|
| reco_electron_E    | `float` | Electron energy |
| reco_electron_theta|`float`  | Electron theta|
| reco_electron_phi  | `float` | Electron phi|
| reco_electron_dEdx | `float` | Electron dE/dx @ trunk|
| reco_electron_len  | `float` | Electron length |
| reco_total_E    | `float` | Sum of reconstructed proton and electron energy |


***PID Analysis***

| **Key**  | **Value** | **Description**  |
| -------- | ----------| ---------------- |
| pid_inferred | `int`   | Cluster exists on plane |
| pid_plane    | `int`   | Plane used for inference |
| eminus_score | `float[3]` | Electron score per plane |
| gamma_score  | `float[3]` | Photon score per plane|
| muon_score   | `float[3]` | Muon score per plane |
| pion_score   | `float[3]` | Pion score per plane |
| proton_score | `float[3]` | Proton score per plane|
***
***
