# MockStore

A `Mockstore` is intended to be used in unit tests where you want to set a new `State` directly
or override the value coming out of `Selector`s.

``` swift
public class MockStore<State: Encodable>: Store<State>
```

## Inheritance

`Store<State>`

## Initializers

### `init(initialState:reducers:effects:)`

``` swift
public override init(initialState: State, reducers: [Reducer<State>] = [], effects: [Effects] = [])
```

## Properties

### `stateChanges`

``` swift
var stateChanges: [(action: Action, oldState: State, newState: State)]
```

### `setState`

``` swift
let setState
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

When a `Selector` is overriden it will always give the same value.

#### Parameters

  - selector: - selector: The `Selector` to override
  - value: - value: The value the `Selector` should give
