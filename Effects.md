# Effects

A collection of `Effect`s.

``` swift
public protocol Effects 
```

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

The `Effect`s to register on the `Store`.

``` swift
var enabledEffects: [Effect<Environment>] 
```

### id

The identifier for the `Effects`

``` swift
static var id: String 
```
