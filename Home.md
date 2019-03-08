
Quality control, quantifying regional values, and querying of ANTs output. There are three main components to QuANTs.

* An R package that provides functions for obtaining summary values for images processed by the ANTs cortical thickness pipeline
* Rscripts used to generate .csv files that summarize measures using predefined anatonical labeling systems
* Some simple tools to help in performing QC

Here we will focus on 1, the R functions that may be used to access the data in a hopefully convenient way.
For questions (at Penn) please post on the #quants channel at https://ftdc-picsl.slack.com

Rather than installing QuANTs on your own machine it may be easiest to use the R installed on the cluster:<br>
export R_LIBS=""<br>
export R_LIBS_USER=""<br>
/data/grossman/pipedream2018/bin/R/R-3.4.3/bin/R<br>
\> library(QuANTs)



* [[reduceQuants]] - reduce a set of regions into a single measure per subject. Useful for doing something like: finding the volume and mean cortical thickness in left frontal cortex.





