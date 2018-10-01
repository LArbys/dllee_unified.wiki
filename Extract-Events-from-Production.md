I have a list of run, subrun, event -- how can I extract the reconstructed information? Here is an example workflow.

* Connect to a Tufts machine
* Load the singularity module
* Create a CSV text file in the form

```
run,subrun,event
run,subrun,event
run,subrun,event
...
```
and save it to disk somewhere

* Execute the data extractor

```
python /cluster/kappa/90-days-archive/wongjiradlab/larbys/data/db/rse/extract_dl_new.py 

-----------------------
| DL Event EXTRACTOR  |
-----------------------

RSE_CSV = str(sys.argv[1])
SAMPLE  = str(sys.argv[2])
PREFIX  = str(sys.argv[3])
STAGE   = str(sys.argv[4])
VERSION = str(sys.argv[5])
OUTPUT  = str(sys.argv[6])
```

Provide as input the 

1. The text file with the requested run,subrun,event separated by new line
2. Sample name, as identified in the database, (see the dlleepubs production page)
3. The prefix for file name you want to extract. For example "supera"
4. Stage number. Give either 1 or 2 depending on where the file is
5. If STAGE = 2 (stage2 directory) specify which version of production you want. For example "test20", "test20_likelihood_aa", "test20_tracker_a", or "test20_nueid_a". If STAGE = 1 provide an empty string
6. Output directory

* This script will execute a gang of 50 interactive job submissions to speed things up

* Copy files to local area, then `hadd` individually.