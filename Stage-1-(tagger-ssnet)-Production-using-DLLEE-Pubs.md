The stage 1 production for the DLLEE analysis consists of the tagger and ssnet.

Currently, we use our configuration of the [original pubs](https://github.com/drinkingkazu/pubs).

For background on pubs you can refer to the pubs documentation [on the docdb, entry 5400](https://microboone-docdb.fnal.gov/cgi-bin/private/ShowDocument?docid=5400).  The Pubs repository also contains a ["dummy" example](https://github.com/drinkingkazu/pubs/tree/devel/dummy_dstream) that illustrates how the system operates.

The DL LEE pubs configuration consists of the following series of projects

* xferinput: for each entry, copy input data files into the "db" folder and rename files based on convention
* tagger: run the cosmic tagger + CROI finder
* ssnet: run the semantic segmentation within the CROIs
* vertex: within the CROIs, look for candidate vertices
* streco: perform track and shower reconstruction on candidate vertices
* likelihood: calculate various quantities per track and shower and use them in a likelihood-based selection to pick the best vertex candidate per event

Running the DLLEE production through the DL LEE Pubs involves the following:
* importing a set of files into the DLLEE Pubs database. For each file, we create an entry in the database with an index made of `(run,subrun)`. We also store the location of the file in a `filepaths` table.
* configuring each step of the chain through a pubs project config file

## Getting an account to the Tufts cluster

First, you need (1) a Tufts affiliate account, (2) an account on the Tufts HPC, and (3) access to the `wongjiradlab` grid storage area.  To get (1), ask Taritree to request an account. Once an account is made, go to the Tufts HPC website and request access to the cluster. In the request form, there is a box to provide details. Indicate you are working with Prof. Wongjirad. Also, indicate that you request access to the `wongjiradlab` storage area.

## Setting up DL LEE pubs (for the first time)

SSH into Tufts on our group's dedicated job server. (Ask Taritree for the address).  

Clone our fork of Pubs

    git clone https://github.com/LArbys/pubs

make sure you are on the `dllee_pubs` branch

    > git branch
    devel
    * dllee_pubs

Next, activate the `dlleepubs` submodule. The repository for this submodule is [here](https://github.com/LArbys/dlleepubs).

    > git submodule init
    Submodule 'dllee_stream' (https://github.com/larbys/dlleepubs) registered for path 'dlleepubs'
    > git submodule update
    Cloning into '/cluster/home/twongj01/test/pubs/dlleepubs'...
Submodule path 'dlleepubs': checked out '2f9036e9e8e099f3501ad697558ebc8dd8d09660'

Next, setup the SSL certificates needed to talk to the DLLEE pubs database server. To do this, ask Taritree for a pair of certificates: `postgresql.crt` and `postgresql.key`.

Make a folder in your home directory for them:

    > mkdir ~/.postgresql

Copy the files into this folder. Change the permission for both:

    chmod og-rwx ~/.postgresql/*


## Setting up the DL LEE pubs environment variables (needed each time you log into the job server)

Go into the pubs folder you created and run

    > source setup_pubs.sh
    Setting up PUBS for non-uboonepro account...
    No special setup done for the server [hidden]


