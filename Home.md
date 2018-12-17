
Quality control, quantifying regional values, and querying of ANTs output. There are three main components to QuANTs.

* R functions used to query to data stored in the .csv files using [[getQuants]]
* Label system definitions that define the relationship between labels and anatomy
* Rscripts used to generate .csv files to summarize measures using label systems

Some useful R functions include:
reduceQuants(data, name, measure, metric) - reduce a set of regions into a single measure per subject. Useful for doing something like: finding the volume and mean cortical thickness in left frontal cortex.


