Filters allow for in-flight manipulation and creation of both telemetry and log
lines. This page does not cover how to insert filters into forward
sequences. That is covered in the configuration sub-section
on [forwards](Configuration#forwards). Configuring filters are
covered [on the same page](Configuring#filters). Instead, the page covers the
API available to filter writers.

## API 

Filters are currently programmed in Lua. The API is split between manipulation
of telemetry and log lines. For historical reasons--to be resolved with
postmates/cernan#184--the functions that manipulate telemetry are named
`metric_*`. Those that manipulate log lines are named `log_*`.

Every filter script must have three basic functions. This is the most minimal script: 

```lua
function process_metric(pyld)
end

function process_log(pyld)
end

function tick(pyld)
end
```

Each function is passed an opaque `payload` structure. This structure, in
effect, is two arrays of log lines and telemetry structures. Each array can be
independently indexed. The filters API indexes from one. The `process_metric`
and `process_log` functions are called when a telemetry or log line structure is
available for the filter. `tick` is called once every `flush-interval`. See
the [configuration page](Configuration#Flush-Interval) in this wiki for more
information.

You can find example scripts
in
[`examples/scripts/`](https://github.com/postmates/cernan/tree/master/examples/scripts) in
the root of this project.

The functions available for manipulation and querying follow.

### `log_remove_tag`

This function removes a tag--if it exists--from the referenced log line
structure. In the following function we remove the tag with key "bizz" from the
log line at index 1 in the payload:

```lua
function process_log(pyld)
   payload.log_remove_tag(pyld, 1, "bizz")
end
```

The old value will be returned if it existed, else nil. 

### `log_set_tag`

This function adds a tag to the referenced log line structure. In the following
function we insert the key/value pair "bizz"/"bazz" into the log line at index 1
in the payload:

```lua
function process_log(pyld)
   payload.log_set_tag(pyld, 1, "bizz", "bazz")
end
```

The old value will be returned if it existed, else nil. 

### `log_tag_value`

This function returns the value of a tag in the referenced log line
structure. In the following function we query for the value of key "bizz".

```lua
function process_log(pyld)
   payload.log_tag_value(pyld, 1, "bizz")
end
```

The value will be returned if it exists, else nil. 

### `metric_name`

This function returns the name of the referenced telemetry structure. It always
returns a string.

```lua
function process_metric(pyld)
   print(payload.metric_name(pyld, 1))
end
```

### `metric_query`

This function performs a percentile query against the stored samples of the
telemetry structure.  A number is returned if there are values in the telemetry,
else nil.

```lua
function process_metric(pyld)
   print(payload.metric_query(pyld, 0.999, 1))
end
```

### `metric_remove_tag`

This function removes a tag--if it exists--from the referenced telemetry
structure. In the following function we remove the tag with key "bizz" from the
telemetry at index 1 in the payload:

```lua
function process_metric(pyld)
   payload.metric_remove_tag(pyld, 1, "bizz")
end
```

The old value will be returned if it existed, else nil. 

### `metric_set_tag`

This function adds a tag to the referenced telemetry structure. In the following
function we insert the key/value pair "bizz"/"bazz" into the log line at index 1
in the payload:

```lua
function process_metric(pyld)
   payload.metric_set_tag(pyld, 1, "bizz", "bazz")
end
```

The old value will be returned if it existed, else nil. 

### `metric_tag_value`

This function returns the value of a tag in the referenced telemetry
structure. In the following function we query for the value of key "bizz".

```lua
function process_metric(pyld)
   payload.metric_tag_value(pyld, 1, "bizz")
end
```

The value will be returned if it exists, else nil. 

### `metric_value`

This function performs a value query against the stored samples of the telemetry
structure, obeying its AggregationMethod. A number is returned if there are
values in the telemetry, else nil.

```lua
function process_metric(pyld)
   print(payload.metric_value(pyld, 1))
end
```

### `push_log`

This function appends a log line structure to the payload. This always succeeds
and there is no return value.

```lua
count_per_tick = 0

function process_metric(pyld)
   count_per_tick = count_per_tick + 1
end

function process_log(pyld)
   count_per_tick = count_per_tick + 1
end

function tick(pyld)
   payload.push_log(pyld, string.format("count_per_tick: %s", count_per_tick))
   count_per_tick = 0
end 
```

In the above we count the number of telemetry and log lines that come through
this filter and periodically write a log line describing how many have come
through.

### `push_metric`

This function appends a telemetry structure to the payload. This always succeeds
and there is no return value.

```lua
count_per_tick = 0

function process_metric(pyld)
   count_per_tick = count_per_tick + 1
end

function process_log(pyld)
   count_per_tick = count_per_tick + 1
end

function tick(pyld)
   payload.push_metric(pyld, "count_per_tick", count_per_tick)
   count_per_tick = 0
end 
```

In the above we count the number of telemetry and log lines that come through
this filter and periodically write a log line describing how many have come
through.

### `set_metric_name`

This function sets the name of the referenced telemetry structure. It always
succeeds.

```lua
function process_metric(pyld)
   print(payload.set_metric_name(pyld, 1, "new_metric_name"))
end
```
