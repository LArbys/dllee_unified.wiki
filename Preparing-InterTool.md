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
```
