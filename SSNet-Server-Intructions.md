# Instructions on how to start the SSNet server

To set up the SSNet server, we need to

* start the server/proxy
* start up some workers at various locations
* launch the clients (PUBs project and not covered here)

On the Tufts cluster, the code is in the following PUBS directory

     /cluster/tufts/wongjiradlab/larbys/pubs/dlleepubs/serverssnet

## Setup the server/proxy

    cd /cluster/tufts/wongjiradlab/larbys/pubs/dlleepubs/serverssnet
    sbatch submit_broker.sh

## Setting up workers

### Tufts

    cd /cluster/tufts/wongjiradlab/larbys/pubs/dlleepubs/serverssnet
    sbatch submit_worker_pgpu03.sh

### Meitner

### Davis (Michigan)

### Nevis
