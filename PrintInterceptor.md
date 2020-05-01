# PrintInterceptor

A `Interceptor` to use when debugging which `Action`s are dispatched.

``` swift
public class PrintInterceptor<State: Encodable>: Interceptor
```

## Inheritance

[`Interceptor`](Interceptor)

## Initializers

### `init()`

``` swift
public convenience init()
```

## Methods

### `actionDispatched(action:oldState:newState:)`

``` swift
public func actionDispatched(action: Action, oldState: State, newState: State)
```
