# ValueBinding

An `ValueBinding` can be used as a two-way connection between a slice of the `Store` and a `View`.
The `current` property will always hold the current `Value` in the `State` and when
one of the `update` functions are called, an `Action` is dispatched on the `Store`.

``` swift
public class ValueBinding<Value, UpdateValue>
```

## Initializers

### `init(store:selector:actionTemplate:)`

Initializes the `ValueBinding` with a `Selector`, a closure returning an `ActionTemplate`
and the `Store` from where to select and dispatch `Action`s.

``` swift
public init<State: Encodable, Environment>(store: Store<State, Environment>, selector: Fluxor.Selector<State, Value>, actionTemplate: @escaping (Value) -> ActionTemplate<UpdateValue>)
```

#### Parameters

  - store: - store: The `Store` to select from and dispatch `Action`s
  - selector: - selector: The `Selector`s to use for selecting
  - actionTemplateForValue: - actionTemplateForValue: A closure used to decide which`ActionTemplate` to use for dispatching an `Action` when the value changes

### `init(store:selector:actionTemplate:)`

Initializes the `ValueBinding` with a `Selector`, a closure returning an `ActionTemplate`
and the `Store` from where to select and dispatch `Action`s.

``` swift
public convenience init<State: Encodable, Environment>(store: Store<State, Environment>, selector: Fluxor.Selector<State, Value>, actionTemplate: ActionTemplate<UpdateValue>)
```

#### Parameters

  - store: - store: The `Store` to select from and dispatch `Action`s
  - selector: - selector: The `Selector`s to use for selecting
  - actionTemplate: - actionTemplate: The `ActionTemplate` to use for dispatching an `Action` when the value changes

## Properties

### `current`

The current value. This will change everytime the `State` in the `Store` changes

``` swift
var current: Value
```

### `storeDispatch`

``` swift
let storeDispatch: (Action) -> Void
```

### `storeSelectCurrent`

``` swift
let storeSelectCurrent: () -> Value
```

### `actionTemplateForValue`

``` swift
let actionTemplateForValue: (Value) -> ActionTemplate<UpdateValue>
```

## Methods

### `update(value:with:)`

``` swift
private func update(value: Value, with actionCreator: (ActionTemplate<UpdateValue>) -> Action)
```
