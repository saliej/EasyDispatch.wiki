Startup validation helps catch configuration issues early by validating handler registration at application startup.

## Validation Modes

### None (Default)

No validation. Handler resolution errors occur at runtime when messages are dispatched.

```csharp
services.AddMediator(options =>
{
    options.Assemblies = new[] { typeof(Program).Assembly };
    options.StartupValidation = StartupValidation.None;
});
```

**Pros:**
- Fast startup
- No additional overhead

**Cons:**
- Configuration errors discovered at runtime
- May miss issues until specific code paths execute

### Warn

Logs warnings for missing or duplicate handlers. Application continues to run.

```csharp
services.AddMediator(options =>
{
    options.Assemblies = new[] { typeof(Program).Assembly };
    options.StartupValidation = StartupValidation.Warn;
});
```

**Pros:**
- Visibility into potential issues
- Application still starts

**Cons:**
- Issues may be overlooked in logs
- Runtime errors still possible

### FailFast (Recommended for Production)

Throws exception if any messages lack handlers or have duplicate handlers. Application fails to start.

```csharp
services.AddMediator(options =>
{
    options.Assemblies = new[] { typeof(Program).Assembly };
    options.StartupValidation = StartupValidation.FailFast;
});
```

**Pros:**
- Catches issues immediately
- Forces complete configuration
- No runtime surprises

**Cons:**
- Slightly slower startup
- Requires all handlers to be registered

## Validation Rules

### Message Interface Constraints

**Valid:** Each message implements exactly one message interface
**Invalid:** Messages implementing multiple message interfaces

```csharp
// Invalid - Multiple interfaces
public record InvalidMessage(int Id) : IQuery<string>, ICommand;
public record AnotherInvalid(int Id) : IQuery<string>, INotification;
public record AlsoInvalid(int Id) : ICommand, INotification;

// Valid - Single interface
public record ValidQuery(int Id) : IQuery<string>;
public record ValidCommand(string Name) : ICommand;
public record ValidNotification(int Id) : INotification;
```

A message must be one specific type (query, command, stream query, or notification) - it cannot be multiple types simultaneously.

### Queries

**Valid:** Exactly one handler per query type
**Invalid:** Zero or multiple handlers

```csharp
// Invalid - Missing handler
public record GetUserQuery(int Id) : IQuery<UserDto>;
// No IQueryHandler<GetUserQuery, UserDto> registered

// Invalid - Duplicate handlers
public class GetUserQueryHandler1 : IQueryHandler<GetUserQuery, UserDto> { }
public class GetUserQueryHandler2 : IQueryHandler<GetUserQuery, UserDto> { }
// Both registered

// Valid
public class GetUserQueryHandler : IQueryHandler<GetUserQuery, UserDto> { }
```

### Commands

**Valid:** Exactly one handler per command type
**Invalid:** Zero or multiple handlers

```csharp
// Invalid - Missing handler
public record CreateUserCommand(string Name) : ICommand<int>;
// No ICommandHandler<CreateUserCommand, int> registered

// Invalid - Duplicate handlers
public class CreateUserHandler1 : ICommandHandler<CreateUserCommand, int> { }
public class CreateUserHandler2 : ICommandHandler<CreateUserCommand, int> { }

// Valid
public class CreateUserCommandHandler : ICommandHandler<CreateUserCommand, int> { }
```

### Streaming Queries

**Valid:** Exactly one handler per streaming query type
**Invalid:** Zero or multiple handlers

```csharp
// Invalid - Missing handler
public record GetOrdersStreamQuery(int PageSize) : IStreamQuery<OrderDto>;
// No IStreamQueryHandler<GetOrdersStreamQuery, OrderDto> registered

// Valid
public class GetOrdersStreamQueryHandler 
    : IStreamQueryHandler<GetOrdersStreamQuery, OrderDto> { }
```

### Notifications

**Valid:** Zero or more handlers (pub/sub pattern)

