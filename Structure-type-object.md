A **CTF structure type**, i.e. a list of fields, each field
having a name and a CTF type.

See also: [[Type object]].


## Properties

| Property | Type | Description | Required? | Default value |
|---|---|---|---|---|
| `class` | String | Set to `struct` or `structure` | Required | N/A |
| `min-align` | Integer (positive) | Minimum alignment (bits) (power of two) | Optional | 1 |
| `fields` | Associative array of field names (string) to [[type objects|Type object]] or strings (alias names) | Structure type's fields | Optional | `{}` |

All the properties which have a default value can also be set to
`null` to force this default value. This is especially useful when
also using [[type inheritance|Type object#type-inheritance]] or
when [[including external YAML files|Including external YAML files]].

The order of the entries in the `fields` property is important; it is in
this order that the fields are serialized in binary streams.

## Example

```yaml
class: struct
min-align: 32
fields:
  msg_id: uint8
  src:
    class: string
  dst:
    class: string
```