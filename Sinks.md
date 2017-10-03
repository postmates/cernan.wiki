Sinks are the methods by which metrics egress cernan. Sinks are of two
categories: "stable" and "experimental". It is expected that a "stable" sink
will be fit for purpose where an "experimental" sink is still being tested in
production-like conditions or waiting for community review.

## Stable

  * [Console](SinksConsole)
  * [Firehose](SinksFirehose)
  * [Native](SinksNative)
  * [Null](SinksNull)
  * [Wavefront](SinksWavefront)
  * [InfluxDB](SinksInfluxdb)
  * [Prometheus](SinksPrometheus)
  * [ElasticSearch](SinksElasticSearch)

## Experimental

## Stable

### Prometheus

The prometheus sink aggregates Telemetry in local storage, exposing an HTTP
interface through which [Prometheus](https://prometheus.io/) is able to
periodically poll for alerting purposes.

### ElasticSearch

The ElasticSearch sink collects LogLines in local storage, flushing them to
the configured ElasticSearch cluster every flush interval.
