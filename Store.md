# Store

The `Store` is a centralized container for a single-source-of-truth `State`.

``` swift
open class Store<State, Environment>: ObservableObject 
```

A `Store` is configured by registering all the desired `Reducer`s and  `Effects`.

An `Environment` can be set up to enable dependency injection in `Effect`s.

## Usage

To update the `State` callers dispatch `Action`s on the `Store`.

## Selecting

To select a value in the `State` the callers can either use a `Selector` or a key path.
It is possible to get a `Publisher` for the value or just to select the current value.

## Interceptors

It is possible to intercept all `Action`s and `State` changes by registering an `Interceptor`.

## Inheritance

`ObservableObject`, `Subscriber`

## Nested Type Aliases

### `Input`

``` swift
public typealias Input = Action
```

### `Failure`

``` swift
public typealias Failure = Never
```

## Initializers

### `init(initialState:environment:reducers:)`

Initializes the `Store` with an initial `State`, an `Environment` and eventually `Reducer`s.

``` swift
public init(initialState: State, environment: Environment, reducers: [Reducer<State>] = []) 
```

#### Parameters

  - initialState: The initial `State` for the `Store`
  - environment: The `Environment` to pass to `Effect`s
  - reducers: The `Reducer`s to register

## Properties

### `state`

The state of the `Store`. It can only be modified by the registered `Reducer`s when `Action`s are dispatched.

``` swift
@Published public private(set) var state: State
```

### `environment`

The environment passed to the `Effects`. The `Environment` can contain services and other dependencies.

``` swift
public let environment: Environment
```

## Methods

### `dispatch(action:)`

Dispatches an `Action` and creates a new `State` by running the current `State` and the `Action`
through all registered `Reducer`s.

``` swift
public func dispatch(action: Action) 
```

After the `State` is set, all registered `Interceptor`s are notified of the change.
Lastly the `Action` is dispatched to all registered `Effect`s.

#### Parameters

  - action: The `Action` to dispatch

### `register(reducer:)`

Registers the given `Reducer`. The `Reducer` will be run for all subsequent actions.

``` swift
public func register(reducer: Reducer<State>) 
```

#### Parameters

  - reducer: The `Reducer` to register

### `register(reducer:for:)`

Registers the given `Reducer` for a slice of the `State`. The `Reducer` will be run for all subsequent actions.

``` swift
public func register<Substate>(reducer: Reducer<Substate>, for keyPath: WritableKeyPath<State, Substate>) 
```

#### Parameters

  - reducer: The `Reducer` to register
  - keyPath: The `KeyPath` for which the `Reducer` should be run

### `unregister(reducer:)`

Unregisters the given `Reducer`. The `Reducer` will no longer be run when `Action`s are dispatched.

``` swift
public func unregister<SomeState>(reducer: Reducer<SomeState>) 
```

#### Parameters

  - reducer: The `Reducer` to unregister

### `register(effects:)`

Registers the given `Effects`. The `Effects` will receive all subsequent actions.

``` swift
public func register<E: Effects>(effects: E) where E.Environment == Environment 
```

#### Parameters

  - effects: The `Effects` to register

### `register(effects:id:)`

Registers the given `Effect`s. The `Effect`s will receive all subsequent actions.

``` swift
public func register(effects: [Effect<Environment>], id: String = "*") 
```

#### Parameters

  - effects: The array of `Effect`s to register
  - id: The identifier for the `Effect`s. Only used to enable unregistering the `Effect`s later

### `register(effect:id:)`

Registers the given `Effect`. The `Effect` will receive all subsequent actions.

``` swift
public func register(effect: Effect<Environment>, id: String = "*") 
```

Only `Effect`s registered from a type conforming to `Effects` can be unregistered.

#### Parameters

  - effect: The `Effect` to register
  - id: The identifier for the `Effect`. Only used to enable unregistering the `Effect` later

### `unregisterEffects(ofType:)`

Unregisters the given `Effects`. The `Effects` will no longer receive any actions.

``` swift
public func unregisterEffects<E: Effects>(ofType effects: E.Type) where E.Environment == Environment 
```

#### Parameters

  - effects: The `Effects` to register

### `unregisterEffects(withId:)`

Unregisters the `Effect`s registered with the id, so they will no longer receive any actions.

``` swift
public func unregisterEffects(withId id: String) 
```

#### Parameters

  - id: The identifier used to register the `Effect`s

### `register(interceptor:)`

