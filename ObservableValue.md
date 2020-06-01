# ObservableValue

An `ObservableValue` can be wrapped in an `ObservedObject`property wrapper.
With the given `Selector` it selects a slice of the `State` for SwiftUI to automatically observe.

``` swift
public class ObservableValue<Value>: ObservableObject
```

## Inheritance

`ObservableObject`

## Initializers

### `init(store:selector:)`

Initializes the `ObservableValue` with a `Selector` and the `Store` from where to select.

``` swift
public init<State: Encodable, Environment>(store: Store<State, Environment>, selector: Selector<State, Value>)
```

#### Parameters

  - store: - store: The `Store` to select from
  - selector: - selector: The `Selector`s to use for selecting

## Properties

### `current`

The current value. This will change everytime the `State` in the `Store` changes

``` swift
var current: Value
```

### `cancellable`

``` swift
var cancellable: AnyCancellable!
```
