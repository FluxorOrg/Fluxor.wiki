# TestInterceptor

A `Interceptor` to use in unit tests, to assert specific `Action`s are dispatched.

``` swift
public class TestInterceptor<State>: Interceptor
```

## Inheritance

[`Interceptor`](Interceptor)

## Initializers

### `init()`

``` swift
public init()
```

## Properties

### `dispatchedActionsAndStates`

A list of `Actions` and `State`s intercepted.

``` swift
var dispatchedActionsAndStates: [(action: Action, oldState: State, newState: State)]
```

## Methods

### `actionDispatched(action:oldState:newState:)`

``` swift
public func actionDispatched(action: Action, oldState: State, newState: State)
```
