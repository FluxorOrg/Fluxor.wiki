# Effects

A collection of `Effect`s.

``` swift
public protocol Effects
```

## Requirements

## Environment

The environment set up in the `Store` passed to every `Effect`.

``` swift
associatedtype Environment
```

## enabledEffects

The `Effect`s to register on the `Store`.

``` swift
var enabledEffects: [Effect<Environment>]
```

## id

The identifier for the `Effects`

``` swift
var id: String
```
