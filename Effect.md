# Effect

A side effect that happens as a response to a dispatched `Action`.

``` swift
public enum Effect
```

An `Effect` can give a new `Action` to dispatch (a `dispatching` effect) or nothing (a `nonDispatching` effect).

## Enumeration Cases

### `dispatchingOne`

An `Effect` that publishes an `Action` to dispatch.

``` swift
case dispatchingOne(_ publisher: (AnyPublisher<Action, Never>) -> AnyPublisher<Action, Never>)
```

### `dispatchingMultiple`

An `Effect` that publishes multiple`Action`s to dispatch.

``` swift
case dispatchingMultiple(_ publisher: (AnyPublisher<Action, Never>) -> AnyPublisher<[Action], Never>)
```

### `nonDispatching`

An `Effect` that handles the action but doesn't publish a new `Action`.

``` swift
case nonDispatching(_ cancellable: (AnyPublisher<Action, Never>) -> AnyCancellable)
```

## Methods

### `run(with:expectedCount:)`

Run the `Effect` with the specified `Action` and return the published `Action`s.

``` swift
func run(with action: Action, expectedCount: Int = 1) throws -> [Action]
```

The `expectedCount` defines how many `Action`s the `Publisher` should publish before they are returned.

#### Parameters

  - action: - action: The `Action` to send to the `Effect`
  - expectedCount: - expectedCount: The count of `Action`s to wait for

### `run(with:)`

Run the `Effect` with the specified `Action`.

``` swift
func run(with action: Action)
```

#### Parameters

  - action: - action: The `Action` to send to the `Effect`
