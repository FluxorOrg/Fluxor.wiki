# Interceptor

A type which intercepts all `Action`s and the  `State` changes happening in a `Store`.

``` swift
public protocol Interceptor
```

## Requirements

## State

The type of `State` the `Interceptor` will get.

``` swift
associatedtype State
```

## actionDispatched(action:oldState:newState:)

The function called when an `Action` is dispatched on a `Store`.

``` swift
func actionDispatched(action: Action, oldState: State, newState: State)
```

### Parameters

  - action: - action: The `Action` dispatched
  - oldState: - oldState: The `State` before the `Action` was dispatched
  - newState: - newState: The `State` after the `Action` was dispatched

## id

The identifier for the `Interceptor`

``` swift
var id: String
```
