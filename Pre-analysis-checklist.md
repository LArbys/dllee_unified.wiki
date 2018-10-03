## Studying the efficiency of `stage1`
* After each release of the tagger or modification of the PMT precuts it's useful to check the efficiency of finding a cROI and passing the PMT precuts to make sure the upstream cuts are behaving as expected. The study can be simply done with three files: `mc_information.root`, `pmt_precut_dump.root`, and the `dllee_analysis.root` files.

### What is the cROI?
* An algorithm which places a ROI on the image at the mean position of the flash location which reduces the size of the search region for the vertexing algorithm. You can find the number of cROI found in the event from the `dllee_analysis.root` files.

### What are the PMT precuts?
* An optical cut in our analysis which analyzes the amount and distribution of light in our optical system. The cuts are described here: [docid=7779](https://microboone-docdb.fnal.gov/cgi-bin/private/ShowDocument?docid=7779). You can find whether the event passed the PMT precuts by looking at the `passed` parameter in the `pmt_precut_dump.root` file

### What is the `mc_information.root` used for?
* This file contains the **larlite based** 1L1P topological filter called `selected1L1P`. This filter is known to differ by a minor amount from the **larcv based** 1L1P filter. This file also contains some simple truth level information about the event



