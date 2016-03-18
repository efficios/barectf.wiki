A **CTF floating point number type**.

See also: [[Type object]].


## Properties

| Property | Type | Description | Required? | Default value |
|---|---|---|---|---|
| `class` | String | Set to `flt`, `float`, or `floating-point` | Required | N/A |
| `size` | [Floating point number type size object](#floating-point-number-type-size-object) | Size parameters | Required | N/A |
| `align` | Integer (positive) | Alignment (bits) (power of two) | Optional | 8 |
| `byte-order` | String | Byte order, amongst: <ul><li>`le`: little-endian</li><li>`be`: big-endian</li></ul> | Optional | Byte order defined in the [[trace object|Trace object]] |

All the properties which have a default value can also be set to
`null` to force this default value. This is especially useful when
also using [[type inheritance|Type object#type-inheritance]] or
when [[including external YAML files|Including external YAML files]].

## Example

```yaml
class: float
size:
  exp: 11
  mant: 53
align: 64
byte-order: be
```

## Generated C type

  * 8-bit exponent, 24-bit mantissa, 32-bit alignment: `float`
  * 11-bit exponent, 53-bit mantissa, 64-bit alignment: `double`
  * Every other combination: `uint64_t`


## Floating point number type size object

The CTF floating point number type is encoded, in a binary stream,
following [IEEE 754-2008](https://en.wikipedia.org/wiki/IEEE_floating_point)'s
interchange format. The required parameters are the exponent and
significand sizes, in bits. In CTF, the _mantissa_ size includes the
sign bit, whereas IEEE 754-2008's significand size does not include it.

### Properties

| Property | Type | Description | Required? | Default value |
|---|---|---|---|---|
| `exp` | Integer (positive) | Exponent size (bits) | Required | N/A |
| `mant` | Integer (positive) | Mantissa size (significand size + 1) (bits) | Required | N/A |

As per IEEE 754-2008, the sum of the `exp` and `mant` properties must be a
multiple of 32.

The sum of the `exp` and `mant` properties must be lesser than or equal to 64.

### Example

```yaml
exp: 8
mant: 24
```