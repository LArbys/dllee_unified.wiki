I have a list of run, subrun, event -- how can I extract the reconstructed information? Here is an example workflow.

* Connect to a tufts machine
* Generate a CSV file in the form

```
run,subrun,event
run,subrun,event
run,subrun,event
...
```
and save it to disk

* Execute the data extractor

```
python /cluster/kappa/90-days-archive/wongjiradlab/larbys/data/db/rse/extract_dl.py 

-----------------------
| DL DATA EXTRACTOR   |
-----------------------

SAMPLE        = str(sys.argv[1]) -- https://goo.gl/56E69r
VERTEX_RUNTAG = str(sys.argv[2])
STP_LL_RUNTAG = str(sys.argv[3])
RSE_CSV       = str(sys.argv[4])
OUTPUT        = str(sys.argv[5])
```

Provide as input the sample name (as identified in the database), the runtag for the latest vertexing stage (test3), the runtag for the latest 3D reconstruction stage (test6), the CSV file containing a single run, subrun, and event *per line* and finally where you want the output to go.

* Copy files to local area, then `hadd` individually. I have not tested mixing files.

