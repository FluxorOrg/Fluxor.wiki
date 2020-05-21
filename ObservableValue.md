# ObservableValue

``` swift
public class ObservableValue<Value>: ObservableObject
```

## Inheritance

`ObservableObject`

## Initializers

### `init(store:selector:)`

``` swift
public init<State: Encodable>(store: Store<State>, selector: Selector<State, Value>)
```

## Properties

### `current`

``` swift
var current: Value
```

### `cancellable`

``` swift
var cancellable: AnyCancellable!
```
