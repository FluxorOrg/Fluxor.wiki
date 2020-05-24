# AnonymousAction

An `Action` with an identifier. Created from `ActionTemplate`s.

``` swift
public struct AnonymousAction<Payload>: IdentifiableAction
```

## Inheritance

`Encodable`, [`IdentifiableAction`](/IdentifiableAction)

## Properties

### `id`

The identifier for the `AnonymousAction`

``` swift
let id: String
```

### `payload`

The `Payload` for the `AnonymousAction`

``` swift
var payload: Payload
```

### `encodablePayload`

``` swift
var encodablePayload: [String: AnyCodable]?
```

## Methods

### `wasCreated(from:)`

Check if the `AnonymousAction` was created from a given `ActionTemplate`.

``` swift
public func wasCreated(from actionTemplate: ActionTemplate<Payload>) -> Bool
```

#### Parameters

  - actionTemplate: - actionTemplate: The `ActionTemplate` to check

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws
```
