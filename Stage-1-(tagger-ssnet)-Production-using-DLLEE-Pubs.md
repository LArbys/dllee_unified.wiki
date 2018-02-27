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
* Importing a set of files into the DLLEE Pubs database. For each file, we create an entry in the database with an index made of `(run,subrun)`. We also store the location of the file in a `filepaths` table.
* Configuring each step of the chain through a PUBS project config file

# Pre-reqs: setting up PUBS

## Installing `psycopg2` to your "user" folder.

PUBS requires the python postgres API `psycopg2`.  To install it you need to

* first load python 2.7.6, which is available on the Tufts machines using: `module load python/2.7.6`
* next, install pip into your "user" folder: `pip install --user psycopg2`

This will install `psycopg2` and other dependencies into `~/.local/`.  When coming back to the job server, you only need to re-setup python 2.7.6 (using the `module load python/2.7.6` command again. Note that in the setup scripts discussed below, the `module` command is already included, so you only need to run the script when logging back into the job server.

## Production versus Test database

We provide a test database (`procdb_test`) and production (`procdb`) database. Please use the test database to try out new configurations or to get use to the system. This way if something goes wrong, we can simply destroy the test database and start over.  

To choose one over the other, make sure below to set up the PUBS environment on Tufts with `config/dlleepubs_test_conf.sh`.

If you want to check which one you set up, you can run: `./bin/list_all_projects` from the PUBS top directory.

```
[twongj01@[redacted] pubs]$ ./bin/list_all_projects 
[ DEBUG   ] pub_logger (L: 81 ) >> {_add_logger} OPENED LOGGER pubdb_conn
[ DEBUG   ] pub_logger (L: 81 ) >> {_add_logger} OPENED LOGGER list_all_projects
[ INFO    ] pubdb_conn (L: 110) >> {_connect} Connected to DB: ([redacted],None,procdb_test,[redacted],XXX) @ 2018-01-17 08:55:53
[ DEBUG   ] pubdb_api (L: 103) >> {execute}  SELECT Project,Command,Server,SleepAfter,RunTable,Frequency,StartRun,StartSubRun,Email,Enabled,Resource FROM ListProject()
No project found... aborting!
```

Note the line with `Connected to DB`. You should see `procdb_test`.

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
    Cloning into '/cluster/home/[username]/pubs/dlleepubs'...
    Submodule path 'dlleepubs': checked out '[some hash]'

Next, set up the SSL certificates needed to talk to the DLLEE pubs database server. To do this, ask Taritree for a pair of certificates: `postgresql.crt` and `postgresql.key`.

Make a folder in your home directory for them:

    > mkdir ~/.postgresql

Copy the files into this folder. Change the permission for both:

    chmod og-rwx ~/.postgresql/*


## Setting up the DL LEE pubs environment variables (needed each time you log into the job server)

### Production Database

Go into the pubs folder you created and run

    > source setup_dlleepubs_procdb.sh
    Setting up PUBS for non-uboonepro account...
    No special setup done for the server [hidden]

### Test Database

    > source setup_dlleepubs_testdb.sh
    Setting up PUBS for non-uboonepro account...
    No special setup done for the server [hidden]

# Setting up the Production Chain for a new set of files

## Option 1: importing a fixed data set

### Transfer your files to Tufts

The scripts we will use expect a certain directory structure for the files you'll be processing.  Somewhere in the `wongjiradlab` area (`/cluster/tufts/wongjiradlab`) create a folder for the data that itself contains the following folders

    > mkdir mydata
    > mkdir mydata/larcv
    > mkdir mydata/larcvtruth
    > mkdir mydata/larlite

As one might expect, the following types of files goes into the following folders:

    * `larcv`: larcv files that contain the `wire` and `pmt` image2d trees
    * `larlite`: all larlite files, `opreco`, `reco2d`, and `mcinfo` (the latter only if MC events, of course)
    * `larcvtruth`: larcv files that contain the truth image trees: `segment`, `instance`, `ancestor`


### Make a (run,subrun) catalog file for your data

Next, go to your pubs folder.  Go to `dlleepubs/runtable`.

In this folder you will find a slurm submission script, `submit.sh`.  Open it an edit the following lines

    SUPERADIR=/cluster/kappa/90-days-archive/wongjiradlab/[your folder]/larcv
    LARLITEDIR=/cluster/kappa/90-days-archive/wongjiradlab/[your folder]/larlite
    SUPERATRUTH=/cluster/kappa/90-days-archive/wongjiradlab/[your folder]/larcvtruth

For data, there will not be any larcv truth images, so leave this variable blank.

*Note*: The folders all start with `/cluster/kappa/90-days-archive/wongjiradlab`.  When running on the worker nodes, the network storage drives are accessed via that path.

Launch `extract_runlist.py` to run on the cluster.

    > sbatch submit.sh

Depending on the size of your dataset, this could take awhile.  What the script is doing is cataloguing each file in the data set, and pairing larcv and larlite files by `(run,subrun,event)` of the first entry in each file.  

To check when the job is finished, you can query the job manager as to the state of your job:

    > squeue -u [your username]

When nothing returns, this means your job is done.

You should find a `filelist.txt` in the same folder you launched the job from. An example of what's inside:

```
7562 	12 	603 	supera:/cluster/kappa/90-days-archive/wongjiradlab/larbys/data/mcc8v5/run1_extbnb/larcv/larcv_wholeview_f784e0a2-bf2f-4e4e-b724-fa6dbd80f293.root 	opreco:/cluster/kappa/90-days-archive/wongjiradlab/larbys/data/mcc8v5/run1_extbnb/larlite/larlite_opreco_6304f2be-491f-4271-9efc-25b7a542ec23.root 	reco2d:/cluster/kappa/90-days-archive/wongjiradlab/larbys/data/mcc8v5/run1_extbnb/larlite/larlite_reco2d_ae4e843b-b203-4ab9-bcbb-7f9a80e35b48.root 

7562 	47 	2358 	supera:/cluster/kappa/90-days-archive/wongjiradlab/larbys/data/mcc8v5/run1_extbnb/larcv/larcv_wholeview_4557dda9-7d6a-4deb-acfa-a825b5c4d1d4.root 	opreco:/cluster/kappa/90-days-archive/wongjiradlab/larbys/data/mcc8v5/run1_extbnb/larlite/larlite_opreco_1ba60398-aba6-475e-a6ca-e72a28f3505d.root 	reco2d:/cluster/kappa/90-days-archive/wongjiradlab/larbys/data/mcc8v5/run1_extbnb/larlite/larlite_reco2d_8fd83245-5478-4ab8-8a73-92e5f9c67e05.root 

7562 	71 	3552 	supera:/cluster/kappa/90-days-archive/wongjiradlab/larbys/data/mcc8v5/run1_extbnb/larcv/larcv_wholeview_8a00d52e-4d60-4002-94ed-47bcae9a2649.root 	opreco:/cluster/kappa/90-days-archive/wongjiradlab/larbys/data/mcc8v5/run1_extbnb/larlite/larlite_opreco_4763fff7-76fe-4d4d-8b56-472ce9e1d92e.root 	reco2d:/cluster/kappa/90-days-archive/wongjiradlab/larbys/data/mcc8v5/run1_extbnb/larlite/larlite_reco2d_1c551b47-c74f-40b2-96ea-0269ae6d9e52.root 

7562 	109 	5451 	supera:/cluster/kappa/90-days-archive/wongjiradlab/larbys/data/mcc8v5/run1_extbnb/larcv/larcv_wholeview_7a6fce4e-09ef-4513-9f19-37fb62e8f174.root 	opreco:/cluster/kappa/90-days-archive/wongjiradlab/larbys/data/mcc8v5/run1_extbnb/larlite/larlite_opreco_f89394f9-c844-410c-9ee1-1e34cc19fa62.root 	reco2d:/cluster/kappa/90-days-archive/wongjiradlab/larbys/data/mcc8v5/run1_extbnb/larlite/larlite_reco2d_68cac8b9-8fac-4bbc-9d3b-9f05dc59635e.root 

7562 	165 	8252 	supera:/cluster/kappa/90-days-archive/wongjiradlab/larbys/data/mcc8v5/run1_extbnb/larcv/larcv_wholeview_dfdc5e29-f2d2-4efd-93c2-f95151fe921e.root 	opreco:/cluster/kappa/90-days-archive/wongjiradlab/larbys/data/mcc8v5/run1_extbnb/larlite/larlite_opreco_13038257-8317-483c-876a-d1672ca0617e.root 	reco2d:/cluster/kappa/90-days-archive/wongjiradlab/larbys/data/mcc8v5/run1_extbnb/larlite/larlite_reco2d_37bdcd68-490b-42fb-a766-051a9a605d9e.root 
```

### Import the list of files into the DLLEE Pubs database

First, come up with a name for your dataset.  Past examples include:

* `mcc8v4_cocktail_p00`: part 0 of the MCC8.4 BNB+cosmic MC "cocktail" files
* `mcc8v6_extbnb`: EXT BNB files processed with the MCC8.5-tagged version of `uboonecode`

Then, run `define_project.py` with

    > python define_project.py [datasetname] filename.txt

If `filename.txt` was changed to something else, replace it above.

## Option 2: importing files into a dropbox

This option is for setting up a "drop" box where one deposits files and a DLLEE pubs project will find it, move it into a folder for the production files.

*NOT SETUP YET*

# configuring the series of projects to process the data

## Making the configuration file
After setting up the dataset, we need to configure the projects that process the files.

The easiest thing to do is to modify an existing project file. Configuration files are in `[pubs_folder]/dlleepubs/cfg/template/`.  We have provided templates for stage 1 files:

* `stage1_mc_template.cfg`: for MC files (i.e. expects there to be MC Truth information/images)
* `stage1_data_template.cfg`: for data files (or MC files w/o truth information)

In the templates, replace `DATASET` with the `[datasetname]` you used when running `define_project.py`.

If you want to control which projects are activated, set the `ENABLED` flag for a given project.

## Register project with pubs

Go back to the top-level pubs directory.  From there, we can register the configuration using

    > ./sbin/register_project [cfg file]

Note that if you want to change a configuration parameter, edit your cfg file and then use the same command above to update the database.


# Start the PUBS daemon

The daemon will run the project commands at some interval (90 seconds is default).  To start either the production or test daemon, respectively, run from the PUBs top directory

     > ./bin/daemon.sh start

     > ./bin/test_daemon.sh start

If you need to stop the daemon, similarly use

     > ./bin/daemon.sh stop

     > ./bin/test_daemon.sh stop

When starting a new job, it is good to monitor the logs from time to time.  From the PUBs top directory, you can watch the log for the production and test daemons, respectively, with

     > tail -f /cluster/tufts/wongjiradlab/larbys/publog/proc_daemon.log

     > tail -f /cluster/tufts/wongjiradlab/larbys/testpublog/proc_daemon.log