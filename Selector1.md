# Selector1

A `Selector` created from a `Selector`s and a `projector` function.

``` swift
public class Selector1<State, S1, Value>: Selector<State, Value> where
    S1: SelectorProtocol, S1.State == State 
```

## Inheritance

`Selector<State, Value>`

## Initializers

### `init(_:_:)`

Creates a `Selector` from a `Selector` and a `projector` function.

``` swift
public init(_ selector1: S1, _ projector: @escaping (S1.Value) -> Value) 
```

#### Parameters

  - selector1: The first `Selector`
  - projector: The closure to pass the value from the `Selector` to

### `init(_:keyPath:)`

Creates a `Selector` from a `Selector` and a `projector` function.

``` swift
public convenience init(_ selector1: S1, keyPath: KeyPath<S1.Value, Value>) 
```

#### Parameters

  - selector1: The first `Selector`
  - projector: The closure to pass the value from the `Selector` to

## Properties

### `projector`

A pure function which takes the `Value` from the other `Selector` and returns a new `Value`.

``` swift
public let projector: (S1.Value) -> Value
```
