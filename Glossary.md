## Aggregation

Aggregation controls the way samples in the same time series are combined
together in the same time bin. The aggregations in use inside cernan are defined
in the [Data Model](Data-Model#Aggregation) documentation.

## Filters

A `Filter` in cernan is a structure that receives and
emits [`metrics`](Glossary#Metrics), potentially modifying, delaying or dropping
the metric in-flight. See the filter [documentation](Filters) for more details.

## LogLines

A line from a newline delimited log file, plus associated metadata
like [tags](Glossary#Tags) and time of receipt. The definition in source
is
[src/metric/logline.rs](https://github.com/postmates/cernan/blob/master/src/metric/logline.rs).

## Metrics

A union concept of [`Telemetry`](Glossary#Telemetry)
and [`LogLines`](Glossary#LogLines). This is a shorthand for discussion and is
not reflected in the source of cernan.

## Sink

A `Sink` in cernan is a structure that recives [`metrics`](Glossary#Metrics) and
emits them to some external service. Please see sink [documentation](Sinks) for
more details.

## Source

A `Source` in cernan is a structure that emits [`metrics`](Glossary#Metrics)
into [`Filters`](Glossary#Filters) or [`Sinks`](Glossary#Sink). A `Source` may
produce metrics independently or ingest information from the outside
world. Please see source [documentation](Sources) for more details.

## Telemetry

One or more numeric values associated in time, plus associated metadata
including preferred [aggregation](Glossary#Aggregation)
and [tags](Glossary#Tags). The definition in source is
[src/metric/telemetry.rs](https://github.com/postmates/cernan/blob/master/src/metric/telemetry.rs).

## Tags

Tags are key / value pairs of unstructured text that ride
inside [`Telemetry`](Glossary#Telemetry) and [`LogLines`](Glossary#LogLines),
are manipulable by [`Filters`](Glossary#Filters) and can be used to distinguish
metrics with the same name.
