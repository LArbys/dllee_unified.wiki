## Dumping the Reconstructed Vertex

*  Login to a tufts account
*  Execute the image dump script
```
python /cluster/kappa/90-days-archive/wongjiradlab/larbys/data/db/rse/dump_dl.py
```

This will return a list of the required options:

```
SAMPLE = str(sys.argv[1])
http://nudot.lns.mit.edu/taritree/dlleepubsummary.html

TYPE   = int(sys.argv[2])
0 == RGB 1 == SSNET

RUN    = int(sys.argv[3])
SUBRUN = int(sys.argv[4])
EVENT  = int(sys.argv[5])
VTXID  = int(sys.argv[6])

OUTPUT = str(sys.argv[7])
```
*  You must:
   1. Provide the sample name. This string **must** correspond to the samples on the dlleepubssummary page.
   2. Provide the image type to be output. 0 == RGB image, 1 == SSNet image
   3. Provide the run, subrun, event, and vertex ID numbers
   4. Provide the output directory for the 3 images (one per plane) to be saved.

## Example


https://www.nevis.columbia.edu/~vgenty/public/pixels.png