```csharp
// Valid - No handlers (notification ignored)
public record UserLoggedInNotification(int UserId) : INotification;

// Valid - One handler
public class LogUserLoginHandler : INotificationHandler<UserLoggedInNotification> { }

// Valid - Multiple handlers
public class EmailUserHandler : INotificationHandler<UserLoggedInNotification> { }
public class UpdateAnalyticsHandler : INotificationHandler<UserLoggedInNotification> { }
```

### All message types

**Valid:** Messages implement only one EasyDispatch message interface

```csharp
// Valid - Messages implement one message interface
public record ValidQuery(int Id) : IQuery<Response>;
public record ValidStreamingQuery(int Id) : IStreamingQuery<StreamedResponse>;
public record ValidVoidCommand() : ICommand;
public record ValidCommandWithResponse(Foo foo) : ICommand<int>;
public record ValidNotification(FooEvent fooEvent) : INotification;

// Invalid - Messages implement multiple message interfaces
public record QueryAndCommand(int Id) : IQuery<string>, ICommand;
public record QueryAndNotification(int Id) : IQuery<string>, INotification;
public record CommandAndNotification(string Name) : ICommand, INotification;
public record CommandWithResponseAndNotification(int Value) : ICommand<int>, INotification;
public record StreamQueryAndCommand(int Count) : IStreamQuery<int>, ICommand;
public record AllInterfaces(int Count) : IStreamQuery<int>, ICommand, ICommand<int>, IQuery<int>;
```

## Error Message examples

### Duplicate Handlers

```
EasyDispatch startup validation failed. 2 issue(s) found:

Multiple Handlers (2):
  - Query 'GetUserQuery' has 2 handlers registered (expected 1). 
    Only the last registered handler will be used.
  - Command 'CreateOrderCommand' has 3 handlers registered (expected 1). 
    Only the last registered handler will be used.

To fix this issue:
  1. Register exactly one handler for each query/command/stream query
  2. Remove duplicate handler registrations
  3. Remove unused message types from the scanned assemblies
  4. Set StartupValidation to None or Warn to allow startup despite these issues
```

### Multiple Message Interfaces

```
EasyDispatch startup validation failed. 2 issue(s) found:

Multiple Message Interfaces (2):
  - 'QueryAndCommand' implements 2 message interfaces: IQuery<>, ICommand. 
    A message should only implement one message interface.
  - 'CommandAndNotification' implements 2 message interfaces: ICommand, INotification. 
    A message should only implement one message interface.

To fix this issue:
  1. Register exactly one handler for each query/command/stream query
  2. Remove duplicate handler registrations
  3. Remove unused message types from the scanned assemblies
  4. Set StartupValidation to None or Warn to allow startup despite these issues
```

### Combined Issues

```
EasyDispatch startup validation failed. 4 issue(s) found:

Multiple Message Interfaces (1):
  - 'QueryAndCommand' implements 2 message interfaces: IQuery<>, ICommand. 
    A message should only implement one message interface.

Missing Handlers (3):
  - Query 'GetUserQuery' has no registered handler 
    (expected IQueryHandler<GetUserQuery, UserDto>)
  - Command 'CreateOrderCommand' has no registered handler 
    (expected ICommandHandler<CreateOrderCommand, Int32>)
  - StreamQuery 'GetOrdersStreamQuery' has no registered handler 
    (expected IStreamQueryHandler<GetOrdersStreamQuery, OrderDto>)

To fix this issue:
  1. Register exactly one handler for each query/command/stream query
  2. Remove duplicate handler registrations
  3. Remove unused message types from the scanned assemblies
  4. Set StartupValidation to None or Warn to allow startup despite these issues
```

## Performance Impact

Startup validation adds minimal overhead:

- **None:** 0ms
- **Warn:** ~50-100ms for 100 message types
- **FailFast:** ~50-100ms for 100 message types

The validation only runs once at startup and is well worth the cost for production safety.

## See Also

- [Configuration](Configuration) - Set validation mode
- [Getting Started](Getting-Started) - Initial setup
- [Best Practices](Best-Practices) - Configuration recommendations