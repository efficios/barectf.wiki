A **CTF variant type**, i.e. a tagged union of CTF types.

See also: [[Type object]].


## Properties

| Property | Type | Description | Required? | Default value |
|---|---|---|---|---|
| `class` | String | Set to `var` or `variant` | Required | N/A |
| `tag` | String | Variant type's tag | Required | N/A |
| `types` | Associative array of strings to [[type objects|Type object]] or strings (alias names) | Possible types | Required | N/A |

The `tag` property's value refers to a previous structure field.
The value may be prefixed with one of the following strings to indicate
an absolute lookup within a previous (or current) dynamic scope:

  * `trace.packet.header.`: trace packet header
  * `stream.packet.context.`: stream packet context
  * `stream.event.header.`: stream event header
  * `stream.event.context.`: stream event context
  * `event.context.`: event context
  * `event.payload.`: event payload

The pointed field must have an enumeration type. Each type name in the
`types` property must have its equivalent member's label in this
enumeration type. This is how a variant's type is selected using the
value of its tag.

## Example

```yaml
class: variant
tag: my_choice
types:
  a:
    class: string
  b: int32
  c:
    class: float
    size:
      align: 32
      exp: 8
      mant: 24
```