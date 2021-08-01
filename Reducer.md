# Reducer

A type which takes a `State` and `Action` returns a new `State`.

``` swift
public struct Reducer<State> 
```

## Initializers

### `init(id:reduce:)`

Creates a `Reducer` from a `reduce` function.

``` swift
public init(id: String = UUID().uuidString, reduce: @escaping (_ state: inout State, _ action: Action) -> Void) 
```

The `reduce` function is a pure function which takes the a `State` and an `Action` and returns a new `State`.

#### Parameters

  - reduce: The `reduce` function to create a `Reducer` from
  - state: The `State` to mutate
  - action: The `Action` dispatched

### `init(id:_:)`

Creates a `Reducer` from a list of `ReduceOn`s.

``` swift
public init(id: String = UUID().uuidString, _ reduceOns: ReduceOn<State>...) 
```

#### Parameters

  - reduceOns: The `ReduceOn`s which the created `Reducer` should contain

## Properties

### `id`

An unique identifier used when registering/unregistering the `Reducer` on the `Store`.

``` swift
public let id: String
```

### `reduce`

A pure function which takes the a `State` and an `Action` and returns a new `State`.

``` swift
public let reduce: (inout State, Action) -> Void
```
