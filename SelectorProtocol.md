# SelectorProtocol

Something which selects a `Value` from the specified `State`.

``` swift
public protocol SelectorProtocol
```

## Requirements

## State

The input for the `Selector`.

``` swift
associatedtype State
```

## Value

The output of the `Selector`,

``` swift
associatedtype Value
```

## map(\_:)

A pure function which takes a `State` and returns a `Value` from it.

``` swift
func map(_ state: State) -> Value
```

### Parameters

  - state: - state: The `State` to map

### Returns

The `Value` mapped with the `projector`
