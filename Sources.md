Sources are the methods by which cernan ingests telemetry and log lines into
itself. This page covers the available sources and how their semantics map into
cernan's internal [data model](Data-Model).

Sources are of two categories: "stable" and "experimental". It is expected that
a "stable" source will be fit for purpose where an "experimental" source is
still being tested in production-like conditions or waiting for community
review.

## Stable

### Files

File sources match file paths on-disk and follow the files that match said
pattern. For instance, if a file source is configured to match
`/var/log/**/*.log` then any file which appears under a directory in `/var/log`
and ends in `.log` will be followed--across truncations--by cernan. The files do
not have to exist at cernan start: cernan will discover new files as it runs.

Individual lines are mapped onto the `LogLine` concept in cernan's native
protocol.

You may find files' configuration options [here](Configuration#files).

### Graphite

Graphite sources
convert
[plaintext graphite](https://graphite.readthedocs.io/en/latest/feeding-carbon.html#the-plaintext-protocol) encoded
payloads into `Telemetry` messages in cernan's native protocol. If cernan
receives the following graphite plaintext line:

    a.metric 10 1878912712\n

then this will result in:

```rust 
Telemetry {
    name: "a.metric",
    samples: [10],
    persisted: false,
    method: AggregationMethod::SET,
    metadata: {},
    timestamp_ms: 1878912712000, 
}
```

That is, all graphite messages are interpreted as an ephemeral, SET Telemetry message. 

### Statsd

The statsd source
accepts
[etsy/statsd](https://github.com/etsy/statsd/blob/master/docs/metric_types.md)
encoded payloads. The mapping of statsd lines into cernan's internal model is
straightforward but does require an understanding of the statsd protocol. The
basic statsd line is:

    METRIC_NAME:[+|-]VALUE|TYPE[@SAMPLE]

That is, a metric name is separated from its value by a colon and the value may
or may not be signed. The value is separated from the line-type by a pipe and
the type may or may not be followed by a sample rate for the value. The types
are:

  * `c` -- counter -- summation in a windowed interval 
  * `g` -- gauge -- set _or_ summation, depending on the sign of the value
  * `ms` -- timer -- windowed percentiles 
  * `h` -- histogram -- windowed percentiles

In order, these map as follows:

  * `c` => Telemetry: empherial, SUM
  * `g`, signed => Telemetry: persisted, SUM
  * `g`, unsigned => Telemetry: persisted, SET
  * `ms` => Telemetry: empherial, SUMMARIZE | HISTOGRAM
  * `h` => Telemetry: ephemeral, SUMMARIZE | HISTOGRAM

Please see [statsd source](https://github.com/postmates/cernan/wiki/Configuration#statsd) 
configuration documentation for a discussion of the SUMMARIZE | HISTOGRAM 
mapping. 

## Experimental 

### Native

The native source is the preferred method for clients which want precise control
over the interpretation of their metrics or intend to ship metrics at a high
rate. The native source is defined by the native protocol, discussed at
length
[here](https://github.com/postmates/cernan/blob/master/resources/protobufs/native.proto). There
is no interpretive step for the native protocol as it and cernan's internal
model are the same.

Though it is the preferred method, there are very few clients using the native
source. We would like community feedback on its ergonomics before declaring it
stable. 