# EncodableAction

An `Action` which can be encoded.

``` swift
public protocol EncodableAction: Action, Encodable 
```

## Inheritance

[`Action`](./Action), `Encodable`

## Default Implementations

### `encode(with:)`

``` swift
func encode(with encoder: JSONEncoder) -> Data? 
```

## Requirements

### encode(with:​)

To enable encoding of the `Action` this helper function is needed.

``` swift
func encode(with encoder: JSONEncoder) -> Data?
```

`JSONEncoder` can't encode an `Encodable` type unless it has the specific type.
By using an `extension` of the `Action` we have this specific type and can encode it.
