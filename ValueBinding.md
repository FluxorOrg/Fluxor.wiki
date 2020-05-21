# ValueBinding

``` swift
public class ValueBinding<Value, UpdateValue>: ObservableObject
```

## Inheritance

`ObservableObject`

## Initializers

### `init(store:selector:actionTemplateForValue:)`

``` swift
public init<State: Encodable>(store: Store<State>, selector: Fluxor.Selector<State, Value>, actionTemplateForValue: @escaping (Value) -> ActionTemplate<UpdateValue>)
```

### `init(store:selector:actionTemplate:)`

``` swift
public convenience init<State: Encodable>(store: Store<State>, selector: Fluxor.Selector<State, Value>, actionTemplate: ActionTemplate<UpdateValue>)
```

## Properties

### `current`

``` swift
var current: Value
```

### `storeDispatch`

``` swift
let storeDispatch: (Action) -> Void
```

### `storeSelectCurrent`

``` swift
let storeSelectCurrent: () -> Value
```

### `actionTemplateForValue`

``` swift
let actionTemplateForValue: (Value) -> ActionTemplate<UpdateValue>
```

## Methods

### `update(value:with:)`

``` swift
private func update(value: Value, with actionCreator: (ActionTemplate<UpdateValue>) -> Action)
```
