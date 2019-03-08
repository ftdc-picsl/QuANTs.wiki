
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

The workhouse of the package is the [[getQuants]] function. Here we'll describe its basic use and later we will discuss some helper functions that can make more complex tasks less complicated. The basic idea behind getQuants() is that allows the user to treat the output of the image processing pipeline as a database that one can query to obtain the data of interest. getQuants() attempts to fullfill the following request: "For the data stored at this location, I would like to obtain this summary of this measure in this anatomy for these subjects whose data was acquired on these dates."



* [[reduceQuants]] - reduce a set of regions into a single measure per subject. Useful for doing something like: finding the volume and mean cortical thickness in left frontal cortex.