Registers the given `Interceptor`. The `Interceptor` will receive all subsequent `Action`s and state changes.

``` swift
public func register<I: Interceptor>(interceptor: I) where I.State == State 
```

#### Parameters

  - interceptor: The `Interceptor` to register

### `unregisterInterceptors(ofType:)`

Unregisters all registered `Interceptor`s of the given type.
The `Interceptor`s will no longer receive any `Action`s or state changes.

``` swift
public func unregisterInterceptors<I: Interceptor>(ofType interceptor: I.Type) where I.State == State 
```

#### Parameters

  - interceptor: The type of`Interceptor` to unregister

### `select(_:)`

Creates a `Publisher` for a `Selector`.

``` swift
open func select<Value>(_ selector: Selector<State, Value>) -> AnyPublisher<Value, Never> 
```

#### Parameters

  - selector: The `Selector` to use when getting the value in the `State`

#### Returns

A `Publisher` for the `Value` in the `State`

### `selectCurrent(_:)`

Gets the current value in the `State` for a `Selector`.

``` swift
open func selectCurrent<Value>(_ selector: Selector<State, Value>) -> Value 
```

#### Parameters

  - selector: The `Selector` to use when getting the value in the `State`

#### Returns

The current `Value` in the `State`

### `receive(subscription:)`

``` swift
public func receive(subscription: Subscription) 
```

### `receive(_:)`

``` swift
public func receive(_ input: Action) -> Subscribers.Demand 
```

### `receive(completion:)`

``` swift
public func receive(completion _: Subscribers.Completion<Never>) 
```

### `binding(get:send:)`

<dl>
<dt><code>canImport(SwiftUI)</code></dt>
<dd>

Creates a `Binding` from the given `Selector` and `ActionTemplate`.

``` swift
func binding<Value>(get selector: Selector<State, Value>,
                        send actionTemplate: ActionTemplate<Value>) -> Binding<Value> 
```

When the `wrappedValue` is updated an `Action`, created from the `ActionTemplate`, is dispatched on the `Store`.

#### Parameters

  - selector: The `Selector`s to use for getting the current value
  - actionTemplate: The `ActionTemplate` to use for dispatching an `Action` when the value changes

#### Returns

A `Binding` based on the given `Selector` and `ActionTemplate`

</dd>
</dl>

### `binding(get:enable:disable:)`

<dl>
<dt><code>canImport(SwiftUI)</code></dt>
<dd>

Creates a `Binding` from the given `Selector` and `ActionTemplate`s for enabling and disabling the value.

``` swift
func binding(get selector: Selector<State, Bool>,
                 enable enableActionTemplate: ActionTemplate<Void>,
                 disable disableActionTemplate: ActionTemplate<Void>)
        -> Binding<Bool> 
```

When the `wrappedValue` is enabled/disabled, an `Action`, created from one of the `ActionTemplate`s,
is dispatched on the `Store`.

#### Parameters

  - selector: The `Selector`s to use for getting the current value
  - enableActionTemplate: The `ActionTemplate` to use for dispatching an `Action` when the value should be enabled
  - disableActionTemplate: The `ActionTemplate` to use for dispatching an `Action` when the value should be disabled

#### Returns

A `Binding` based on the given `Selector` and `ActionTemplate`s

</dd>
</dl>

### `binding(get:send:)`

<dl>
<dt><code>canImport(SwiftUI)</code></dt>
<dd>

Creates a `Binding` from the given `Selector` and closure.

``` swift
func binding<Value>(get selector: Selector<State, Value>,
                        send action: @escaping (_ value: Value) -> Action)
        -> Binding<Value> 
```

When the `wrappedValue` is updated an `Action` (returned by the closure), is dispatched on the `Store`.

#### Parameters

  - selector: The `Selector`s to use for getting the current value
  - action: A closure which returns an `Action` to be dispatched when the value changes
  - value: The value used to decide which `Action` to be dispatched.

#### Returns

A `Binding` based on the given `Selector` and closure

</dd>
</dl>

### `observe(_:)`

Creates an `ObservableValue` from the given `Selector`.

``` swift
@available(*, deprecated,
               message: "observe will be removed in future version. Use the @StoreValue property wrapper instead.")
    func observe<Value>(_ selector: Selector<State, Value>) -> ObservableValue<Value> 
```

> ***NOTE:*** This method is deprecated. Use the `StoreValue` property wrapper instead.

#### Parameters

  - selector: The `Selector`s to use for observing

#### Returns

An `ObservableValue` based on the given `Selector`
