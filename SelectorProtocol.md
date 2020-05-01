# SelectorProtocol

A pure function which takes a `State` and returns a `Value` based on it.

``` swift
public protocol SelectorProtocol
```

## Requirements

## map(\_:)

The function called when selecting from a `Store`.

``` swift
func map(_ state: State) -> Value
```
