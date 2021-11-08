# StoreValue

<dl>
<dt><code>canImport(SwiftUI)</code></dt>
<dd>

A property wrapper for observing a value in the `Store`.

``` swift
@propertyWrapper public struct StoreValue<State, Value> where Value: Equatable 
```

``` 
import Fluxor
import SwiftUI

struct DrawView: View {
    @StoreValue(Current.store, Selectors.canClear) private var canClear: Bool

    var body: some View {
        Button(action: { ... }, label: { Text("Clear") })
            .disabled(!canClear)
    }
}
```

</dd>
</dl>

## Initializers

### `init(_:_:)`

<dl>
<dt><code>canImport(SwiftUI)</code></dt>
<dd>

Initializes the `StoreValue` property wrapper with a `Store` and a `Selector`.

``` swift
public init<Environment>(_ store: Store<State, Environment>, _ selector: Selector<State, Value>) 
```

#### Parameters

  - store: The `Store` to select the value from
  - selector: The `Selector` to use for selecting the value

</dd>
</dl>

## Properties

### `wrappedValue`

<dl>
<dt><code>canImport(SwiftUI)</code></dt>
<dd>

The current value in the `Store`

``` swift
public var wrappedValue: Value 
```

</dd>
</dl>

### `projectedValue`

<dl>
<dt><code>canImport(SwiftUI)</code></dt>
<dd>

A `Publisher` for the selecterd value in the `Store`

``` swift
public var projectedValue: AnyPublisher<Value, Never>
```

</dd>
</dl>
