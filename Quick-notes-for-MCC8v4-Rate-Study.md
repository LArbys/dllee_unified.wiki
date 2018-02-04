Rates from MCC8v4 (scraped) ana tree

Using 17 cm FV in order to compare against [docdb-2876](https://microboone-docdb.fnal.gov/cgi-bin/private/RetrieveFile?docid=2876&filename=ubooneRates.pdf&version=3). 

Scaled to 6.6E20. Using flux reweights.

Note, low stats calculations. Only using 47,000 entries.

    FV: nuvtx[2]>17.0 && nuvtx[2]<1036-17.0 && nuvtx[0]>17.0 && nuvtx[0]<256-17.0 && nuvtx[1]>-100 && nuvtx[1]<100


| Mode          | Events      | Definition  |
| ------------- |-------------| ------------|
| CC inclusive  | 152,410     | FV && ccnc==0 && nufluxpdg=14 |
| CC inclusive (no MEC) | 121,643 | FV && ccnc==0 && nufluxpdg=14 && mode<10 |
| CC-QE | 67756 | FV && ccnc==0 && nufluxpdg=14 && mode==0 |
| CC-RES | 39823 | FV && ccnc==0 && nufluxpdg=14 && mode==1 |
| CC-DIS | 13474 | FV && ccnc==0 && nufluxpdg=14 && mode==2 |
| CC-Coh | 589   | FV && ccnc==0 && nufluxpdg=14 && mode==3 |
