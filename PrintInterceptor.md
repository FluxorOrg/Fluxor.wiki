# PrintInterceptor

A `Interceptor` to use when debugging. Every `Action`s and `State` change are printed ot the console.

``` swift
public class PrintInterceptor<State: Encodable>: Interceptor
```

## Inheritance

[`Interceptor`](/Interceptor)

## Initializers

### `init()`

``` swift
public convenience init()
```

### `init(print:)`

``` swift
internal init(print: @escaping (String) -> Void)
```

## Properties

### `print`

``` swift
let print: (String) -> Void
```

## Methods

### `actionDispatched(action:oldState:newState:)`

``` swift
public func actionDispatched(action: Action, oldState: State, newState: State)
```
