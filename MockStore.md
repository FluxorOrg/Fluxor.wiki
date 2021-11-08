# MockStore

A `MockStore` is intended to be used in unit tests where you want to observe
which `Action`s are dispatched and manipulate the `State` and `Selector`s.

``` swift
public class MockStore<State, Environment>: Store<State, Environment> 
```

## Inheritance

`Store<State, Environment>`

## Initializers

### `init(initialState:environment:reducers:)`

Initializes the `MockStore` with an initial `State`.

``` swift
override public init(initialState: State, environment: Environment, reducers: [Reducer<State>] = []) 
```

#### Parameters

  - initialState: The initial `State` for the `Store`
  - reducers: The `Reducer`s to register
  - effects: The `Effect`s to register

## Properties

### `stateChanges`

All the `Action`s and state changes that has happened.

``` swift
public var stateChanges: [(action: Action, oldState: State, newState: State)] 
```

### `dispatchedActions`

All the `Action`s that has been dispatched.

``` swift
public var dispatchedActions: [Action] 
```

## Methods

### `setState(newState:)`

Sets a new `State` on the `Store`.

``` swift
public func setState(newState: State) 
```

#### Parameters

  - newState: The new `State` to set on the `Store`

### `overrideSelector(_:value:)`

Overrides the `Selector` with a 'default' value.

``` swift
public func overrideSelector<Value>(_ selector: Fluxor.Selector<State, Value>, value: Value) 
```

When a `Selector` is overriden it will always give the same value when used to select from this `MockStore`.

#### Parameters

  - selector: The `Selector` to override
  - value: The value the `Selector` should give when selecting

### `resetOverriddenSelectors()`

Resets all overridden `Selector`s on this `MockStore`.

``` swift
public func resetOverriddenSelectors() 
```

### `select(_:)`

``` swift
override public func select<Value>(_ selector: Fluxor.Selector<State, Value>) -> AnyPublisher<Value, Never> 
```

### `selectCurrent(_:)`

``` swift
override public func selectCurrent<Value>(_ selector: Fluxor.Selector<State, Value>) -> Value 
```
