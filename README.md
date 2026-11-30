# protobuf

Protocol Buffers for [Zell](https://github.com/zell-lang/zell): the wire
format and `Encode`/`Decode` of structs through compile-time reflection —
each message type turns into straight-line code for its type, with no
run-time field lookup.

```sh
zell add github.com/zell-lang/protobuf@^1.0
```

```zell
import protobuf

struct Person {
    @Proto(1) Name string
    @Proto(2) Age  int32
    @Proto(3) Tags []string
}

var b = protobuf.Encode(Person{Name: "ann", Age: 34, Tags: ["ops"]})
var p = await protobuf.Decode<Person>(b)?
```

## Mapping

The wire shape follows from the Zell type, like a proto3 generator maps it:

| Zell | protobuf | wire |
|---|---|---|
| `int`, `int32`, `int64` | int32/int64 | varint (negative: 10 bytes) |
| `uint`, `uint32`, `uint64` | uint32/uint64 | varint |
| `float32` | float | fixed 4 bytes |
| `float` | double | fixed 8 bytes |
| `bool` | bool | varint 0/1 |
| `string` | string | length-delimited |
| `struct` | message | length-delimited |
| enum | enum | varint (encode only, see below) |
| `[]T` | repeated T | one tag per element |
| `map[K]V` | map entry {1: key, 2: value} | repeated message |

`@Proto(n, type, always)` numbers the fields and overrides the wire type:

```
@Proto(1)                   int32 a = 1;
@Proto(2, type: "sint64")   sint64 b = 2;   zigzag
@Proto(3, type: "fixed64")  fixed64 c = 3;
@Proto(4, type: "bytes")    bytes d = 4;    a []byte field
@Proto(5, always: true)     optional int32 e = 5;   written at 0 too
```

- Zero values are not written (proto3); a nested message with an empty body
  is not either unless `always`.
- Packed repeated fields are accepted on decode (`zell-lang/grpc` clients
  interoperate with every encoder), produced unpacked, which is valid
  protobuf.
- Unknown fields are skipped; malformed input fails with a `protobuf: ...`
  error.
- `map` keys are any `Comparable` type, as in the language.
- Not yet: decoding enums (they raise a compile-time error), well-known
  types alive as `time.Time`/`time.Duration` (`Timestamp`, `Duration`),
  `oneof`, proto2 groups, run-time `Any`.

## Tests

`zell test` — golden bytes from the protobuf encoding spec (`08 96 01` for
int32 150, `12 07 74...` for "testing", sign-extended negatives, zigzag,
fixed, nested messages, maps, bytes, packed decode, unknown fields, errors)
and round trips.

## License

MIT
