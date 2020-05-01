# Action

An event happening in an application.

``` swift
public protocol Action: Encodable
```

`Action`s are dispatched on the `Store`.

## Inheritance

`Encodable`

## Requirements

## encode(with:)

To enable encoding of the `Action` this helper function is needed.

``` swift
func encode(with encoder: JSONEncoder) -> Data?
```

`JSONEncoder` can't encode an `Encodable` type unless it has the specific type.
By using an `extension` of the `Action` we have this specific type and can encode it.
