# ReduceOn

A part of a `Reducer` which only gets triggered on certain `Action`s or `ActionTemplate`s.

``` swift
public struct ReduceOn<State>
```

## Initializers

### `init(_:​reduce:​)`

Creates a `ReduceOn` which only runs `reduce` with actions of the type specificed in `actionType`.

``` swift
public init<A:​ Action>(_ actionType:​ A.Type, reduce:​ @escaping (_ state:​ inout State, _ action:​ A) -> Void)
```

#### Parameters

  - actionType:​ - actionType:​ The type of `Action` to filter on
  - reduce:​ - reduce:​ A pure function which takes a `State` and an `Action` and returns a new `State`.
  - state:​ - state:​ The `State` to mutate
  - action:​ - action:​ The `Action` dispatched

### `init(_:​reduce:​)`

Creates a `ReduceOn` which only runs `reduce` with actions created from the specificed `ActionTemplate`s.

``` swift
public init<Payload>(_ actionTemplates:​ ActionTemplate<Payload>, reduce:​ @escaping (_ state:​ inout State, _ action:​ AnonymousAction<Payload>) -> Void)
```

#### Parameters

  - actionTemplates:​ - actionTemplates:​ The `ActionTemplate`s to filter on
  - reduce:​ - reduce:​ A pure function which takes a `State` and an `Action` and returns a new `State`.
  - state:​ - state:​ The `State` to mutate
  - action:​ - action:​ The `Action` dispatched

## Properties

### `reduce`

A pure function which takes the a `State` and an `Action` and returns a new `State`.

``` swift
let reduce:​ (inout State, Action) -> Void
```
