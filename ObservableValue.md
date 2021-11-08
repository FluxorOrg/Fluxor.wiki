# ObservableValue

An `ObservableValue` can be wrapped in an `ObservedObject` property wrapper.
With the given `Selector` it selects a slice of the `State` for SwiftUI to automatically observe.

``` swift
@available(*, deprecated,
           message: "ObservableValue will be removed in future version. Use the @StoreValue property wrapper instead.")
public class ObservableValue<Value>: ObservableObject 
```

> ***NOTE:*** This extension is deprecated. Use the `StoreValue` property wrapper instead.

## Inheritance

`ObservableObject`

## Initializers

### `init(store:selector:)`

Initializes the `ObservableValue` with a `Selector` and the `Store` from where to select.

``` swift
public init<State, Environment>(store: Store<State, Environment>, selector: Selector<State, Value>) 
```

#### Parameters

  - store: The `Store` to select from
  - selector: The `Selector` to use for selecting

## Properties

### `current`

The current value. This will change everytime the `State` in the `Store` changes

``` swift
@Published public private(set) var current: Value
```
