# Selector3

A `Selector` created from three `Selector`s and a `projector` function.

``` swift
public class Selector3<State, S1, S2, S3, Value>:​ Selector<State, Value> where S1:​ SelectorProtocol, S1.State == State, S2:​ SelectorProtocol, S2.State == State, S3:​ SelectorProtocol, S3.State == State
```

## Inheritance

`Selector<State, Value>`

## Initializers

### `init(_:​_:​_:​_:​)`

Creates a `Selector` from three `Selector`s and a `projector` function.

``` swift
public init(_ selector1:​ S1, _ selector2:​ S2, _ selector3:​ S3, _ projector:​ @escaping (S1.Value, S2.Value, S3.Value) -> Value)
```

#### Parameters

  - selector1:​ - selector1:​ The first `Selector`
  - selector2:​ - selector2:​ The second `Selector`
  - selector3:​ - selector3:​ The third `Selector`
  - projector:​ - projector:​ The closure to pass the values from the `Selectors` to

## Properties

### `projector`

A pure function which takes the `Value`s from the other `Selector`s and returns a new `Value`.

``` swift
let projector:​ (S1.Value, S2.Value, S3.Value) -> Value
```
