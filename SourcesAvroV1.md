## Header Contents

```
| version - 4 bytes   |   control - 4 bytes  |
|               id - 8 bytes                 |
|           order_by - 8 bytes               |
```

where:
 * `version` :: version of the payload.  1 in this case.
 * `control` :: flags governing how the avro_blob is to be published.  See [Control Flags](#control-flags).

 * `id` :: client assigned id for the payload.  Sent in reply on
           successful publication when the control field indicates
           a sync publish.
 * `order_by` :: value used by some sinks to order payloads within upstream buckets.

### Control Flags
 * `SYNC` :: 0x00000001 - when specified the avro source will ACK publication into Cernan's internal queues by sending the payload's corresponding `id` back to the client.