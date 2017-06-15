Sinks are the methods by which metrics egress cernan. This page covers the
available sources and how their semantics map into cernan's
internal [data model](Data-Model).

Sinks are of two categories: "stable" and "experimental". It is expected that a
"stable" sink will be fit for purpose where an "experimental" sink is still
being tested in production-like conditions or waiting for community review.

## Stable

### Console 

The console sink is primarily useful for development purposes. It will
periodically print aggregations of ingested Telemetry to stdout. It is _not_
wise to leave the console sink enabled in a production deployment.

### Native

The native sink encodes metrics according to
the
[native protocol](https://github.com/postmates/cernan/blob/master/resources/protobufs/native.proto) and
forwards these on to another cernan instance, preserving all associated
metadata. This sink is intended to be used to avoid aggregation costs on
particularly sensitive hosts or for use by clients that want flexible 
ingestion. For instance, you can send a telemetry stream through the
native protocol that varies in its metadata tagging through time.

### Null

The null sink deallocates every metric it receives. This sink is most useful for
performance testing by cernan's developers. 

### Wavefront

The wavefront sink emits to a wavefront proxy, which eventually aggregates into
the [Wavefront](https://www.wavefront.com/) product. 

### Amazon Firehose

The firehose sink emits metrics
into [Amazon Firehose](https://aws.amazon.com/kinesis/firehose/), for archival or
indexing, depending on how Firehose itself has been configured.

### InfluxDB

The InfluxDB sink emits Telemetry into [InfluxDB](https://www.influxdata.com/),
a time-series database.

### Prometheus 

The prometheus sink aggregates Telemetry in local storage, exposing an HTTP
interface through which [Prometheus](https://prometheus.io/) is able to
periodically poll for alerting purposes. 

### ElasticSearch

The ElasticSearch sink collects LogLines in local storage, flushing them to
the configured ElasticSearch cluster every flush interval. 
