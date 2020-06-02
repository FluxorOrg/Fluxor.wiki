# TestInterceptor

An `Interceptor` to use in unit tests, to assert specific `Action`s are dispatched.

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

A list of `Action`s and `State`s intercepted.

``` swift
var stateChanges: [(action: Action, oldState: State, newState: State)]
```

### `expectation`

``` swift
var expectation: XCTestExpectation?
```

## Methods

### `actionDispatched(action:oldState:newState:)`

``` swift
public func actionDispatched(action: Action, oldState: State, newState: State)
```

### `waitForActions(expectedNumberOfActions:timeout:)`

Waits for the expected number of `Action`s to be intercepted.
If the expected number of `Action`s are not intercepted before the timout an error is thrown.

``` swift
public func waitForActions(expectedNumberOfActions: Int, timeout: TimeInterval = 1) throws
```

#### Parameters

  - expectedNumberOfActions: - expectedNumberOfActions: The number of `Action`s to wait for
  - timeout: - timeout: The waiting time before failing (in seconds)
