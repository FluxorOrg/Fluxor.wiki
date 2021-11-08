# Types

  - [PrintInterceptor](./PrintInterceptor):
    A `Interceptor` to use when debugging. Every `Action`s and `State` change are printed to the console.
  - [Selector](./Selector):
    A type which takes a `State` and returns a `Value` from it.
  - [Selector1](./Selector1):
    A `Selector` created from a `Selector`s and a `projector` function.
  - [Selector2](./Selector2):
    A `Selector` created from two `Selector`s and a `projector` function.
  - [Selector3](./Selector3):
    A `Selector` created from three `Selector`s and a `projector` function.
  - [Selector4](./Selector4):
    A `Selector` created from four `Selector`s and a `projector` function.
  - [Selector5](./Selector5):
    A `Selector` created from five `Selector`s and a `projector` function.
  - [Store](./Store):
    The `Store` is a centralized container for a single-source-of-truth `State`.
  - [ObservableValue](./ObservableValue):
    An `ObservableValue` can be wrapped in an `ObservedObject` property wrapper.
    With the given `Selector` it selects a slice of the `State` for SwiftUI to automatically observe.
  - [MockStore](./MockStore):
    A `MockStore` is intended to be used in unit tests where you want to observe
    which `Action`s are dispatched and manipulate the `State` and `Selector`s.
  - [TestInterceptor](./TestInterceptor):
    An `Interceptor` to use in unit tests, to assert specific `Action`s are dispatched.
  - [Effect](./Effect):
    A side effect that happens as a response to a dispatched `Action`.
  - [TestInterceptor.WaitingError](./TestInterceptor_WaitingError):
    Errors waiting for intercepted `Action`s
  - [AnyCodable](./AnyCodable):
    A type-erased `Encodable` value.
  - [ActionTemplate](./ActionTemplate):
    A template for creating `Action`s.
  - [AnonymousAction](./AnonymousAction):
    An `Action` created from an `ActionTemplate`.
  - [Reducer](./Reducer):
    A type which takes a `State` and `Action` returns a new `State`.
  - [ReduceOn](./ReduceOn):
    A part of a `Reducer` which only gets triggered on certain `Action`s or `ActionTemplate`s.
  - [StoreValue](./StoreValue):
    A property wrapper for observing a value in the `Store`.
  - [EffectRunner](./EffectRunner):
    The `EffectRunner` can be used to run `Effect`s with a specified `Action`.

# Protocols

  - [Action](./Action):
    An event happening in an application.
  - [EncodableAction](./EncodableAction):
    An `Action` which can be encoded.
  - [IdentifiableAction](./IdentifiableAction):
    An `Action` with an identifier.
  - [Effects](./Effects):
    A collection of `Effect`s.
  - [Interceptor](./Interceptor):
    A type which intercepts all `Action`s and the  `State` changes happening in a `Store`.
  - [SelectorProtocol](./SelectorProtocol):
    Something which selects a `Value` from the specified `State`.

# Global Functions

  - [XCTAssertEqual(\_:​\_:​\_:​file:​line:​)](./XCTAssertEqual\(______file_line_\))

# Extensions

  - [Publisher](./Publisher)
