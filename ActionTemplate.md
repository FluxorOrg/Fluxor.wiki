# ActionTemplate

A template for creating `Action`s.

``` swift
public struct ActionTemplate<Payload> 
```

The template can have a `Payload`type which is used when creating an actual `Action` from the template.

## Initializers

### `init(id:payloadType:)`

Initializes an `ActionTemplate` with the given `payloadType`.

``` swift
public init(id: String, payloadType: Payload.Type) 
```

#### Parameters

  - id: The identifier for the `ActionTemplate`
  - payloadType: The type of the `Payload`

## Properties

### `id`

The identifier for the `ActionTemplate`

``` swift
public let id: String
```

### `payloadType`

The type of the `Payload`

``` swift
public let payloadType: Payload.Type
```

## Methods

### `createAction(payload:)`

Creates an `AnonymousAction` with the `ActionTemplate`s `id` and the given `payload`.

``` swift
public func createAction(payload: Payload) -> AnonymousAction<Payload> 
```

#### Parameters

  - payload: The payload to create the `AnonymousAction` with

### `callAsFunction(payload:)`

Creates an `AnonymousAction` with the `ActionTemplate`s `id` and the given `payload`.

``` swift
public func callAsFunction(payload: Payload) -> AnonymousAction<Payload> 
```

#### Parameters

  - payload: The payload to create the `AnonymousAction` with
