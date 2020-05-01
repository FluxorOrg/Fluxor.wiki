# Reducer

``` swift
public struct Reducer<State>
```

A type which takes a `State` and `Action` returns a new `State`.

## Initializers

### `init(reduce:)`

Creates a `Reducer` from a `reduce` function.
The `reduce` function is a pure function which takes the current `State` and an `Action` and returns a new `State`.

``` swift
public init(reduce: @escaping (_ state: inout State, _ action: Action) -> Void)
```

#### Parameters

  - reduce: The `reduce` function to create a `Reducer` from
  - state: The `State` to mutate
  - action: The `Action` dispatched

### `init(_:)`

Creates a `Reducer` from a list of `ReduceOn`s.

``` swift
public init(_ reduceOns: ReduceOn<State>)
```

#### Parameters

  - reduceOns: The `ReduceOn`s which the created `Reducer` should contain

## Properties

### `reduce`

``` swift
let reduce: (inout State, Action) -> Void
```
