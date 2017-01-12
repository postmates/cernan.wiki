Cernan has many different options to configure its runtime behaviour. While a
few command line flags are available the preferred method to configure cernan is
via a toml file. This page discusses the options available for configuration in
that format.

## Sources

The cernan server has options to control which ports and protocols are running
ingestion interfaces. These are referred to as 'sources'. You may read more
about sources [here](Sources). In this example we enable three sources, one each
for statsd, graphite and native:

```
[sources.statsd.primary]
port = 8125 # UDP port to bind for statsd traffic. [default: 8125]

[sources.graphite.primary]
port = 2003 # TCP port to bind for graphite traffic. [default: 2003]

[sources.native]
port = 1972 # TCP port to bind for native cernan traffic. [default: 1972]
```

All sources are optional and may be present in configuration but in a disabled
state. For example, this configuration disables the statsd listeners but keeps
graphite going:

```
[sources.statsd.primary]
enabled = false
port = 8125

[sources.statsd.secondary]
enabled = false
port = 8126

[sources.graphite.primary]
port = 2003
```

It is possible to run multiple sources that cover the same protocol so long as
they are offset on different ports. Each source must be named uniquely. In the
above we have three sources--only one of which is enabled--named
`sources.statsd.primary`, `sources.statsd.secondary` and
`sources.graphite.primary`. All _must_ have a unique name. The native server is
distinct. It is a singleton.

The native protocol is cernan's preferred method of ingestion. The file
`resources/protobufs/native_protocol.proto` defines the encoding. Cernan
requires that each encoded payload be sent over TCP. The payload must be length
prefixed, the length being an unsigned, network-ordered 32 bit integer. Please
see the the above encoding definition for more details.

In addition to network ports, cernan is able to ingest log files. This is
configured in a different manner than the above as there may be many different
file ingesters. Files are also considered sources. 

```
[sources.files.very_important]
path = "/var/log/upstart/very_important.log"
```

Will follow a single file. 

```
[sources.files.var_log_logs]
path = "/var/log/**/*.log"
```

Will follow all files that match the above pattern. 

```
[sources.files.var_log_logs]
path = "/var/log/**/*.log"

[sources.files.temporary_log]
path = "/tmp/temporary.log"
```

Will follow all the files that match `/var/log/**/*.log` as well as
`/tmp/temporary.log`. Cernan will pick up new files that match the given
patterns, though it make take up to a minute for cernan to start ingesting them.

## Forwards

A forward is a routing distination from one source or filter to potentially many
sinks or filters. Each source _must_ set at least one forward. Forwards are
configured through the `forwards` parameter on each source. Consider the
following:

```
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
enabled. The primary statsd source is will forward all of its metrics to the
console sink while the secondary statsd source will forward to the null
sink. The graphite source will forward its metrics to all available sinks.

## Flush Interval

By default cernan's sinks will flush every sixty seconds. You may adjust this
behaviour can be configured by modifying the `flush-interval` directive:

``` flush-interval=<INT> How frequently to flush metrics to the sinks in
seconds. [default: 60].  ```

The `flush-interval` does not affect aggregations. A full discussion of cernan's
aggregation model is discussed in the page [data-model](data-model).

## Data Directory 

By default cernan will put its on-disk queues into TMPDIR. While this is
acceptable for testing and development this is not desirable for production
deployments. You may adjust where cernan stores its on-disk queues with the
`data-directory` directive:

```
data-directory = "/var/lib/cernan/"
```

In the above, we are requiring that cernan store its files in
`/var/lib/cernan`. The structure of this data is not defined. Cernan will _not_
create the path `data-directory` points to if it does not exist.

## Elliding Points

In some cases it's not nessary for cernan to ship the aggregates of each point
for every second it receives them to achieve a statistically accurate impression
of your system. To that end, cernan allows the user to control the width of
aggregation bins on a per-source basis. For instance, the following will
aggregate points into 1 second bins on the console sink and 10 second bins for
the wavefront sink:

```
[sinks.console]
bin_width = 1

[sinks.wavefront]
bin_width = 10
```

## Filters

Cernan provides a facility for transforming in-flight telemetry and logs. This
facility is the 'filter'. Filters are programmable
in [lua 5.3](https://www.lua.org/). The full API is documented in the project
wiki [here](https://github.com/postmates/cernan/wiki/Filter-API). 

Let's say we want to write a filter to strip instance metadata from collectd
metrics. Recall that collectd metric names look like so:

    collectd.computer_name.interface-lo.if_errors.tx

and what we'd like to do is avoid emitting the 'computer_name' to our
sinks. Enabling filters in configuration is much like enabling a sink or source. 

```
scripts-directory = "examples/scripts/"

[sources]
  [sources.graphite.primary]
  enabled = true
  port = 2004
  forwards = ["filters.collectd_scrub"]

[filters]
  [filters.collectd_scrub]
  script = "collectd_scrub.lua"
  forwards = ["sinks.console"]

[sinks]
  [sinks.console]
  bin_width = 1
