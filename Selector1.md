# Selector1

``` swift
public class Selector1<State, S1, Value>: Selector<State, Value> where S1: SelectorProtocol, S1.State == State
```

## Inheritance

`Selector<State, Value>`

## Initializers

### `init(_:_:)`

Creates a `Selector` from a `Selector`and a `projector` function.

``` swift
public init(_ selector1: S1, _ projector: @escaping (S1.Value) -> Value)
```

#### Parameters

  - selector1: - selector1: The first `Selector`
  - projector: - projector: The closure to pass the value from the `Selector` to

## Properties

### `projector`

``` swift
let projector: (S1.Value) -> Value
```
