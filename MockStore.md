# MockStore

A `MockStore` is intended to be used in unit tests where you want to observe
which `Action`s are dispatched and manipulate the `State` and `Selector`s.

``` swift
public class MockStore<State: Encodable, Environment>: Store<State, Environment>
```

## Inheritance

`Store<State, Environment>`

## Initializers

### `init(initialState:environment:reducers:)`

Initializes the `MockStore` with an initial `State`.

``` swift
public override init(initialState: State, environment: Environment, reducers: [Reducer<State>] = [])
```

#### Parameters

  - initialState: - initialState: The initial `State` for the `Store`
  - reducers: - reducers: The `Reducer`s to register
  - effects: - effects: The `Effect`s to register

## Properties

### `stateChanges`

All the `Action`s and state changes that has happened.

``` swift
var stateChanges: [(action: Action, oldState: State, newState: State)]
```

### `setState`

``` swift
let setState
```

### `overridenSelectorValues`

``` swift
var overridenSelectorValues
```

### `testInterceptor`

``` swift
let testInterceptor
```

## Methods

### `setState(newState:)`

Sets a new `State` on the `Store`.

``` swift
public func setState(newState: State)
```

#### Parameters

  - newState: - newState: The new `State` to set on the `Store`

### `overrideSelector(_:value:)`

Overrides the `Selector` with a 'default' value.

``` swift
public func overrideSelector<Value>(_ selector: Selector<State, Value>, value: Value)
```

When a `Selector` is overriden it will always give the same value when used to select from this `MockStore`.

#### Parameters

  - selector: - selector: The `Selector` to override
  - value: - value: The value the `Selector` should give when selecting

### `resetOverriddenSelectors()`

Resets all overridden `Selector`s on this `MockStore`.

``` swift
public func resetOverriddenSelectors()
```

### `select(_:)`

``` swift
public override func select<Value>(_ selector: Selector<State, Value>) -> AnyPublisher<Value, Never>
```

### `selectCurrent(_:)`

``` swift
public override func selectCurrent<Value>(_ selector: Selector<State, Value>) -> Value
```
