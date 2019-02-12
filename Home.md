
Quality control, quantifying regional values, and querying of ANTs output. There are three main components to QuANTs.

* R functions used to query to data stored in the .csv files using [[getQuants]]
* Label system definitions that define the relationship between labels and anatomy
* Rscripts used to generate .csv files to summarize measures using label systems

Some useful R functions include:

* [[reduceQuants]] - reduce a set of regions into a single measure per subject. Useful for doing something like: finding the volume and mean cortical thickness in left frontal cortex.

Rather than installing QuANTs on your own machine it may be easiest to use to R installed at: 

/data/grossman/pipedream2018/bin/R/R-3.4.3/bin/R

For questions (at Penn) please post on the #quants channel at https://ftdc-picsl.slack.com


