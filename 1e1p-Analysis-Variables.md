### Various Nue Analysis Variables

Description and notes for variables described at the 1e1p tutorial workshop the week of 9/23/2018

|  **Variable Name** | **Type/Value** | **Description** |  **Notes** |
|  :------ | :------ | :------ |:------ |
|  locv_energyInit | float | True neutrino energy |  |
|  locv_parentX | float | True neutrion X position |  |
|  locv_parentY | float | True neutrion Y position |  |
|  locv_parentZ | float | True neutrino Z position |  |
|  locv_selected1L1P | float | 1L1P filter |  |
|  locv_num_croi | int | Whether the event had an cROI on it<br/>. If there is no cROI then we do not search for a vertex |  |
|  locv_scedr | float | Distance between reconstructed vertex and the true one with SCE |  |
|  locv_dep_sum_proton | float | Deposited proton energy |  |
|  locv_parentPDG | int | Neutrino parent PDG code |  |
|   |  |  |  |
|  **1e1p cut based selection (cuts.py)** |  |  |  |
|  c01 | int | Two particle cut, with caveat that the threshold for IoU test is low ~0.1. |  |
|  c02 | int | Distance between cosmic ray and vertex location must be > 5 pixels |  |
|  c34 | int | Density of charge at the vertex location is < 0.9 |  |
|  c36 | int | Distance between the end point of cosmic ray and vertex is larger than 20 pixels |  |
|  c37 | int | Distance between the end point of cosmic ray and end point of any particle is larger than 20 pixels |  |
|  c28 | int | CCQE - Evis > -0.7 and < 2.0 |  |
|  c30 | int | Proton versus muon dEdx cut > 4.8 MeV/cm |  |
|  c43 | int | Electron versus gamma dEdx cut < 4 MeV/cm |  |
|  c22 | int | Electron shower fraction > 0.5 |  |
|  c23 | int | Proton shower fraction < 0.5 |  |
|  c44 | int | Electron energy > 60 MeV |  |
|  c45 | int | Proton energy > 60 MeV |  |
|  c35 | int | Electron 2D line length 150 pixel maximum (45 cm)<br/> |  |
|  c33 | int | Electron line frac < 0.99 |  |
|  c31 | int | Proton must have no detached clusters |  |
|  c38 | int | Electron yellow triangle height / base < 14 |  |
|  c42 | int | Electron has at least 1 deteched cluster "brem" visible on 1 plane |  |
|  reco_ccqe_q | float | Reconstructed CCQE energy for the proton |  |
|  reco_electron_energy | float | Calorimetric energy for electron (pixel sum) |  |
|  reco_proton_energy | float | Caloritmetric energy for the proton (pixel sum) |  |
|   |  |  |  |
|  **1e1p LL based selection** |  |  |  |
|  pc00 | float | Maximum line fraction (plane cluster with maximum line fraction) | proton vs. cosmic likelihood variables; all quantities refer to proton cluster -- $LARCV_BASEDIR/app/LArOpenCVHandle/ana/likelihood/nue/lib/ll_functions.py |
|  pc01 | float | Minimum line fraction (plane cluster with minimum line fraction) |  |
|  pc02 | float | Cos angle w.r.t X axis |  |
|  pc03 | float | Cos angle w.r.t Y axis |  |
|  pc04 | float | Cos angle w.r.t Z axis |  |
|  pc05 | float | CCQE-Evis fractional difference |  |
|  pc06 | float | Maximum shower fraction (plane cluster with maximum # shower pixels) |  |
|  pc07 | float | Minimum shower fraction (plane cluster with minimum # shower pixels) |  |
|  pc08 | float | 3D opening angle |  |
|  pc09 | float | dEdx on Y plane, V plane if not available<br/> |  |
|   |  |  |  |
|  em00 | float | Maximum triangle height (plane cluster with largest triangle height) | electron vs. BNB likelihood variables; all quantities refer to electron cluster -- $LARCV_BASEDIR/app/LArOpenCVHandle/ana/likelihood/nue/lib/ll_functions.py |
|  em01 | float | Minimum triangle height (plane cluster with smallest triangle height) |  |
|  em02 | float | Maximum empty area ratio |  |
|  em03 | float | Minimum empty area ratio |  |
|  em04 | float | Maximum triangle base length |  |
|  em05 | float | Minimum triangle base length |  |
|  em06 | float | Maximum electron second half line frac |  |
|  em07 | float | Minimum electron second half line frac |  |
|  em08 | float | Maximum electron ssnet shower fraction |  |
|  em09 | float | Minimum electron ssnet shower fraction |  |
|  em10 | float | Maximum ratio of triangle height to base length (plane cluster with largest ratio) |  |
|  em11 | float | Minimum ratio of triangle height to base lenght (plane cluster with smallest ratio) |  |
|  em12 | float | Maximum number of cluster branches |  |
|  em13 | float | Minimum number of cluster branches |  |
|  em14 | float | Maximum number of cluster edges |  |
|  em15 | float | Minimum number of cluster edges |  |
|  em16 | float | Maximum number of detached clusters (floating chage in blue triangle) |  |
|  em17 | float | Minimum number of detached clusters (floating charge in blue triangle) |  |
|  em18 | float | Maximum number of defects (plane cluster with maximum number of defects > 5px) |  |
|  em19 | float | Minimum number of defects (plane cluster with minimum number of defects > 5px) |  |
|  em20 | float | Maximum defect size  |  |
|  em21 | float | Minimum defect size |  |