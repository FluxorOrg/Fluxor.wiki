# Effect

A side effect that happens as a response to a dispatched `Action`.

``` swift
public enum Effect<Environment>
```

An `Effect` can:

## Enumeration Cases

### `dispatchingOne`

An `Effect` that publishes an `Action` to dispatch.

``` swift
case dispatchingOne(_ publisher: (AnyPublisher<Action, Never>, Environment) -> AnyPublisher<Action, Never>)
```

### `dispatchingMultiple`

An `Effect` that publishes multiple `Action`s to dispatch.

``` swift
case dispatchingMultiple(_ publisher: (AnyPublisher<Action, Never>, Environment) -> AnyPublisher<[Action], Never>)
```

### `nonDispatching`

An `Effect` that handles the action but doesn't publish a new `Action`.

``` swift
case nonDispatching(_ cancellable: (AnyPublisher<Action, Never>, Environment) -> AnyCancellable)
```
