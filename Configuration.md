Cernan has many different options to configure its runtime behaviour. While a
few command line flags are available the preferred method to configure cernan is
via a toml file. This page discusses the options available for configuration in
that format.

## Sources

The cernan server has options to control which ports and protocols are running
ingestion interfaces. These are referred to as 'sources'. You may read more
about sources [here](Sources). By default cernan will listen on UDP:8125 and
TCP:2003 for statsd and graphite traffic. In the following, all sources that 
can be enabled with defaults are:

```toml
[sources]
  [sources.statsd.primary]
  [sources.graphite.primary]
  [sources.native]
```

### statsd 

The statsd source
accepts
[etsy/statsd](https://github.com/etsy/statsd/blob/master/docs/metric_types.md)
encoded payloads. This source will listen on both IPv4 and IPv6 UDP sockets with
configurable port. The options available for statsd are:

```
enabled=<BOOL>       Whether the source is enabled. [default: true]
port=<PORT>          The port for the source to listen on, both IPv4 and IPv6. [default: 8125]
forwards=<[STRINGS]> The filters and/or sinks to forward into. 
mapping = ARRAY      See below
```

As alluded to in the [statsd source](https://github.com/postmates/cernan/wiki/Sources#statsd)
documentation statsd timers and statsd histograms may be mapped to different
cernan aggregations, either [SUMMARIZE or HISTOGRAM](https://github.com/postmates/cernan/wiki/Data-Model#aggregation). The `mapping` array controls, well, this mapping. Each 
member of the array is a table with the following options:

```
mask=<REGEX>         Metrics with names that match mask will be mapped 
bounds=<FLOAT ARRAY> Sets the upper limit of the histogram bins
```

If a timer or histogram metric does not match a mapping that metric will be
interpreted as a SUMMARIZE metric. If a metric would match multiple mappings
then the mapping listed first in configuration will be the one it matches.

You may configure multiple statsd sources. A fully explicit configuration of
three statsd sources follows:

```toml
[sources]
  [sources.statsd.primary]
  enabled = true
  port = 8125
  forwards = []

  [sources.statsd.primary.mapping]
  [sources.statsd.primary.mapping.foo_bar]
  mask = "foo.bar.*"
  bounds = [0.0, 10.0, 1000.0]

  [sources.statsd.primary.mapping.default]
  mask = ".*"
  bounds = [0.0, 0.1, 10.0, 100.0]

  [sources.statsd.secondary]
  enabled = true
  port = 8126
  forwards = []

  [sources.statsd.disabled]
  enabled = false
  port = 8127
  forwards = []
```

We defer discussion of `forwards` to a [later section](#forwards).

### graphite 

The graphite source
accepts
[plaintext graphite](https://graphite.readthedocs.io/en/latest/feeding-carbon.html#the-plaintext-protocol) encoded
payloads. This source will listen on both IPv4 and IPv6 TCP sockets with
configurable port. The options available for graphite are:

```
enabled=<BOOL>       Whether the source is enabled. [default: true]
port=<PORT>          The port for the source to listen on, both IPv4 and IPv6. [default: 8125]
forwards=<[STRINGS]> The filters and/or sinks to forward into. 
```

You may configure multiple graphite sources. A fully explicit configuration of
three graphite sources follows:

```toml
[sources]
  [sources.graphite.primary]
  enabled = true
  port = 2003
  delete-gauges = true
  forwards = []

  [sources.graphite.secondary]
  enabled = true
  port = 2004
  delete-gauges = false
  forwards = []

  [sources.graphite.disabled]
  enabled = false
  port = 2005
  delete-gauges = true
  forwards = []
```

We defer discussion of `forwards` to a [later section](#forwards).

### native

The native protocol is cernan's preferred method of ingestion. The
file
[`resources/protobufs/native_protocol.proto`](https://github.com/postmates/cernan/blob/master/resources/protobufs/native.proto) defines
the encoding. Cernan requires that each encoded payload be sent over TCP. The
payload must be length prefixed, the length being an unsigned, network-ordered
32 bit integer. Please see the the above encoding definition for more
details. The options available for native are:

```
enabled=<BOOL>       Whether the source is enabled. [default: true]
ip=<IP>              IP address to bind to. [default: 0.0.0.0]
port=<PORT>          The port for the source to listen on. [default: 1972]
forwards=<[STRINGS]> The filters and/or sinks to forward into. 
```

The native source is a singleton: you may have only one. A fully explicit
configuration of a source follows:

```toml
[sources]
  [sources.native]
  ip = "127.0.0.1"
  port = 1972
```

We defer discussion of `forwards` to a [later section](#forwards).

### internal 

The internal sink is cernan's source of self-telemetry. That is, internal code modules
produce telemetry that can be used by operational staff to understand cernan's runtime 
behaviour. These are all named `cernan.*`. As of this writing no exact list of self-telemetry
exists. End-users cannot create self-telemetry. 

The options available for internal are:

```
forwards=<[STRINGS]> The filters and/or sinks to forward into. 
```

The internal source is a singleton: you may have only one. If no forwards
are given the source is considered to be disabled. 

We defer discussion of `forwards` to a [later section](#forwards).

### files 

The file source reads line-oriented log files from disk. This source will follow
files across truncations in the manner of tail. The options available for files are:

```
path=<STRING>        The file path to watch for lines.
forwards=<[STRINGS]> The filters and/or sinks to forward into.
```

You may configure multiple file sources. A fully explicit configuration of two
file sources follow:

```toml
[sources.files.var_log_logs]
path = "/var/log/**/*.log"

[sources.files.temporary_log]
path = "/tmp/temporary.log"
```

The source `files.var_log_logs` will files whose paths match
`/var/log/**/*.log`. The source `files.temporary_log` will match only
`/tmp/temporary.log`. Cernan will discover and follow new matching files as they
are created.

We defer discussion of `forwards` to a [later section](#forwards).

## Forwards

A forward is a routing distination from one source or filter to potentially many
sinks or filters. Each source _must_ set at least one forward. Forwards are
configured through the `forwards` parameter on each source. Consider the
following:

```toml
[sources]
  [sources.statsd.primary] 
  enabled = true
  port = 8125
  forwards = ["sinks.console"]
  
  [sources.statsd.secondary] 
  enabled = true
  port = 8126
  forwards = ["sinks.null"]

  [sources.graphite.primary] 
  enabled = true
  port = 2004
  forwards = ["sinks.null", "sinks.console"]

[sinks]
  [sinks.console] 
  bin_width = 1

  [sinks.null] 
  bin_width = 1
```

This sets up a cernan to have two statsd sources, running on ports 8125 and
8126, named 'primary' and 'secondary'. Additionally, a sole graphite source is
enabled. The primary statsd source will forward all of its metrics to the
console sink while the secondary statsd source will forward to the null
sink. The graphite source will forward its metrics to all available sinks.

## Flush Interval

By default cernan's sinks will flush every sixty seconds. You may adjust this
behaviour by modifying the `flush-interval` directive:

`flush-interval=<INT> How frequently to flush metrics to the sinks in seconds. [default: 60].`

The `flush-interval` does not affect aggregations. A full discussion of cernan's
aggregation model is discussed in this wiki's [data model](Data-Model) page. Sinks
will accept independent flush interval configuration but this must be specified with
`flush_interval`. Note the underscore. 

## Global Tags

For sinks which support it cernan can report metadata about the metric. These are called "tags" by some aggregators and cernan uses this terminology. You may configure tags per-sink – see sink documentation – or you may specify global tags to be applied to all sinks. You may set global tags like so:

```
[tags]
source = "cernan"
hostname = { environment: true, value: "HOSTNAME" }
```

The first will set the tag `source` to have the value `cernan`, the second will set `hostname` to have the environment variable value of `HOSTNAME`. Each key / value pair will converted to the appropriate tag, depending on the sink.

## Hopper Index Size

Cernan separates its source / filter / sink threads by using a disk-backed mpsc variant called Hopper. In overload conditions hopper will buffer data to disk, keeping cernan's memory use low. Hopper works by writing index files to disk. This option controls the maximum size of these files. 

```
max-hopper-queue-bytes = <INT> Soft-maximum size in bytes of hopper index files [default: 104857600]
```

The default size of the index files is 100MB. On disk constrained systems with complex event routing you may wish to set this value lower. 

## Data Directory 

By default cernan will put its on-disk queues into TMPDIR. While this is
acceptable for testing and development this is not desirable for production
deployments. You may adjust where cernan stores its on-disk queues with the
`data-directory` directive:

```toml
data-directory = "/var/lib/cernan/"
```

In the above, we are requiring that cernan store its files in
`/var/lib/cernan`. The structure of this data is not defined. Cernan will _not_
create the path `data-directory` points to if it does not exist.

## Eliding Points

In some cases it's not nessary for cernan to ship the aggregates of each point
for every second it receives them to achieve a statistically accurate impression
of your system. To that end, cernan allows the user to control the width of
aggregation bins on a per-source basis. For instance, the following will
aggregate points into 1 second bins on the console sink and 10 second bins for
the wavefront sink:

```toml
[sinks.console]
bin_width = 1

[sinks.wavefront]
bin_width = 10
```

## Filters

Cernan provides a facility for transforming in-flight telemetry and logs. This
facility is the 'filter'. Filters are programmable
in [lua 5.3](https://www.lua.org/). The full API is
documented [elsewhere in this wiki](Filters#api).

Let's say we want to write a filter to strip instance metadata from collectd
metrics. Recall that collectd metric names look like so:

    collectd.computer_name.interface-lo.if_errors.tx

and what we'd like to do is avoid emitting the 'computer_name' to our
sinks. Enabling filters in configuration is much like enabling a sink or source. 

```toml
scripts-directory = "examples/scripts/"

[sources]
  [sources.graphite.primary]
  enabled = true
  port = 2004
  forwards = ["filters.programmable.collectd_scrub"]

[filters]
  [filters.programmable.collectd_scrub]
  script = "collectd_scrub.lua"
  forwards = ["sinks.console"]

[sinks]
  [sinks.console]
  bin_width = 1
```

Note that `scripts-directory` must exist and contain the file
`collectd_scrub.lua`. The scrub program:

```lua
count_per_tick = 0

function process_metric(pyld)
   count_per_tick = count_per_tick + 1

   local old_name = payload.metric_name(pyld, 1)
   local collectd, rest = string.match(old_name, "^(collectd)[%.@][%w_]+(.*)")
   if collectd ~= nil then
      local new_name = string.format("%s%s", collectd, rest)
      payload.set_metric_name(pyld, 1, new_name)
   end
end

function process_log(pyld)
end

function tick(pyld)
   payload.push_metric(pyld, "count_per_tick", count_per_tick)
   payload.push_log(pyld, string.format("count_per_tick: %s", count_per_tick))
   count_per_tick = 0
end 
```

Cernan will pass every metric through the function `process_metric` and this
program will inspect the name, extract the offending bit of metadata and reset
the name in the payload metric. 

There's a little more than filtering going on here. Every `flush-interval` a
filter's `tick` will be called. `collectd_scrub` is pushing a new metric called
`count_per_tick` into the payload, as well as a new log line. 

Payloads are indexed from 1. Negative offsets are also supported, as in
Lua. This is a break from similar systems like heka that index from 0. Metrics
and logs are indexed separately. 

Please see [Filters-API](Filters#api) in this wiki for more details.

## Sinks

By default no sinks are enabled. In this mode cernan server doesn't do that
much. Sinks are configured individually, by name. To enable a sink with defaults
it is sufficient to make an entry for it. In the following, all sinks are
enabled with their defaults:

```toml
[sinks]
  [sinks.console]
  [sinks.wavefront]
  [sinks.null]
  [sinks.firehose.stream_one]
```

For sinks which support it cernan can report metadata about the
metric. These are called "tags" by some aggregators and cernan uses this
terminology. In AWS you might choose to include your instance ID with each
metric point, as well as the service name. You may set tags like so:

```toml
[tags]
source = cernan
```

Each key / value pair will converted to the appropriate tag, depending on the
sink.

### console

The console sink accepts points and aggregates them into
[buckets](https://github.com/postmates/cernan/blob/master/src/buckets.rs), as
the wavefront sink does. The console sink will, once per `flush-interval`, print
its aggregations. The console sink is useful for smoke testing applications.

The console sink accepts only one configuration parameter, `bin_width`. A fully
explicit configuration of the console sink follows:

```toml
[sinks]
  [sinks.console]
  bin_width = 10
```

This enables the console sink and aggregates all points into bins ten seconds
wide.

### wavefront

The wavefront sink has additional options for defining where the wavefront
proxy runs and what data will be sent to it:

```
port=<INT>         The port wavefront proxy is running on. [default: 2878].
host=<STRING>      The host wavefront proxy is running on. [default: 127.0.0.1].
bin_width=<INT>    The width in seconds for aggregating bins. [default: 1].
percentiles=<MAP>  A map from key-name to a percentile.
padding=<MAP>      A map from aggregation kind to boolean. (Since 0.7.2)
```

cernan is able to compute arbitrary percentiles over its aggregated data. The default
percentiles sent to the Wavefront sink are given below. This configuration allows end-users to
reduce or change the percentiles shipped. 

A fully explicit configuration of the wavefront sink follows: 

```toml
[sinks]
  [sinks.wavefront]
  bin_width = 10
  host = "wavefront-proxy.example.org"
  port = 2878

  [sinks.wavefront.padding]
  set = true
  sum = false
  histogram = true
  summarize = false

  [sinks.wavefront.percentiles]
  min = 0.0
  max = 1.0
  2 = 0.02
  9 = 0.09
  25 = 0.25
  50 = 0.50
  75 = 0.75
  90 = 0.90
  91 = 0.91
  95 = 0.95
  98 = 0.98
  99 = 0.99
  999 = 0.999
```

This enables the wavefront sink, pointing cernan to a proxy running at
"wavefront-proxy.example.org" which listens on port 2878. The wavefront sink
will aggregate into bins ten seconds wide and ship thirteen distinct points
for every SUMMARY telemetry. 

A note on padding: cernan Wavefront sink 'pads' zeros when configured by the
user. This means that for two points in a time-series separated by more than
one bin width cernan will insert one or two but no more zeros in the 'gap'. The
full discussion and justification may be found [here](https://github.com/postmates/cernan/issues/247).

### influxdb

The InfluxDB sink has options for defining where the InfluxDB ingestion runs:

```
port=<INT>         The port influxdb is running on. [default: 8089].
host=<STRING>      The host influxdb is running on. [default: 127.0.0.1].
bin_width=<INT>    The width in seconds for aggregating bins. [default: 1].
```

A fully explicit configuration of the wavefront sink follows: 

```toml
[sinks]
  [sinks.influxdb]
  bin_width = 10
  host = "influxdb.example.org"
  port = 8089
```

This enables the influxdb sink, pointing cernan to a proxy running at
"influxdb.example.org" which listens on port 8089. The influxdb sink
will aggregate into bins ten seconds wide. 

### null

The null sink accepts points and immediately discards them. This is useful for
testing deployments of cernan and for profiling runs. There are no configurable
options for the null sink.

A fully explicit configuration of the null sink follows:

```toml
[sinks]
  [sinks.null]
```

### firehose 

The `firehose` sink accepts logging information and emits it
into
[Amazon Kinesis Firehose](https://aws.amazon.com/kinesis/firehose/). Kinesis
Firehose can be configured to emit into multiple targets. The options available
for firehose are:

```
delivery_stream=<STRING>  The delivery stream to emit into. 
region=<STRING>           The AWS region to emit into. [default: "us-west-2"].
batch_size=<INT>          The total number of records to report, per emission. [default: 400].
```

You may configure multiple firehoses. A fully explicit configuration of firehose
sinks follow:

```toml
[sinks]
  [sinks.firehose.stream_one]
  delivery_stream = "stream_one"
  batch_size = 20

  [sinks.firehose.stream_two]
  delivery_stream = "stream_two"
  batch_size = 400
  region = "us-east-1"
```

This enable two firehose sinks, the one reporting to "stream_two" in `us-east-1`
and the other reporting to "stream_one" in `us-west-2`. Emission to "stream_one"
will have only 20 records per batch write where "stream_two" will attempt 400.

### native 

The `native` sink accepts both telemetry and logging information and is intended
to be used for one cernan to pass information onto another. The `native` source
uses cernan's native protocol,
discussed [elsewhere in this wiki](Sources#native). You may have only one native
sink.

A fully explicit configuration of native sinks follow:

```toml
[sinks]
  [sinks.native]
  host = "cernan.example.org"
  port = 1972
```

This enables the firehose sink, reporting to a cernan at "cernan.example.org"
listening on port 1972.

### prometheus 

The `prometheus` sink accepts telemetry and is intended to be a scrape interface
for used for [prometheus](https://prometheus.io/). The options available for 
prometheus are:

```
port=<INTEGER>         The port to start the prometheus HTTP server on. [default: 8086]
host=<STRING>          The host to bind the prometheus HTTP server to. [default: "127.0.0.1"]
bin_width=<INTEGER>    The width in seconds for aggregating bins. [default: 1].
```

A fully explicit configuration of prometheus sink follows:

```toml
[sinks]
  [sinks.prometheus]
  host = "cernan.example.org"
  port = 8086
  bin_width = 10
```

This enables the prometheus sink, listening at "cernan.example.org" on port 8086.

### elasticsearch 

The `elasticsearch` sink accepts log lines and is intended to used in a similar 
manner to the firehose sink, above. All writes are placed under the YYYY-MM-DD 
index, though a prefix may be configured. The options available for elasticsearch are:

```
port=<INTEGER>         The port to ship log lines to. [default: 9200]
host=<STRING>          The host to ship log lines to. [default: "127.0.0.1"]
secure=<BOOL>          Whether to attempt HTTPS or not with the elasticsearch host. [default: false]
index_prefix=<STRING>  The index prefix for elasticsearch writes. [default: ""]
```

A fully explicit configuration of elasticsearch sink follows:

```toml
[sinks]
  [sinks.elasticsearch]
  host = "cernan.example.org"
  port = 8086
  secure = false
  index_prefix = "logs-"
  flush_interval = 60
```

This enables the elasticsearch sink, shipping to "cernan.example.org" on port 8086 with no security. Logs are indexed as above, prefixed by "logs-". Flushes are made every 60 seconds, independent of the global option.