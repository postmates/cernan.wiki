Sources are the methods by which cernan ingests telemetry and log lines into
itself. This page covers the available sources and how their semantics map into
cernan's internal [data model](Data-Model).

Sources are of two categories: "stable" and "experimental". It is expected that
a "stable" source will be fit for purpose where an "experimental" source is
still being tested in production-like conditions or waiting for community
review.

## Stable

  * [Files](SourcesFiles)
  * [Graphite](SourcesGraphite)
  * [Internal](SourcesInternal)
  * [Native](SourcesNative)
  * [Statsd](SourcesStatsd)

## Experimental
  * [Avro](SourcesAvro) (SINCE 0.8.7)