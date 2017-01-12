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

