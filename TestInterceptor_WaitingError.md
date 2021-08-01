# TestInterceptor.WaitingError

Errors waiting for intercepted `Action`s

``` swift
public enum WaitingError: Error 
```

## Inheritance

`Error`

## Enumeration Cases

### `expectedCountNotReached`

The `TestInterceptor` didn't receive the expected number of `Action`s.

``` swift
case expectedCountNotReached(message: String)
```
