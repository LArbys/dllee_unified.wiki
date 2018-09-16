# Instructions on how to start the SSNet server

To set up the SSNet server, we need to

* start the server/proxy
* start up some workers at various locations
* launch the clients (PUBs project and not covered here)

On the Tufts cluster, the code is in the following PUBS directory

     /cluster/tufts/wongjiradlab/larbys/pubs/dlleepubs/serverssnet

## Setup the server/proxy (on the Tufts cluster)

Go to the PUBS directory for `ssnetserver` scripts

    cd /cluster/tufts/wongjiradlab/larbys/pubs/dlleepubs/serverssnet

Make sure that the server is not running

    squeue | grep ssn_serv

If a server is already running, you'll see something like

```
[twongj01@login001 serverssnet]$ squeue | grep ssn_serv
32870754       gpu ssn_serv twongj01  R      23:10      1 pgpu03
```

If running, DO NOT start another server without stopping the current one.

If no longer running, first delete the file containing the timestamp of when the last broker started.

    rm ssnetserver_broker_start.txt

Now you can start the server
   
    sbatch submit_broker.sh

## Setting up workers

### Tufts

Go to the PUBS `ssnetsever` directory

    cd /cluster/tufts/wongjiradlab/larbys/pubs/dlleepubs/serverssnet

Note, you only have to run `prep_pgpu03_workers.sh` once after a long time. (But it's not a long job.)

    sbatch prep_pgpu03_workers.sh

Then you should be able to run the workers using

    sbatch submit_worker_pgpu03.sh

Some important options:

```
#SBATCH --array=0-16
```
This tells us to create workers 0-16, inclusive. This is the max.  

Sometimes workers do not start. So you'll have to launch specific workers again. Use this `array` variable to specify specific workers.

To see which workers are running, you can use

```
[twongj01@login001 serverssnet]$ squeue | grep ssn_work
32870765_2       gpu ssn_work twongj01  R      11:42      1 pgpu03
32870765_3       gpu ssn_work twongj01  R      11:42      1 pgpu03
32870765_4       gpu ssn_work twongj01  R      11:42      1 pgpu03
```

The workers with ID of 2,3,4 are running in the above example.

You can also start workers on `pgpu01` and `pgpu02`.

Launch these in a similar fashion above. First copy network description and weights file:

    sbatch prep_pgpu01_workers.sh
    sbatch prep_pgpu02_workers.sh

Start the workers

    sbatch submit_worker_pgpu01.sh
    sbatch submit_worker_pgpu02.sh

### Meitner

### Davis (Michigan)

We can run 5 more workers on the Michigan machine

Log into davis (ask someone for computer name and access).

Clone the ssnetserver repo

     git clone https://github.com/larbys/ssnetserver

Copy network files to `/tmp` if they are not already there

     cp /media/data/larbys/ssnet_model_files/segmentation_pixelwise_ikey_*.caffemodel /tmp/
     cd [ssnetserver repo top directory]
     cp dllee_ssnet2018.prototxt /tmp/

You can run the workers by the following.

First, go to your copy of the repo. 

Go to the `container` directory and change `setup_caffelarbys_container.sh` and change

```
...
export SSNETSERVER_BASEDIR=/home/taritree/working/ssnetserver
...
````
To point to your repo directory.

Next, go to the `grid` directory and edit `run_caffe1worker_davis.sh`. You'll have to change variables that point to personal directories and your username to fastx.

```
...
SSS_BASEDIR=/home/taritree/working/ssnetserver
WORKDIR=/home/taritree/working/ssnetserver/grid
FASXT_USERNAME=xxxx
...

```

Finally, go into the ssetsever container and start the jobs. You'll probably want to do this in a `screen` session.

     screen
     cd [ssnetserver repo top directory]
     singularity shell --nv /media/data/larbys/containers/singularity-ssnetserver-caffelarbys-cuda8.0.img
     cd grid
     source run_caffe1worker_davis.sh X

The `X` in the last line is the worker ID for davis. This should be between 0-4, inclusive.

### Nevis Lee

```
singularity exec --nv -B /tmp:/tmp ~/containers/ssnetserver/singularity-ssnetserver-caffelarbys-cuda8.0.img bash -c "./run_caffe1worker_nevislee.sh 0"
```
