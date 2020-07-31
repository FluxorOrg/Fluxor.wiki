# SelectorProtocol

Something which selects a `Value` from the specified `State`.

``` swift
public protocol SelectorProtocol
```

## Requirements

## map(\_:​)

A pure function which takes a `State` and returns a `Value` from it.

``` swift
func map(_ state:​ State) -> Value
```

### Parameters

  - state:​ - state:​ The `State` to map

### Returns

The `Value` mapped from the `State`