```

Note that `scripts-directory` must exist and contain the file
`collectd_scrub.lua`. The scrub program:

```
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

Please see [Filters-API](Filters-API) in this wiki for more details.

## Sinks

By default no sinks are enabled. In this mode cernan server doesn't do that
much. Sinks are configured individually, by name. To enable a sink with defaults
it is sufficient to make an entry for it. In the following, all sinks are
enabled with their default:

```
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

```
[tags]
source = cernan
```

Each key / value pair will converted to the appropriate tag, depending on the
sink. Milestone [0.5.0 - agena](https://github.com/postmates/cernan/milestone/7)
increases cernan's ambitions with regard to tags.

### console

The console sink accepts points and aggregates them into
[buckets](https://github.com/postmates/cernan/blob/master/src/buckets.rs), as
the wavefront sink does. The console sink will, once per `flush-interval`, print
its aggregations. The console sink is useful for smoke testing applications.

The console sink accepts only one configuration parameter, `bin_width`.

```
bin_width=<INT>    The width in seconds for aggregating bins. [default: 1].
```

### wavefront

The wavefront sink has additional options for defining where the wavefront
proxy runs:

```
port=<INT>         The port wavefront proxy is running on. [default: 2878].
host=<STRING>      The host wavefront proxy is running on. [default: 127.0.0.1].
bin_width=<INT>    The width in seconds for aggregating bins. [default: 1].
```

You may find an example configuration file in `examples/configs/basic.toml` The
TOML specification is [here](https://github.com/toml-lang/toml).

### influxdb

The InfluxDB sink has options for defining where the InfluxDB ingestion runs:

```
port=<INT>         The port influxdb is running on. [default: 8089].
host=<STRING>      The host influxdb is running on. [default: 127.0.0.1].
bin_width=<INT>    The width in seconds for aggregating bins. [default: 1].
```

You may find an example configuration file in `examples/configs/basic.toml` The
TOML specification is [here](https://github.com/toml-lang/toml).

### null

The null sink accepts points and immediately discards them. This is useful for
testing deployments of cernan, especially on systems with slow disks. For more
information, see the section on 'Durability' and also the section on 'Resource
Consumption'.

There are no configurable options for the null sink.

### firehose 

The `firehose` sink accepts logging information and emits it
into
[Amazon Kinesis Firehose](https://aws.amazon.com/kinesis/firehose/). Kinesis
Firehose can be configured to emit into multiple targets.

You may configure multiple firehoses. In the following, two firehoses are
configured: 

```
[sinks.firehose.stream_one]
delivery_stream = "stream_one"
batch_size = 20

[sinks.firehose.stream_two]
delivery_stream = "stream_two"
batch_size = 800
region = "us-east-1"
```

By default, region is equivalent to `us-west-2`. In the above `stream_one`
should exist in `us-west-2` and `stream_two` in `us-east-1`. 

### native 

The `native` sink accepts both telemetry and logging information and is intended
to be used for one cernan to pass information onto another. In earlier versions
of cernan this was referred to as 'federation' but over an undefined
protocol. The `native` sink uses cernan's native protocol, defined above.

You may have only one native sink. 

```
[sinks.native]
host = "foo.example.com"
port = 1972
```

- - - 

Write the following configuration out to disk 

Consider the following configuration:

```toml
data-directory = "data/"
scripts-directory = "examples/scripts/"

flush-interval = 5

[tags]
service = "really_important"
machine_id = "hopper-compute00"

[sources]
  [sources.statsd.primary]
  enabled = true
  port = 8125
  forwards = ["sinks.console", "sinks.influxdb", "sinks.wavefront"]

  [sources.native_server]
  ip = "127.0.0.1"
  port = 1972
  forwards = ["sinks.influxdb", "sinks.wavefront"]

  [sources.graphite.primary]
  enabled = true
  port = 2004
  forwards = ["filters.collectd_scrub"]

  [sources.graphite.secondary]
  enabled = true
  port = 2005
  forwards = ["sinks.native"]

  [sources.files]
  [sources.files.var_log]
  path = "/var/log/*.log"
  forwards = ["sinks.firehose.stream_one"]

[filters]
  [filters.collectd_scrub]
  script = "collectd_scrub.lua"
  forwards = ["sinks.wavefront"]

[sinks]
  [sinks.console]
  bin_width = 1

  [sinks.wavefront]
  port = 2878
  host = "yourproxy.example.org"
  bin_width = 1

  [sinks.influxdb] 
  port = 8089
  host = "influxdb.example.org"
  bin_width = 1

  [sinks.native]
  host = "cernan.example.org"
  port = 1972

  [sinks.firehose.stream_one]
  delivery_stream = "stream_one"
  batch_size = 800
  region = "us-east-1"
```

There is... there is a lot going on here. Let's break it down. 

```toml
data-directory = "data/"
scripts-directory = "examples/scripts/"

flush-interval = 5

[tags]
service = "really_important"
machine_id = "hopper-compute00"
```

