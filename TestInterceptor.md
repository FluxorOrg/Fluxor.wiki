# TestInterceptor

``` swift
public class TestInterceptor<State>: Interceptor
```

A `Interceptor` to use in unit tests, to assert specific `Action`s are dispatched.

## Inheritance

[`Interceptor`](Interceptor)

## Initializers

### `init()`

``` swift
public init()
```

## Properties

### `dispatchedActionsAndStates`

``` swift
var dispatchedActionsAndStates: [Storage]
```

## Methods

### `actionDispatched(action:oldState:newState:)`

``` swift
public func actionDispatched(action: Action, oldState: State, newState: State)
```
