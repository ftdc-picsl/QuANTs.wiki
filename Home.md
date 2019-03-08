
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

The workhouse of the package is the [[getQuants]] function. Follow the link to learn more about its basic use and links to helper functions that can make more complex tasks less complicated. The basic idea behind [[getQuants]] is that allows the user to treat the output of the image processing pipeline as a database that one can query to obtain the data of interest. In other words, [[getQuants]] attempts to fulfill the following request: "For the data stored at this **_location_**, I would like to obtain this **_summary_** of this **_measure_** in this **_anatomy_** for these **_subjects_** whose data was acquired on these **_dates_**."



* [[reduceQuants]] - reduce a set of regions into a single measure per subject. Useful for doing something like: finding the volume and mean cortical thickness in left frontal cortex.





