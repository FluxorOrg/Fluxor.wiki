# AnyCodable

A type-erased `Encodable` value.

``` swift
public struct AnyCodable 
```

Heavily inspired by: https://github.com/Flight-School/AnyCodable

The above can't be used as a dependency, as it triggers linker errors
when Fluxor and FluxorTestSupport is used in a test target.

## Inheritance

`CustomDebugStringConvertible`, `CustomStringConvertible`, `Decodable`, `Encodable`, `Equatable`

## Initializers

### `init(_:)`

``` swift
public init<T>(_ value: T?) 
```

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws 
```

### `init(nilLiteral:)`

``` swift
public init(nilLiteral _: ()) 
```

### `init(booleanLiteral:)`

``` swift
public init(booleanLiteral value: Bool) 
```

### `init(integerLiteral:)`

``` swift
public init(integerLiteral value: Int) 
```

### `init(floatLiteral:)`

``` swift
public init(floatLiteral value: Double) 
```

### `init(stringLiteral:)`

``` swift
public init(stringLiteral value: String) 
```

### `init(arrayLiteral:)`

``` swift
public init(arrayLiteral elements: Any...) 
```

### `init(dictionaryLiteral:)`

``` swift
public init(dictionaryLiteral elements: (AnyHashable, Any)...) 
```

## Properties

### `value`

``` swift
public let value: Any
```

### `description`

``` swift
public var description: String 
```

### `debugDescription`

``` swift
public var debugDescription: String 
```

## Methods

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws 
```

## Operators

### `==`

``` swift
public static func == (lhs: AnyCodable, rhs: AnyCodable) -> Bool 
```
