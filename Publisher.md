# Extensions on Publisher

## Methods

### `ofType(_:)`

Only lets `Action`s of a certain type get through the stream.

``` swift
public func ofType<T>(_ typeToMatch: T.Type) -> AnyPublisher<T, Self.Failure> 
```

``` 
actions
    .ofType(FetchTodosAction.self)
    .sink(receiveValue: { action in
        print("This is a FetchTodosAction: \(action)")
    })
```

#### Parameters

  - typeToMatch: A type of `Action` to match

### `withIdentifier(_:)`

Only lets `AnonymousAction`s with a certain identifier get through the stream.

``` swift
public func withIdentifier(_ identifierToMatch: String) -> AnyPublisher<Action, Self.Failure> 
```

``` 
actions
    .withIdentifier("FetchTodosAction")
    .sink(receiveValue: { action in
        print("This is an AnonymousAction with the id 'FetchTodosAction': \(action)")
    })
```

#### Parameters

  - identifierToMatch: A identifier to match

### `wasCreated(from:)`

Only lets `Action`s created from the given `ActionTemplate`s get through the stream.

``` swift
public func wasCreated<Payload>(from actionTemplate: ActionTemplate<Payload>)
        -> AnyPublisher<AnonymousAction<Payload>, Self.Failure> 
```

``` 
actions
    .wasCreated(from: fetchTodosActionTemplate)
    .sink(receiveValue: { action in
        print("This is a FetchTodosAction: \(action)")
    })
```

#### Parameters

  - actionTemplate: An `ActionTemplate` to check
