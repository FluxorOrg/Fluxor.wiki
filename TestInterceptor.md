# TestInterceptor

A `Interceptor` to use in unit tests, to assert specific `Action`s are dispatched.

``` swift
public class TestInterceptor<State>: Interceptor
```

## Inheritance

[`Interceptor`](/Interceptor)

## Initializers

### `init()`

Initializes the `TestInterceptor`.

``` swift
public init()
```

## Properties

### `stateChanges`

A list of `Actions` and `State`s intercepted.

``` swift
var stateChanges: [(action: Action, oldState: State, newState: State)]
```

## Methods

### `actionDispatched(action:oldState:newState:)`

``` swift
public func actionDispatched(action: Action, oldState: State, newState: State)
```
