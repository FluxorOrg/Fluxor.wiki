# Selector

A type which takes a `State` and returns a `Value` from it.

``` swift
public class Selector<State, Value>: SelectorProtocol
```

`Selector`s can be based on other `Selector`s making it possible to select a combined `Value`.

## Inheritance

[`SelectorProtocol`](/SelectorProtocol)

## Initializers

### `init(keyPath:)`

Creates a `Selector` from a `keyPath`.

``` swift
public init(keyPath: KeyPath<State, Value>)
```

#### Parameters

  - keyPath: - keyPath: The `keyPath` to create the `Selector` from

### `init(projector:)`

Creates a `Selector` from a `projector`.

``` swift
public init(projector: @escaping (State) -> Value)
```

#### Parameters

  - projector: - projector: The `projector` to create the `Selector` from

### `init(_:_:)`

Creates a `Selector` from a `Selector`and a `projector` function.

``` swift
public init<S1>(_ selector1: S1, _ projector: @escaping (S1.Value) -> Value) where S1: SelectorProtocol, S1.State == State
```

#### Parameters

  - selector1: - selector1: The first `Selector`
  - projector: - projector: The closure to pass the value from the `Selector` to

### `init(_:_:_:)`

Creates a `Selector` from two `Selector`s and a `projector` function.

``` swift
public init<S1, S2>(_ selector1: S1, _ selector2: S2, _ projector: @escaping (S1.Value, S2.Value) -> Value) where S1: SelectorProtocol, S1.State == State, S2: SelectorProtocol, S2.State == State
```

#### Parameters

  - selector1: - selector1: The first `Selector`
  - selector2: - selector2: The second `Selector`
  - projector: - projector: The closure to pass the values from the `Selector`s to

### `init(_:_:_:_:)`

Creates a `Selector` from three `Selector`s and a `projector` function.

``` swift
public init<S1, S2, S3>(_ selector1: S1, _ selector2: S2, _ selector3: S3, _ projector: @escaping (S1.Value, S2.Value, S3.Value) -> Value) where S1: SelectorProtocol, S1.State == State, S2: SelectorProtocol, S2.State == State, S3: SelectorProtocol, S3.State == State
```

#### Parameters

  - selector1: - selector1: The first `Selector`
  - selector2: - selector2: The second `Selector`
  - selector3: - selector3: The third `Selector`
  - projector: - projector: The closure to pass the values from the `Selectors` to

### `init(_:_:_:_:_:)`

Creates a `Selector` from four `Selector`s and a `projector` function.

``` swift
public init<S1, S2, S3, S4>(_ selector1: S1, _ selector2: S2, _ selector3: S3, _ selector4: S4, _ projector: @escaping (S1.Value, S2.Value, S3.Value, S4.Value) -> Value) where S1: SelectorProtocol, S1.State == State, S2: SelectorProtocol, S2.State == State, S3: SelectorProtocol, S3.State == State, S4: SelectorProtocol, S4.State == State
```

#### Parameters

  - selector1: - selector1: The first `Selector`
  - selector2: - selector2: The second `Selector`
  - selector3: - selector3: The third `Selector`
  - selector4: - selector4: The fourth `Selector`
  - projector: - projector: The closure to pass the values from the `Selectors` to

### `init(_:_:_:_:_:_:)`

Creates a `Selector` from five `Selector`s and a `projector` function.

``` swift
public init<S1, S2, S3, S4, S5>(_ selector1: S1, _ selector2: S2, _ selector3: S3, _ selector4: S4, _ selector5: S5, _ projector: @escaping (S1.Value, S2.Value, S3.Value, S4.Value, S5.Value) -> Value) where S1: SelectorProtocol, S1.State == State, S2: SelectorProtocol, S2.State == State, S3: SelectorProtocol, S3.State == State, S4: SelectorProtocol, S4.State == State, S5: SelectorProtocol, S5.State == State
```

#### Parameters

  - selector1: - selector1: The first `Selector`
  - selector2: - selector2: The second `Selector`
  - selector3: - selector3: The third `Selector`
  - selector4: - selector4: The fourth `Selector`
  - selector5: - selector5: The fifth `Selector`
  - projector: - projector: The closure to pass the values from the `Selectors` to

## Properties

### `map`

The closue used for the mapping.

``` swift
let map: (State) -> Value
```

### `result`

The latest value for a state hash.

``` swift
var result: (stateHash: UUID?, value: Value)?
```

## Methods

### `map(_:)`

A pure function which takes a `State` and returns a `Value` from it.

``` swift
public func map(_ state: State) -> Value
```

#### Parameters

  - state: - state: The `State` to map

#### Returns

The `Value` mapped with the `projector`

### `setResult(value:forStateHash:)`

Sets the value and the corresponding `stateHash`.

``` swift
internal func setResult(value: Value, forStateHash stateHash: UUID)
```

#### Parameters

  - value: - value: The value to save
  - stateHash: - stateHash: The hash of the state the value was selected from

### `map(_:stateHash:)`

Selects the `Value` from the `State` based on the subclass's `map` function and saves the result.

``` swift
internal func map(_ state: State, stateHash: UUID) -> Value
```

#### Parameters

  - state: - state: The `State` to select from
  - stateHash: - stateHash: The hash of the state to select from

#### Returns

The `Value` mapped with the `projector`

### `mockResult(value:)`

**Test support:** Mock the result of the `Selector`. Should only be used by `MockStore` in `FluxorTestSupport`.

``` swift
public func mockResult(value: Value)
```

If the selector is mocked the `stateHash` will be nil and `map` will always return the `value`.

#### Parameters

  - value: - value: The value to use as result
