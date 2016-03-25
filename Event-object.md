A **CTF event**.

Event objects are used in the `events` property of a
[[stream object|Stream object]].

## Properties

| Property | Type | Description | Required? | Default value |
|---|---|---|---|---|
| `log-level` | String (predefined log level name) or integer (zero or positive) | Log level of this event | Optional | No log level |
| `context-type` | [[Type object]] or string (alias name) | Type of event context (must be a [[structure type object|Structure type object]]) | Optional | No event context |
| `payload-type` | [[Type object]] or string (alias name) | Type of event payload (must be a [[structure type object|Structure type object]]) | Optional | No event payload |
| [[<code>$include</code>|Including external YAML files]] | String or array of strings | Include base properties from external YAML file(s) | Optional | `[]` |

All the properties which have a default value can also be set to
`null` to force this default value. This is especially useful when
[[including external YAML files|Including external YAML files]].

Available log level names, for a given event, are defined by the
`$log-levels` property of the [[metadata object|Metadata object]]
containing it.

Each field of the event context structure type (`context-type` property)
corresponds to one parameter
of the generated tracing function (prefixed with `ec_`).

Each field of the event payload structure type (`payload-type` property)
corresponds to one parameter
of the generated tracing function (prefixed with `ep_`).

Both the context and payload types are optional, but the event must contain
**at least one field** in one of the following types:

  * The event header type of its parent [[stream|Stream object]]
  * The event context type of its parent stream
  * Its context type
  * Its payload type

In other words, the event cannot be completely empty.

Each field name of the `context-type` and `payload-type` properties must be a
valid C identifier.


## Example

```yaml
log-level: error
context-type:
  class: struct
  fields:
    msg_id: uint16
payload-type:
  class: struct
  fields:
    src:
      type: string
    dst:
      type: string
    payload_sz: uint32
```
