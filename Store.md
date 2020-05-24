# Store

The `Store` is a centralized container for a single-source-of-truth `State`.

``` swift
open class Store<State: Encodable>
```

A `Store` is configured by registering all the desired `Reducer`s and  `Effects`s.

## Usage

To update the `State` callers dispatch `Action`s on the `Store`.

## Selecting

To select a value in the `State` the callers can either use a `Selector` or a key path.
It is possible to get a `Publisher` for the value or just to select the current value.

## Interceptors

It is possible to intercept all `Action`s and `State` changes by registering an `Interceptor`.

## Initializers

### `init(initialState:reducers:effects:)`

Initializes the `Store` with an initial state and an `InitialAction`.

``` swift
public init(initialState: State, reducers: [Reducer<State>] = [], effects: [Effects] = [])
```

#### Parameters

  - initialState: - initialState: The initial state for the store
  - reducers: - reducers: The `Reducer`s to register
  - effects: - effects: The `Effect`s to register

## Properties

### `state`

``` swift
var state: CurrentValueSubject<State, Never>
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

### `reducers`

``` swift
var reducers
```

### `effectCancellables`

``` swift
var effectCancellables
```

### `interceptors`

``` swift
var interceptors
```

## Methods

### `dispatch(action:)`

Dispatches an action and creates a new `State` by running the current `State` and the `Action`
through all registered `Reducer`s.

``` swift
public func dispatch(action: Action)
```

After the `State` is set, all registered `Interceptor`s are notified of the change.
Lastly the `Action` is dispatched to all registered `Effect`s.

#### Parameters

  - action: - action: The action to dispatch

### `register(reducer:)`

Registers the given reducer. The reducer will be run for all subsequent actions.

``` swift
public func register(reducer: Reducer<State>)
```

#### Parameters

  - reducer: - reducer: The reducer to register

### `register(effects:)`

Registers the given effects. The effects will receive all subsequent actions.

``` swift
public func register(effects: Effects)
```

#### Parameters

  - effects: - effects: The effects type to register

### `register(interceptor:)`

Registers the given interceptor. The interceptor will receive all subsequent actions and state changes.

``` swift
public func register<I: Interceptor>(interceptor: I) where I.State == State
```

The associated type `State` on the interceptor must match the generic `State` on the `Store`.

#### Parameters

  - interceptor: - interceptor: The interceptor to register

### `select(_:)`

Creates a `Publisher` for a `Selector`.

``` swift
public func select<Value>(_ selector: Selector<State, Value>) -> AnyPublisher<Value, Never>
```

#### Parameters

  - selector: - selector: The `Selector` to use when getting the value in the `State`

### `select(_:)`

Creates a `Publisher` for a `KeyPath` in the `State`.

``` swift
public func select<Value>(_ keyPath: KeyPath<State, Value>) -> AnyPublisher<Value, Never>
```

#### Parameters

  - keyPath: - keyPath: The key path to use when getting the value in the `State`

### `selectCurrent(_:)`

Gets the current value in the `State` for a `Selector`.

``` swift
public func selectCurrent<Value>(_ selector: Selector<State, Value>) -> Value
```

#### Parameters

  - selector: - selector: The `Selector` to use when getting the value in the `State`

### `selectCurrent(_:)`

Gets the current value in the `State` for a `Key path`.

``` swift
public func selectCurrent<Value>(_ keyPath: KeyPath<State, Value>) -> Value
```

#### Parameters

  - keyPath: - keyPath: The key path to use when getting the value in the `State`

### `observe(_:)`

``` swift
func observe<Value>(_ selector: Selector<State, Value>) -> ObservableValue<Value>
```

### `binding(get:send:)`

``` swift
func binding<Value, UpdateValue>(get selector: Fluxor.Selector<State, Value>, send actionTemplate: ActionTemplate<UpdateValue>) -> ValueBinding<Value, UpdateValue>
```

### `binding(get:enable:disable:)`

``` swift
func binding(get selector: Fluxor.Selector<State, Bool>, enable enableActionTemplate: ActionTemplate<Void>, disable disableActionTemplate: ActionTemplate<Void>) -> ValueBinding<Bool, Void>
```

### `binding(get:send:)`

``` swift
func binding<Value, UpdateValue>(get selector: Fluxor.Selector<State, Value>, send actionTemplate: @escaping (Value) -> ActionTemplate<UpdateValue>) -> ValueBinding<Value, UpdateValue>
```
