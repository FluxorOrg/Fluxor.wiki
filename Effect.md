# Effect

A side effect that happens as a response to a dispatched `Action`.

``` swift
public enum Effect
```

An `Effect` can give a new `Action` to dispatch (a `dispatching` effect) or nothing (a `nonDispatching` effect).

## Enumeration Cases

### `dispatching`

An `Effect` that publishes an `Action` to dispatch.

``` swift
case dispatching(_ publisher: (AnyPublisher<Action, Never>) -> AnyPublisher<Action, Never>)
```

### `nonDispatching`

An `Effect` that handles the action but doesn't publish a new `Action`.

``` swift
case nonDispatching(_ cancellable: (AnyPublisher<Action, Never>) -> AnyCancellable)
```

## Methods

### `run(with:expectedCount:file:line:)`

Run the `Effect` with the specified `Action` and return the published `Action`s.

``` swift
func run(with action: Action, expectedCount: Int = 1, file: StaticString = #file, line: UInt = #line) -> [Action]
```

The `expectedCount` defines how many `Action`s the `Publisher` should publish before they are returned.

#### Parameters

  - action: The `Action` to send to the `Effect`
  - expectedCount: The count of `Action`s to wait for
  - file: The calling file (used in log if failing)
  - line: The calling line (used in log if failing)

### `run(with:)`

Run the `Effect` with the specified `Action`.

``` swift
func run(with action: Action)
```

#### Parameters

  - action: The `Action` to send to the `Effect`
