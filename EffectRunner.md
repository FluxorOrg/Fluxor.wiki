# EffectRunner

A helper for running `Effect`s in tests.

``` swift
public struct EffectRunner
```

## Methods

### `run(_:with:environment:expectedCount:)`

Run the `Effect` with the specified `Action` and return the published `Action`s.

``` swift
@discardableResult public static func run<Environment>(_ effect: Effect<Environment>, with action: Action, environment: Environment, expectedCount: Int = 1) throws -> [Action]?
```

The `expectedCount` defines how many `Action`s the `Publisher` should publish before they are returned.
If the `Effect` is `.nonDispatching`, the `expectedCount` is ignored.

#### Parameters

  - effect: - effect: The `Effect` to run
  - action: - action: The `Action` to send to the `Effect`
  - environment: - environment: The `Environment` to send to the `Effect`
  - expectedCount: - expectedCount: The count of `Action`s to wait for

#### Returns

The `Action`s published by the `Effect` if it is dispatching
