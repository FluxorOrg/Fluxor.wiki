# PrintInterceptor

A `Interceptor` to use when debugging. Every `Action`s and `State` change are printed ot the console.

``` swift
public class PrintInterceptor<State: Encodable>: Interceptor
```

## Inheritance

[`Interceptor`](/Interceptor)

## Initializers

### `init()`

Initializes the `PrintInterceptor`.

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

The function called when an `Action` is dispatched on a `Store`.

``` swift
public func actionDispatched(action: Action, oldState: State, newState: State)
```

#### Parameters

  - action: - action: The `Action` dispatched
  - oldState: - oldState: The `State` before the `Action` was dispatched
  - newState: - newState: The `State` after the `Action` was dispatched
