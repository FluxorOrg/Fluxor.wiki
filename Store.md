# Store

The `Store` is a centralized container for a single-source-of-truth `State`.

``` swift
open class Store<State: Encodable, Environment>: ObservableObject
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

`ObservableObject`

## Initializers

### `init(initialState:environment:reducers:)`

Initializes the `Store` with an initial `State`, an `Environment` and eventually `Reducer`s.

``` swift
public init(initialState: State, environment: Environment, reducers: [Reducer<State>] = [])
```

#### Parameters

  - initialState: - initialState: The initial `State` for the `Store`
  - environment: - environment: The `Environment` to pass to `Effect`s
  - reducers: - reducers: The `Reducer`s to register

## Properties

### `state`

The state of the `Store`. It can only be modified by the registered `Reducer`s when `Action`s are dispatched.

``` swift
var state: State
```

### `stateHash`

``` swift
var stateHash
```

### `stateHashSink`

``` swift
var stateHashSink: AnyCancellable!
```

### `actions`

``` swift
let actions
```

### `environment`

``` swift
let environment: Environment
```

### `reducers`

``` swift
var reducers
```

### `effects`

``` swift
var effects
```

### `interceptors`

``` swift
var interceptors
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

  - action: - action: The `Action` to dispatch

### `register(reducer:)`

Registers the given `Reducer`. The `Reducer` will be run for all subsequent actions.

``` swift
public func register(reducer: Reducer<State>)
```

#### Parameters

  - reducer: - reducer: The `Reducer` to register

### `register(reducer:for:)`

Registers the given `Reducer` for a slice of the `State`. The `Reducer` will be run for all subsequent actions.

``` swift
public func register<Substate>(reducer: Reducer<Substate>, for keyPath: WritableKeyPath<State, Substate>)
```

#### Parameters

  - reducer: - reducer: The `Reducer` to register
  - keyPath: - keyPath: The `KeyPath` for which the `Reducer` should be run

### `unregister(reducer:)`

Unregisters the given `Reducer`. The `Reducer` will no longer be run when `Action`s are dispatched.

``` swift
public func unregister<SomeState>(reducer: Reducer<SomeState>)
```

#### Parameters

  - reducer: - reducer: The `Reducer` to unregister

### `register(effects:)`

Registers the given `Effects`. The `Effects` will receive all subsequent actions.

``` swift
public func register<E: Effects>(effects: E) where E.Environment == Environment
```

#### Parameters

  - effects: - effects: The `Effects` to register

### `register(effects:)`

Registers the given `Effect`s. The `Effect`s will receive all subsequent actions.

``` swift
public func register(effects: [Effect<Environment>])
```

#### Parameters

  - effects: - effects: The array of `Effect`s to register

### `register(effect:)`

Registers the given `Effect`. The `Effect` will receive all subsequent actions.

``` swift
public func register(effect: Effect<Environment>)
```

Only `Effect`s registered from a type conforming to `Effects` can be unregistered.

#### Parameters

  - effect: - effect: The `Effect` to register

### `unregisterEffects(ofType:)`

Unregisters the given `Effects`. The `Effects` will no longer receive any actions.

``` swift
public func unregisterEffects<E: Effects>(ofType effects: E.Type) where E.Environment == Environment
```

#### Parameters

  - effects: - effects: The `Effects` to register

### `register(interceptor:)`

Registers the given `Interceptor`. The `Interceptor` will receive all subsequent `Action`s and state changes.

``` swift
public func register<I: Interceptor>(interceptor: I) where I.State == State
```

#### Parameters

  - interceptor: - interceptor: The `Interceptor` to register

### `unregisterInterceptors(ofType:)`

Unregisters all registered `Interceptor`s of the given type.
The `Interceptor`s will no longer receive any `Action`s or state changes.

``` swift
public func unregisterInterceptors<I: Interceptor>(ofType interceptor: I.Type) where I.State == State
```

#### Parameters

  - interceptor: - interceptor: The type of`Interceptor` to unregister

### `select(_:)`

Creates a `Publisher` for a `Selector`.

