## test21
Re-run of frozen software release for the MCC9 mega retreat. These samples support plots which go into the Oscillations meeting talk on 11/30/2018.
* `test21` : nominal vertex
* `test21_tracker_a` : nominal tracker (see above)
* `test21_nueid_a` : nominal nue reco
* `test21_likelihood_aaa` : nominal likelihood
* `test21_likelihood_aab` : including BDT score into final nue pickle file

## test20_nu_only
Vertexing code run on MC samples with cosmic ray pixels removed from the image. Runs exists for mcc8v4_cocktail_p0X and mcc8v7_nue_intrinsic_overlay

* `test20_nu_only` -- with "true" SSNet
* `test20_nu_only_cosmic` -- ... with ThruMu tagging
* `test20_nu_only_ssnet` -- with real SSNet
* `test20_nu_only_ssnet_cosmic` -- .. with ThruMu tagging


## test20_nothrumu
Vertexing code run without the ThruMu pixels masked. The tracker has been run with ThruMu pixels masked.

* `test20_nothrumu`
* `test20_nothrumu_tracker_a`
* `test20_nothrumu_nueid_tracker_a`
* `test20_nothrumu_likelihood_aa`

## test20
Latest release of DL production, no changes to the vertexing or NueID codes. Adrien has reverted the tracker back to `test17_tracker_c` / `test17_tracker_d`.
* `test20` : nominal vertex
* `test20_tracker_a` : nominal tracker (see above)
* `test20_nueid_a` : nominal nue reco
* `test20_likelihood_aa` : nominal likelihood
* `test20_likelihood_aab` : Integration of nue likelihood selection & final file into production
* `test20_likelihood_aac` : Update of "andy file" for event weight output
* `test20_likelihood_aad` : Fix for nue likelihood selection S/B => np.log(S/B)


***

* `test20_nueid_b` : require Y plane cluster, mcc8v6_extbnb broken
* `test20_nueid_c` : require Y plane cluster, reprocess mcc8v6_extbnb
* `test20_likelihood_abd` : tracker version a, nueid version b, likelihood version d
* `test20_likelihood_acd` : tracker version a, nueid version c, likelihood version d
