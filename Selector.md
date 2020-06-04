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
public convenience init(keyPath: KeyPath<State, Value>)
```

#### Parameters

  - keyPath: - keyPath: The `keyPath` to create the `Selector` from

### `init(projector:)`

Creates a `Selector` from a `projector` closure.

``` swift
public init(projector: @escaping (State) -> Value)
```

#### Parameters

  - projector: - projector: The `projector` closure to create the `Selector` from

## Properties

### `id`

An unique identifier used when overriding the `Selector` on the `MockStore`.

``` swift
let id
```

### `_projector`

The closue used for the mapping.

``` swift
let _projector: (State) -> Value
```

### `result`

The latest value for a state hash.

``` swift
var result: (stateHash: UUID, value: Value)?
```

## Methods

### `map(_:)`

``` swift
public func map(_ state: State) -> Value
```

### `with(_:projector:)`

Creates a `Selector` from a `Selector` and a `projector` function.

``` swift
static func with<S1>(_ selector1: S1, projector: @escaping (S1.Value) -> Value) -> Selector1<State, S1, Value>
```

#### Parameters

  - selector1: - selector1: The first `Selector`
  - projector: - projector: The closure to pass the value from the `Selector` to

#### Returns

A `Selector` from the given `Selector` and the `projector` function

### `with(_:_:projector:)`

Creates a `Selector` from two `Selector`s and a `projector` function.

``` swift
static func with<S1, S2>(_ selector1: S1, _ selector2: S2, projector: @escaping (S1.Value, S2.Value) -> Value) -> Selector2<State, S1, S2, Value>
```

#### Parameters

  - selector1: - selector1: The first `Selector`
  - selector2: - selector2: The second `Selector`
  - projector: - projector: The closure to pass the values from the `Selector`s to

#### Returns

A `Selector` from the given `Selector`s and the `projector` function

### `with(_:_:_:projector:)`

Creates a `Selector` from three `Selector`s and a `projector` function.

``` swift
static func with<S1, S2, S3>(_ selector1: S1, _ selector2: S2, _ selector3: S3, projector: @escaping (S1.Value, S2.Value, S3.Value) -> Value) -> Selector3<State, S1, S2, S3, Value>
```

#### Parameters

  - selector1: - selector1: The first `Selector`
  - selector2: - selector2: The second `Selector`
  - selector3: - selector3: The third `Selector`
  - projector: - projector: The closure to pass the values from the `Selectors` to

#### Returns

A `Selector` from the given `Selector`s and the `projector` function

### `with(_:_:_:_:projector:)`

Creates a `Selector` from four `Selector`s and a `projector` function.

``` swift
static func with<S1, S2, S3, S4>(_ selector1: S1, _ selector2: S2, _ selector3: S3, _ selector4: S4, projector: @escaping (S1.Value, S2.Value, S3.Value, S4.Value) -> Value) -> Selector4<State, S1, S2, S3, S4, Value>
```

#### Parameters

  - selector1: - selector1: The first `Selector`
  - selector2: - selector2: The second `Selector`
  - selector3: - selector3: The third `Selector`
  - selector4: - selector4: The fourth `Selector`
  - projector: - projector: The closure to pass the values from the `Selectors` to

#### Returns

A `Selector` from the given `Selector`s and the `projector` function

### `with(_:_:_:_:_:projector:)`

Creates a `Selector` from five `Selector`s and a `projector` function.

``` swift
static func with<S1, S2, S3, S4, S5>(_ selector1: S1, _ selector2: S2, _ selector3: S3, _ selector4: S4, _ selector5: S5, projector: @escaping (S1.Value, S2.Value, S3.Value,
                                                               S4.Value, S5.Value) -> Value) -> Selector5<State, S1, S2, S3, S4, S5, Value>
```

#### Parameters

  - selector1: - selector1: The first `Selector`
  - selector2: - selector2: The second `Selector`
  - selector3: - selector3: The third `Selector`
  - selector4: - selector4: The fourth `Selector`
  - selector5: - selector5: The fifth `Selector`
  - projector: - projector: The closure to pass the values from the `Selectors` to

#### Returns

A `Selector` from the given `Selector`s and the `projector` function

### `setResult(value:forStateHash:)`

Sets the value and the corresponding `stateHash`.

``` swift
func setResult(value: Value, forStateHash stateHash: UUID)
```

#### Parameters

  - value: - value: The value to save
  - stateHash: - stateHash: The hash of the state the value was selected from

### `map(_:stateHash:)`

Selects the `Value` from the `State` based on the subclass's `map` function and saves the result.

``` swift
func map(_ state: State, stateHash: UUID) -> Value
```

#### Parameters

  - state: - state: The `State` to select from
  - stateHash: - stateHash: The hash of the `State` to select from

#### Returns

The `Value` mapped with the `projector`
