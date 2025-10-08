# Core Concepts

EasyDispatch implements the Mediator pattern with CQRS (Command Query Responsibility Segregation) principles.

## Message Types

### Queries

Queries are **read operations** that return data without modifying state. They should be side-effect free.

```csharp
public record GetOrderQuery(int OrderId) : IQuery<OrderDto>;
```

Key characteristics:
- Always return a value
- Should not modify application state
- Can be cached
- Safe to retry

### Commands

Commands are **write operations** that modify state. They can optionally return a value.

```csharp
// Void command (no return value)
public record DeleteOrderCommand(int OrderId) : ICommand;

// Command with response
public record CreateOrderCommand(OrderData Data) : ICommand<int>;
```

Key characteristics:
- Modify application state
- May return a result (e.g., created entity ID)
- Should be idempotent when possible
- Not safe to retry without consideration

### Notifications

Notifications are **events** that can be handled by multiple handlers (pub/sub pattern).

```csharp
public record OrderCreatedNotification(int OrderId, decimal Total) : INotification;
```

Key characteristics:
- Zero or more handlers
- Fire-and-forget by default
- Useful for cross-cutting concerns
- Enable loose coupling between components

### Streaming Queries

Streaming queries return data incrementally using `IAsyncEnumerable<T>`, ideal for large datasets.

```csharp
public record GetOrdersStreamQuery(int PageSize) : IStreamQuery<OrderDto>;
```

Key characteristics:
- Memory efficient
- Process items as they arrive
- Can be filtered/transformed with LINQ
- Supports cancellation

## Handlers

Each message type has a corresponding handler interface:

| Message Type | Handler Interface |
|--------------|-------------------|
| `IQuery<TResponse>` | `IQueryHandler<TQuery, TResponse>` |
| `ICommand` | `ICommandHandler<TCommand>` |
| `ICommand<TResponse>` | `ICommandHandler<TCommand, TResponse>` |
| `INotification` | `INotificationHandler<TNotification>` |
| `IStreamQuery<TResult>` | `IStreamQueryHandler<TQuery, TResult>` |

### Handler Rules

- **Queries/Commands**: Exactly one handler per message type
- **Notifications**: Zero or more handlers per message type
- **Streaming Queries**: Exactly one handler per message type

## Pipeline Behaviors

Behaviors act as middleware around handler execution, enabling cross-cutting concerns:

```csharp
public class LoggingBehavior<TMessage, TResponse> : IPipelineBehavior<TMessage, TResponse>
{
    public async Task<TResponse> Handle(
        TMessage message,
        Func<Task<TResponse>> next,
        CancellationToken cancellationToken)
    {
        // Before handler execution
        Console.WriteLine($"Executing {typeof(TMessage).Name}");
        
        var response = await next();
        
        // After handler execution
        Console.WriteLine($"Executed {typeof(TMessage).Name}");
        
        return response;
    }
}
```

Common use cases:
- Logging and auditing
- Performance monitoring
- Validation
- Authorization
- Transaction management
- Caching

## Execution Flow

```
Client
  ↓
IMediator.SendAsync()
  ↓
Pipeline Behavior 1 (Before)
  ↓
Pipeline Behavior 2 (Before)
  ↓
Handler.Handle()
  ↓
Pipeline Behavior 2 (After)
  ↓
Pipeline Behavior 1 (After)
  ↓
Return Response
```

## Design Principles

1. **Separation of Concerns** - Business logic isolated in handlers
2. **Single Responsibility** - Each handler does one thing
3. **Dependency Inversion** - Depend on abstractions (interfaces)
4. **Open/Closed** - Extensible via behaviors without modifying handlers
5. **Explicit Dependencies** - Clear constructor injection

## Next Steps

- [Queries](Queries) - Detailed query documentation
- [Commands](Commands) - Detailed command documentation
- [Notifications](Notifications) - Detailed notification documentation
- [Pipeline Behaviors](Pipeline-Behaviors) - Cross-cutting concerns
