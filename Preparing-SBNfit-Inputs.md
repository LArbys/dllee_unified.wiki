## Preparing SBNfit input file
The input to the SBNfit program can be prepared on the Tufts computing machine. You will need 5 separate event list text files with 4 columns in the format `run,subrun,event,reco energy (MeV)` separate by new line characters `\n`

1. `eventlist_nue_intrinsic.txt` -- Nue selection applied to intrinsic nue sample
2. `eventlist_nue_bnb.txt` -- Nue selection applied to BNB cocktail sample
3. `eventlist_nue_extbnb.txt` -- Nue selection applied to EXT-BNB sample
4. `eventlist_numu_bnb.txt` -- NuMu selection applied to BNB cocktail sample
5. `eventlist_numu_extbnb.txt` -- NuMu selection applied to EXT-BNB sample

Once on the Tufts machine, setup singularity: `module load singularity`, then make a new folder containing the 5 files above. Finally execute the `build_sbnfit_input.py` script located here `/cluster/kappa/90-days-archive/wongjiradlab/larbys/data/db/rse/`.

```
python build_sbnfit_input.py

------------------------
| SBNFIT INPUT BUILDER |
------------------------

NUE_INTRINSIC_EVENTLIST = str(sys.argv[1])
NUE_BNB_EVENTLIST       = str(sys.argv[2])
NUE_EXTBNB_EVENTLIST    = str(sys.argv[3])
NUMU_BNB_EVENTLIST      = str(sys.argv[4])
NUMU_EXTBNB_EVENTLIST   = str(sys.argv[5])

NUE_INTRINSIC_SAMPLE    = str(sys.argv[6])
BNB_SAMPLE1             = str(sys.argv[7])
WEIGHT_PREFIX           = str(sys.argv[8])
OUTPUT                  = str(sys.argv[9])
```

Provide the 5 text files in the specified order, the `NUE_INTRINSIC_SAMPLE` is the sample name of the nue intrinsic sample (`mcc8v7_nue_intrinsic_overlay`), the `BNB_SAMPLE1` is the name of the cocktail sample (`mcc8v7_bnb_overlay_p00`), the `WEIGHT_PREFIX` is the tag for the event weight production output (`evweight_00`), and `OUTPUT` is the location where you want the `input_to_sbnfit.root` saved.




## Components of the SBNfit input file 
(to come)