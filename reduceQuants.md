reduceQuants( data, name, measure, metric )

* data - a data.frame obtained from [[getQuants]]
* name - the naming base for the results
* measure - the measure to reduce (e.g. "thickness" )
* metric - the metric to reduce ( e.g. "mean" )


path="/data/grossman/pipedream2018/crossSectional/antsct"
ids = c("100006","100013","100015","100061","100064")
labels = getQuantsLabelNumbers( system="mindboggle", hemisphere="left", cortex=TRUE, group="temporal" )
lctData = getQuants(path=path, id=ids, label=labels, system="mindboggle", measure=c("volume","thickness"), metric=c("numeric", "mean") )
lctReduced = reduceQuants( lctData, "left_temporal_cortex", "thickness", "mean")
