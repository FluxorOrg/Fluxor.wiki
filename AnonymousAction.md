# AnonymousAction

An `Action` created from an `ActionTemplate`.

``` swift
public struct AnonymousAction<Payload>: IdentifiableAction 
```

## Inheritance

[`EncodableAction`](./EncodableAction), `Equatable`, [`IdentifiableAction`](./IdentifiableAction)

## Properties

### `id`

The identifier for the `AnonymousAction`

``` swift
public let id: String
```

### `payload`

The `Payload` for the `AnonymousAction`

``` swift
public let payload: Payload
```

## Methods

### `wasCreated(from:)`

Check if the `AnonymousAction` was created from a given `ActionTemplate`.

``` swift
public func wasCreated(from actionTemplate: ActionTemplate<Payload>) -> Bool 
```

#### Parameters

  - actionTemplate: The `ActionTemplate` to check

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws 
```

## Operators

### `==`

``` swift
public static func == (lhs: Self, rhs: Self) -> Bool 
```
