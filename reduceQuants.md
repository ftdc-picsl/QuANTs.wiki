reduceQuants( data, name, measure, metric )

* data - a data.frame obtained from [[getQuants]]
* name - the naming base for the results
* measure - the measure to reduce (e.g. "thickness" )
* metric - the metric to reduce ( e.g. "mean" )

Here is an example showing how to use this function to obtain the mean cortical thickness in the left temporal cortex:

First we identify where the data is and which subjects to use
<pre>
path="/data/grossman/pipedream2018/crossSectional/antsct"
ids = c("100006","100013","100015","100061","100064")
</pre>

Next we get the label number for the desired grouping of labels, here that is left temporal cortex
<pre>
labels = getQuantsLabelNumbers( system="mindboggle", hemisphere="left", cortex=TRUE, group="temporal" )
</pre>

Now we get the values, note that in order to correctly average over the regions, we also need to get their volume values
<pre>
lctData = getQuants(path=path, id=ids, label=labels, system="mindboggle", measure=c("volume","thickness"), metric=c("numeric", "mean") )
</pre>

Finally, we make the call to reduceQuants() to obtain a single reduce value for each subject/timepoint combination.
<pre>
lctReduced = reduceQuants( lctData, "left_temporal_cortex", "thickness", "mean")
</pre>