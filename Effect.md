# Effect

A side effect that happens as a response to a dispatched `Action`.

``` swift
public enum Effect<Environment>
```

An `Effect` can:​

  - give a new `Action` to dispatch (a `dispatchingOne` effect)

  - give an array of new `Action`s to dispatch (a `dispatchingMultiple` effect)

  - give nothing (a `nonDispatching` effect)

## Enumeration Cases

### `dispatchingOne`

An `Effect` that publishes an `Action` to dispatch.

``` swift
case dispatchingOne(_ publisher:​ (AnyPublisher<Action, Never>, Environment) -> AnyPublisher<Action, Never>)
```

### `dispatchingMultiple`

An `Effect` that publishes multiple `Action`s to dispatch.

``` swift
case dispatchingMultiple(_ publisher:​ (AnyPublisher<Action, Never>, Environment) -> AnyPublisher<[Action], Never>)
```

### `nonDispatching`

An `Effect` that handles the action but doesn't publish a new `Action`.

``` swift
case nonDispatching(_ cancellable:​ (AnyPublisher<Action, Never>, Environment) -> AnyCancellable)
```
