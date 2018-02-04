# Rates from MCC8v4 (scraped) ana tree

*Using 17 cm FV cut* in order to compare against [docdb-2876](https://microboone-docdb.fnal.gov/cgi-bin/private/RetrieveFile?docid=2876&filename=ubooneRates.pdf&version=3). 

Scaled to 6.6E20. Using flux reweights.

Note, low stats calculations. Only using 47,000 entries.

    FV: nuvtx[2]>17.0 && nuvtx[2]<1036-17.0 && nuvtx[0]>17.0 && nuvtx[0]<256-17.0 && nuvtx[1]>-100 && nuvtx[1]<100


## By interaction mode

| Mode          | Events      | Definition  |
| ------------- |-------------| ------------|
| CC inclusive  | 152,410     | FV && ccnc==0 && nufluxpdg=14 |
| CC inclusive (no MEC) | 121,643 | FV && ccnc==0 && nufluxpdg=14 && mode<10 |
| CC-QE | 67756 | FV && ccnc==0 && nufluxpdg=14 && mode==0 |
| CC-RES | 39823 | FV && ccnc==0 && nufluxpdg=14 && mode==1 |
| CC-DIS | 13474 | FV && ccnc==0 && nufluxpdg=14 && mode==2 |
| CC-Coh | 589   | FV && ccnc==0 && nufluxpdg=14 && mode==3 |

## By Topology

Topology definitions used below and for those in doc-db cited above almost certainly different in significant ways.

Code for below is [here](https://github.com/LArbys/anatree_scraper_dllee/blob/master/scrape_anatree.cxx).

| Mode          | Events      | Definition  |
| ------------- |-------------| ------------|
| CC inclusive  | 152,410     | FV && ccnc==0 && nufluxpdg=14 |
| CC 1mu+1p+0pi | 94,288 | FV && nshowers==0 && npi0==0 && lepke>35.0 && nprotons60mev==1 && nchargedpi35mev==0 |
| CC 1mu+1p+0pi (no MEC) | 70,728 | FV && nshowers==0 && npi0==0 && lepke>35.0 && nprotons60mev==1 && nchargedpi35mev==0 && mode<10|
| CC 1mu+>1p+0pi | 29,551 | FV && nshowers==0 && npi0==0 && lepke>35.0 && nprotons60mev>1 && nchargedpi35mev==0 |