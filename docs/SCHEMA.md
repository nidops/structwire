# YAML schema

Use a catalog when project configuration needs to reference codecs by name.

```yaml
version: 1
codecs:
  status:
    description: Example status payload
    size: 4
    fields:
      - name: mode
        type: enum
        values: {0: idle, 1: active}
      - name: voltage
        type: uint16_le
        offset: 2
        scale: 0.001
        unit: V
```

`version` defaults to `1`; other versions are rejected. `codecs` must be a non-empty
mapping. Load it with `catalog_from_yaml(path)` or `catalog_from_mapping(mapping)`.
Single-layout loaders accept a layout mapping directly, without `version` or
`codecs`. YAML loaders accept a file path, not YAML text. A single layout is
validated for overlaps and total size when compiled; catalog loading compiles
every layout immediately. See the [Python API](API.md).

## YAML merges

Use `<<` to inherit keys from a mapping. To merge several mappings, list them
under one `<<` key, as in `<<: [*base, *defaults]`. For each inherited key,
the first mapping in the list that defines it supplies the value. A key written
directly in the receiving mapping overrides that value. A quoted `"<<"` is an
ordinary string key.

Each explicit key, including `<<`, may appear only once per mapping. This rule
also applies to anchored mappings. A mapping that merges itself, directly or
through another mapping, raises `SchemaError`. The loader uses safe YAML
constructors and raises `SchemaError` for malformed YAML.

## Layout keys

- `name`: optional; in a catalog it must match the catalog key
- `description`: human-readable metadata
- `size`: optional non-negative payload size in bytes, including gaps/trailing bytes;
  cannot truncate a field. With a `rest` field it may only equal that field's offset
- `fields`: required ordered list of field definitions; may be empty

Encoding fills unused bytes with zero; decoding does not preserve their values.

## Field keys

