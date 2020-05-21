# ObservableValue

``` swift
public class ObservableValue<T>: ObservableObject
```

## Inheritance

`ObservableObject`

## Initializers

### `init(store:selector:)`

``` swift
public init<State: Encodable>(store: Store<State>, selector: Selector<State, T>)
```

## Properties

### `current`

``` swift
var current: T
```

### `cancellable`

``` swift
var cancellable: AnyCancellable!
```
