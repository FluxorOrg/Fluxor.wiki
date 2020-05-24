# Types

  - [ActionTemplate](/ActionTemplate):
    A template for creating `Action`s.
  - [AnonymousAction](/AnonymousAction):
    An `Action` with an identifier. Created from `ActionTemplate`s.
  - [Effect.RunError](/Effect_RunError):
    `Error`s which can be thrown when running `Effect`s
  - [Effect](/Effect):
    A side effect that happens as a response to a dispatched `Action`.
  - [PrintInterceptor](/PrintInterceptor):
    A `Interceptor` to use when debugging. Every `Action`s and `State` change are printed ot the console.
  - [MockStore](/MockStore):
    A `Mockstore` is intended to be used in unit tests where you want to set a new `State` directly
    or override the value coming out of `Selector`s.
  - [ObservableValue](/ObservableValue):
    An `ObservableValue` can be wrapped in an `ObservedObject`property wrapper.
    With the given `Selector` it selects a slice of the `State` for SwiftUI to automatically observe.
  - [Reducer](/Reducer)
  - [ReduceOn](/ReduceOn):
    A part of a `Reducer` which only gets triggered on certain `Action`s or `ActionTemplate`s.
  - [Selector](/Selector):
    A type which takes a `State` and returns a `Value` from it.
  - [Store](/Store):
    The `Store` is a centralized container for a single-source-of-truth `State`.
  - [TestInterceptor](/TestInterceptor):
    A `Interceptor` to use in unit tests, to assert specific `Action`s are dispatched.
  - [ValueBinding](/ValueBinding):
    An `ValueBinding` can be used as a two-way connection between a slice of the `Store` and a `View`.
    The `current` property will always hold the current `Value` in the `State` and when
    one of the `update` functions are called, an `Action` is dispatched on the `Store`.

# Protocols

  - [Action](/Action):
    An event happening in an application.
  - [Effects](/Effects):
    A collection of `Effect`s.
  - [Interceptor](/Interceptor)
  - [SelectorProtocol](/SelectorProtocol):
    Something which selects a `Value` from the specified `State`.