- `name`: unique field name
- `type` or `kind`: primitive encoding
- `offset`: optional byte offset
- `length`: positive byte count for ASCII/bytes/BCD or enum/flags/bool storage;
  for integer/float kinds it may only repeat the kind's fixed width. ASCII and
  bytes also accept `rest`; see [Trailing rest field](#trailing-rest-field)
- `bitmask` / `mask`, `bitshift` / `shift`: shared-byte sub-fields
- `scale`, `bias`: numeric conversion using `value = raw * scale + bias`
- `values`: enum raw-value to label mapping; non-empty only for enums
- `bits`: named flag masks; non-empty only for flags
- `byteorder`: `big` (default) or `little` for enum/flags/bool storage and MAC addresses;
  integer/float byte order is determined by the kind; BCD/ASCII/bytes retain wire order
- `unit`: display/documentation metadata only
- `description`: display/documentation metadata only

Numeric `bias` also accepts the alias `physical_offset`. If both
spellings of an alias are supplied, their values must agree. Unknown catalog,
layout and field keys are rejected.

A valid `byteorder` is accepted on every kind. Integer/float
kind names take precedence even when the supplied order disagrees (including a
little-endian kind with the default `big`). BCD, ASCII and bytes ignore it and
retain wire order. `describe()` reports the kind-defined order for integers and
floats, and the supplied order for other kinds. Use `byteorder` only for
enum/flags/bool storage and MAC addresses in new schemas.

## Types and defaults

| Type | Width |
|---|---|
| `u8`, `i8`; `u16be`/`u16le` through `u64be`/`u64le` and signed equivalents | Declared by type; 24-bit integers are also supported |
| `f32be`, `f32le`, `f64be`, `f64le` | 4 or 8 bytes |
| `ascii`, `bytes` | Required `length`, or `rest` for all remaining bytes |
| `bcd` | `length`, default 1 byte |
| `mac` | 6 bytes |
| `enum`, `flags`, `bool` | `length`, default 1 byte; maximum 8 |

Omitted offsets place fields after the furthest occupied byte. `scale` defaults to
`1.0`, `bias` to `0.0`, and `shift` to `0`. Enums require `values`; flags require `bits`.
A nonzero shift requires a mask. After shifting, the mask must consist of
contiguous low bits, for example `mask: 0xF0` with `shift: 4`. Signed integer
sub-fields use the sign bit of that logical width, so an `i8` with `mask: 0x0F`
represents -8 through 7.
Masks apply only to integer, enum, flags and bool fields. They must be positive,
fit the field's storage width and have no set bits below the shift.

Integer schema values accept integers or strings with Python base prefixes,
such as `"0x10"`. Booleans and fractional values are rejected. Python constructors
require actual integers for these parameters. Names, descriptions, units and enum
labels must be strings; field, flag and catalog names must be non-empty and must
not have surrounding whitespace. Named layouts obey the same whitespace rule. Enum
labels must be unique. Enum keys must also be unique after conversion to integers.
For example, `1` and `"0x1"` both represent the integer 1. Quote YAML labels such as
`"on"`, `"off"`, `"yes"` and `"no"`: PyYAML otherwise resolves these as booleans.
YAML retains safe PyYAML scalar typing, except ambiguous leading-zero integers
such as `010` and sexagesimal integers such as `1:20` are rejected. Use `10` for
decimal ten or quoted `"0o10"` for octal eight; quoted base-prefixed strings are
parsed by the schema integer loader. Quoting a label preserves it as text.

### Kind aliases

`uint8`/`int8` map to `u8`/`i8`. For widths 16, 24, 32 and 64,
`uint<width>_be`/`uint<width>_le` and `int<width>_be`/`int<width>_le` map to their
short names. `float32_be`, `float32_le`, `float64_be` and `float64_le` map to
`f32be`, `f32le`, `f64be` and `f64le`. `raw` means `bytes`; `mac_address` means
`mac`. Kinds ignore surrounding whitespace and letter case, and hyphens are
normalized to underscores.

### Decoded and encoded values

| Kind | Decoded value / accepted encoding input |
|---|---|
| Integer, BCD | Raw integer when unscaled; scaled numeric value otherwise. Encoding requires an integral raw count within range. |
| Float | Python float; encoding accepts numbers and rounds to the storage precision. |
| ASCII | Fixed-length fields strip trailing NUL padding on decode and add NUL padding on encode. `rest` fields preserve all ASCII bytes, including trailing NULs; they add no padding. |
| Bytes | `bytes`; encoding accepts bytes-convertible values of exactly `length`, except integer lengths. A `rest` field accepts any length, including zero. |
| MAC | Uppercase colon-separated string; encoding accepts six two-digit ASCII hexadecimal octets with a consistent colon or hyphen separator, or six bytes. `little` reverses wire storage. |
| Enum | Declared string label, or raw integer for unknown values; encoding accepts labels or raw integers. |
| Flags | Mapping of declared names to booleans; encoding accepts such a mapping with booleans/0/1, or a raw integer bitset. |
| Bool | `False` for zero, `True` for any nonzero logical value; encoding accepts booleans or integer 0/1. |

BCD stores two decimal digits per byte, most significant digits first, without
signs or decimal-point nibbles. Invalid nibbles raise `DecodeError`. `scale` and
`bias` are valid only for integer, float and BCD fields. Flags use any-set-bit
semantics for disjoint composite masks; mapping encoding can therefore canonicalize
them. Masks within one flags field must not overlap. Raw enum/flags counts and
numeric fields reject booleans; bool fields and individual flag states accept them.

Scale and bias must be finite, and scale must be nonzero. Integer encoding rejects
nonfinite and fractional raw values instead of truncating them. YAML/Python mapping
coefficients retain their integer or float type: `scale: 2` can use exact integer
arithmetic, while `scale: 2.0` uses floating-point arithmetic. See the
[numeric contract](COMPATIBILITY.md#numeric-conversion) for neutral coefficients.
Exact integer inverse scaling rejects any remainder; floating-point inverse scaling
allows a small absolute tolerance. Half-count values are always
rejected. Scaled integer decoding verifies that inverse conversion recovers the
original raw count and raises `DecodeError` if precision is lost.
See [COMPATIBILITY.md](COMPATIBILITY.md) for canonical encoding and precision limits.

## Shared bits

Masks apply to the numeric value of a field's byte span. Layout compilation rejects
overlapping fields unless their masks are disjoint:

```python
from structwire import Field, Layout

status = Layout(
    Field("upper_nibble", "u8", mask=0xF0, shift=4),
    Field("lower_nibble", "u8", offset=0, mask=0x0F),
).compile()

assert status.decode(b"\x53") == {"upper_nibble": 5, "lower_nibble": 3}
assert status.encode({"upper_nibble": 5, "lower_nibble": 3}) == b"\x53"
```

Routing keys belong in project configuration, outside this schema.

## Trailing rest field

`length: rest` makes an ASCII or bytes field take every byte after its offset.
Use it for a fixed header followed by a payload of any length:

```python
from structwire import Field, Layout

record = Layout(
    Field("tag", "u8"),
    Field("sequence", "u16be"),
    Field("data", "bytes", length="rest"),
).compile()

assert record.variable
assert record.size == 3
assert record.decode(bytes.fromhex("05 01 02 41 42")) == {
    "tag": 0x05,
    "sequence": 0x0102,
    "data": b"AB",
}
empty = {"tag": 0x05, "sequence": 0x0102, "data": b""}
assert record.encode(empty) == bytes.fromhex("05 01 02")
```

Rules:

- A layout may contain at most one `rest` field.
- Every other field must end at or before the `rest` field's offset. A field may
  still be declared after it when an explicit offset places it earlier.
- The `rest` field may be empty. `codec.size` is the minimum payload size, and
  decoding a shorter payload raises `DecodeError`.
- `strict` has no effect, because the `rest` field takes all trailing bytes.
- `size` may be omitted or equal to the `rest` field's offset; any other value
  raises `SchemaError`.

Lengths that depend on another field, and variable fields in the middle of a
payload, are not supported.

## Trusted schemas and resource limits

Schemas are trusted application configuration. Safe YAML constructors prevent
Python object construction; they do not make arbitrary YAML or schemas safe to
load from an untrusted source. Applications must bound schema file size, nesting,
field/table counts, widths, offsets and total layout size before loading or
compiling untrusted definitions.

Compilation uses O(F) auxiliary space and O(F log F) time for F fields, independent
of byte gaps and field widths: full-width writers use intervals and masked writers
claim at most eight bytes each. Integer storage for supplied offsets, widths and
table values still depends on their bit lengths. Field validation does not build
integers proportional to a declared byte width.

Large layouts can compile without being practical to encode or decode. Encoding
allocates the entire payload (including gaps) and returns a copy as `bytes`;
decoding copies mutable buffers and creates field values. Payload work and memory
therefore grow with the actual data size. BCD conversions also use Python's
integer/string conversion limits. StructWire imposes no application-specific
maximum layout size and does not turn resource exhaustion into `SchemaError`.
