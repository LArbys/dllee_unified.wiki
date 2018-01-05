### Introduction
<img align="right" width="20%" height="20%" 
 src="https://www.nevis.columbia.edu/~vgenty/public/pandas_root2.png">
At each stage of downstream production a number of larcv data product and analysis files are produced. The file of interest to analyzer is the final TTree output and is described first. Files produced at earlier stages are referenced below the break.

### Final TTree
The final TTree contains a set of high level MC and reconstructed variables for analysis in ROOT file format. Currently a single tree exists in the file `nue_ana_tree`. A single event is stored per TTree entry with the following variables. 

In production this file is named `nue_analysis_%d.root`

**Identifiers**

| **Key**  | **Value** | **Description**  |
| -------- | ----------| ---------------- |
|run       | `int`     | Run ID|
|subrun    | `int`     | Subrun ID|
|event     | `int`     | Event ID|
|num_croi  | `int`     | Number of cROI|
|num_vertex| `int`     | Number of reco vertex|
|vertex_id | `int`     | Vertex is highest `LL_dist`|

**MC Truth**

| **Key**  | **Value** | **Description**  |
| -------- | ----------| ---------------- |
| nu_pdg   |   `int`   | Neutrino [PDG code](https://www.nevis.columbia.edu/~vgenty/public/nu_pdgs.png) |
| selected1L1P|`int`   | 1L1P signal filter |
| true_nu_E|   `float` | True neutrino energy |
| true_vertex| `int[3]`| True neutrino interaction vertex |
| scedr    |   `float` | Distance between reco vertex and true vertex (SCE corrected) |
| inter_type|  `int`   | Neutrino interaction type |
| inter_mode|  `int`   | Neutrino interaction mode | 
| true_proton_E| `float`|  True proton deposited energy |
| true_electron_E| `float`| True electron deposited energy (mcshower) |
| true_proton_dR|  `float[3]`| True proton direction |
|true_electron_dR| `float[3]`| True electron direction |
|true_proton_theta| `float`| True proton angle w.r.t beam |
|true_electron_theta| `float`| True electron angle w.r.t beam |
|true_proton_phi| `float`| True proton planar angle |
|true_electron_phi| `float`| True electron planar angle |
|true_opening_angle| `float`| True electron - proton opening angle |
|true_proton_ylen| `float`| True proton length projected onto Y plane |

**Reco-Truth Match**

| **Key**  | **Value** | **Description**  |
| -------- | ----------| ---------------- |
| reco_mc_proton_E | `float` | Reconstructed energy from track associated with true proton pixels |
| reco_mc_electron_E | `float` | Reconstructed energy from shower associated with true electron pixels |
| reco_mc_total_E | `float | Sum of previous two |

**Reconstruction**

| **Key**  | **Value** | **Description**  |
| -------- | ----------| ---------------- |
| reco_selected | `int` | Vertex is selected. `LL_dist` is positive |
| LL_dist       | `float`| Distance between cut and (`LLc_e`,`LLc_p`) point (positive is more nue like)
| LLc_e         | `float` | Cosmic likelihood for electron particle (positive is more nue like) |
| LLc_p         | `float` | Cosmic likelihood for proton particle (positive is more nue like) |
| LLe_e         | `float` | Electron likelihood for electron particle (positive is more electron like) |
| LLe_p         | `float` | Electron likelihood for proton particle (positive is more electron like) |
| reco_proton_E | `float` | Reconstructed proton energy |
| reco_proton_len| `float` | Reconstructed proton length |
| reco_proton_ion| `float` | Reconstructed proton ionization |
| reco_proton_good| `int`  | Proton is reconstructed well |
| reco_electron_E | `float` | Reconstructed electron energy |
| reco_electron_dEdx| `float` | Reconstructed electron dE/dx|
| reco_electron_dR | `float[3]` | Reconstructed electron direction |
| reco_total_E    | `float` | Sum of reconstructed proton and electron energy |
| reco_vertex     | `float[3]`| Reconstructed vertex location |

***
***

### Vertex Reconstruction
### Track Reconstruction
### Shower Reconstruction
### Nue LL Selection
