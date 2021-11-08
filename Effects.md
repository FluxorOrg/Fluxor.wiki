# Effects

A collection of `Effect`s.

``` swift
public protocol Effects 
```

The only requirement for the protocol is to specify the type of the `Environment`
which should be used in the `Effect`s. The properties have default implementations.

## Default Implementations

### `enabledEffects`

``` swift
var enabledEffects: [Effect<Environment>] 
```

### `id`

``` swift
static var id: String 
```

## Requirements

### Environment

The environment set up in the `Store` passed to every `Effect`.

``` swift
associatedtype Environment
```

### enabledEffects

The `Effect`s to register on the `Store`. The default implementation takes all the `Effect`s in the type.
It is possible to implement the property manually to only enable a set of `Effect`s to enable.

``` swift
var enabledEffects: [Effect<Environment>] 
```

### id

The identifier for the `Effects`. The default implementation is just the name of the type.

``` swift
static var id: String 
```