``` swift
open func select<Value>(_ selector: Selector<State, Value>) -> AnyPublisher<Value, Never>
```

#### Parameters

  - selector: - selector: The `Selector` to use when getting the value in the `State`

#### Returns

A `Publisher` for the `Value` in the `State`

### `selectCurrent(_:)`

Gets the current value in the `State` for a `Selector`.

``` swift
open func selectCurrent<Value>(_ selector: Selector<State, Value>) -> Value
```

#### Parameters

  - selector: - selector: The `Selector` to use when getting the value in the `State`

#### Returns

The current `Value` in the `State`

### `createCancellables(for:)`

Creates `Cancellable`s for the given `Effect`s.

``` swift
private func createCancellables(for effects: [Effect<Environment>]) -> [AnyCancellable]
```

#### Parameters

  - effects: - effects: The `Effect`s to create `Cancellable`s for

#### Returns

The `Cancellable`s for the given `Effect`s

### `createCancellable(for:)`

Creates `Cancellable` for the given `Effect`.

``` swift
private func createCancellable(for effect: Effect<Environment>) -> AnyCancellable
```

#### Parameters

  - effect: - effect: The `Effect` to create `Cancellable` for

#### Returns

The `Cancellable` for the given `Effect`

### `observe(_:)`

Creates an `ObservableValue` from the given `Selector`.

``` swift
func observe<Value>(_ selector: Selector<State, Value>) -> ObservableValue<Value>
```

#### Parameters

  - selector: - selector: The `Selector`s to use for observing

#### Returns

An `ObservableValue` based on the given `Selector`

### `binding(get:send:)`

Creates a `ValueBinding` from the given `Selector` and `ActionTemplate`.

``` swift
func binding<Value, UpdateValue>(get selector: Fluxor.Selector<State, Value>, send actionTemplate: ActionTemplate<UpdateValue>) -> ValueBinding<Value, UpdateValue>
```

When the value is updated an `Action`, created from the `ActionTemplate`, is dispatched on the `Store`.

#### Parameters

  - selector: - selector: The `Selector`s to use for getting the current value
  - actionTemplate: - actionTemplate: The `ActionTemplate` to use for dispatching an `Action` when the value changes

#### Returns

An `ValueBinding` based on the given `Selector` and `ActionTemplate`

### `binding(get:enable:disable:)`

Creates a `ValueBinding` from the given `Selector` and `ActionTemplate`s for enabling and disabling the value.

``` swift
func binding(get selector: Fluxor.Selector<State, Bool>, enable enableActionTemplate: ActionTemplate<Void>, disable disableActionTemplate: ActionTemplate<Void>) -> ValueBinding<Bool, Void>
```

When the value is enabled/disabled, an `Action`, created from one of the `ActionTemplate`s,
is dispatched on the `Store`.

#### Parameters

  - selector: - selector: The `Selector`s to use for getting the current value
  - enableActionTemplate: - enableActionTemplate: The `ActionTemplate` to use for dispatching an `Action` when the value should be enabled
  - disableActionTemplate: - disableActionTemplate: The `ActionTemplate` to use for dispatching an `Action` when the value should be disabled

#### Returns

An `ValueBinding` based on the given `Selector` and `ActionTemplate`s

### `binding(get:send:)`

Creates a `ValueBinding` from the given `Selector` and `ActionTemplate`.

``` swift
func binding<Value, UpdateValue>(get selector: Fluxor.Selector<State, Value>, send actionTemplate: @escaping (_ value: Value) -> ActionTemplate<UpdateValue>) -> ValueBinding<Value, UpdateValue>
```

When the value is updated an `Action`, created from the `ActionTemplate` (returned by the closure),
is dispatched on the `Store`.

#### Parameters

  - selector: - selector: The `Selector`s to use for getting the current value
  - actionTemplate: - actionTemplate: A closure used to decide which`ActionTemplate` to use for dispatching an `Action` when the value changes
  - value: - value: The value used to decide which `ActionTemplate` to use for the update. This can either be the current value or the one used for the update

#### Returns

An `ValueBinding` based on the given `Selector` and `ActionTemplate`
