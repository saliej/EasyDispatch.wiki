## Basic Registration

### Scan Single Assembly

```csharp
services.AddMediator(typeof(Program).Assembly);
```

### Scan Multiple Assemblies

```csharp
services.AddMediator(
    typeof(Program).Assembly,
    typeof(Application.Handlers.SomeHandler).Assembly,
    typeof(Domain.Events.SomeEvent).Assembly
);
```

### Scan Calling Assembly

```csharp
// Automatically scans the assembly where AddMediator is called
services.AddMediator();
```

## Advanced Configuration

Use the options pattern for full control:

```csharp
services.AddMediator(options =>
{
    // Assemblies to scan
    options.Assemblies = new[]
    {
        typeof(Program).Assembly,
        typeof(Application.Handlers.SomeHandler).Assembly
    };
    
    // Handler lifetime (default: Scoped)
    options.HandlerLifetime = ServiceLifetime.Scoped;
    
    // Notification publish strategy (default: StopOnFirstException)
    options.NotificationPublishStrategy = NotificationPublishStrategy.ParallelWhenAll;
    
    // Startup validation (default: None)
    options.StartupValidation = StartupValidation.FailFast;
});
```

## Handler Lifetime

Control the service lifetime of handlers:

```csharp
services.AddMediator(options =>
{
    options.Assemblies = new[] { typeof(Program).Assembly };
    
    // Scoped (default) - new instance per HTTP request
    options.HandlerLifetime = ServiceLifetime.Scoped;
    
    // Transient - new instance per handler invocation
    // options.HandlerLifetime = ServiceLifetime.Transient;
    
    // Singleton - single instance for application lifetime
    // options.HandlerLifetime = ServiceLifetime.Singleton;
});
```

**Recommendation:** Use `Scoped` for most applications, especially when handlers use Entity Framework or other scoped services.

## Notification Publish Strategies

### StopOnFirstException (Default)

Handlers execute sequentially. Stops immediately if a handler throws.

```csharp
options.NotificationPublishStrategy = NotificationPublishStrategy.StopOnFirstException;
```

**Use when:** Order matters and you want fail-fast behavior.

### ContinueOnException

Handlers execute sequentially. All handlers run even if one throws. Collects exceptions into `AggregateException`.

```csharp
options.NotificationPublishStrategy = NotificationPublishStrategy.ContinueOnException;
```

**Use when:** All handlers must execute regardless of failures.

### ParallelWhenAll

Handlers execute in parallel. Waits for all to complete. Throws `AggregateException` if any fail.

```csharp
options.NotificationPublishStrategy = NotificationPublishStrategy.ParallelWhenAll;
```

**Use when:** Handlers are independent and performance matters.

### ParallelNoWait

Handlers execute in parallel. Returns immediately without waiting.

```csharp
options.NotificationPublishStrategy = NotificationPublishStrategy.ParallelNoWait;
```

**Use when:** Fire-and-forget scenarios. **Warning:** No guarantee handlers complete.

## Startup Validation

**NB: One or more Assemblies must be specified for the purpose of message type scanning**

### None (Default)

No validation. Handler resolution errors occur at runtime.

```csharp
options.StartupValidation = StartupValidation.None;
```

**Use when:** You prefer fast startup and accept runtime errors.

### Warn

Log warnings for missing or duplicate handlers. Application continues to run.

```csharp
options.StartupValidation = StartupValidation.Warn;
```

**Use when:** You want visibility into issues without failing startup.

### FailFast

Throw exception if any messages lack handlers or have duplicates. Application fails to start.

```csharp
options.StartupValidation = StartupValidation.FailFast;
```

**Use when:** You want to catch configuration issues early (recommended for production).

## Registering Behaviors

### Open Generic Behavior

Applies to all message types:

```csharp
services.AddMediator(typeof(Program).Assembly)
    .AddOpenBehavior(typeof(LoggingBehavior<,>))
    .AddOpenBehavior(typeof(ValidationBehavior<,>))
    .AddOpenBehavior(typeof(PerformanceBehavior<,>));
```

### Specific Behavior

Applies to a specific message and response type:

```csharp
services.AddMediator(typeof(Program).Assembly)
    .AddBehavior<CreateUserCommand, int, CustomValidationBehavior>();
```

### Behavior Instance

Register a singleton behavior instance:

```csharp
var cachingBehavior = new CachingBehavior<GetUserQuery, UserDto>(cache);

services.AddMediator(typeof(Program).Assembly)
    .AddBehavior(cachingBehavior);
```

### Stream Behaviors

Behaviors specific to streaming queries:

```csharp
services.AddMediator(typeof(Program).Assembly)
    .AddOpenStreamBehavior(typeof(StreamLoggingBehavior<,>))
    .AddStreamBehavior<GetOrdersStreamQuery, OrderDto, StreamFilterBehavior>();
```

## Behavior Order

Behaviors execute in registration order (FIFO):

```csharp
services.AddMediator(typeof(Program).Assembly)
    .AddOpenBehavior(typeof(LoggingBehavior<,>))       // Executes first
    .AddOpenBehavior(typeof(ValidationBehavior<,>))    // Then this
    .AddOpenBehavior(typeof(AuthorizationBehavior<,>)) // Then this
    .AddOpenBehavior(typeof(TransactionBehavior<,>))   // Then this
    .AddOpenBehavior(typeof(PerformanceBehavior<,>));  // Finally this
```

## Environment-Specific Configuration

Configure differently based on environment:

```csharp
services.AddMediator(options =>
{
    options.Assemblies = new[] { typeof(Program).Assembly };
    
    if (builder.Environment.IsDevelopment())
    {
        options.NotificationPublishStrategy = NotificationPublishStrategy.StopOnFirstException;
        options.StartupValidation = StartupValidation.Warn;
    }
    else if (builder.Environment.IsProduction())
    {
        options.NotificationPublishStrategy = NotificationPublishStrategy.ParallelWhenAll;
        options.StartupValidation = StartupValidation.FailFast;
    }
});
```

## Complete Example

```csharp
using Microsoft.Extensions.DependencyInjection;

var builder = WebApplication.CreateBuilder(args);

// Configure EasyDispatch
builder.Services.AddMediator(options =>
{
    // Scan assemblies
    options.Assemblies = new[]
    {
        typeof(Program).Assembly,
        typeof(Application.Queries.GetUserQuery).Assembly
    };
    
    // Handler lifetime
    options.HandlerLifetime = ServiceLifetime.Scoped;
    
    // Notification strategy
    options.NotificationPublishStrategy = NotificationPublishStrategy.ContinueOnException;
    
    // Startup validation
    options.StartupValidation = builder.Environment.IsProduction()
        ? StartupValidation.FailFast
        : StartupValidation.Warn;
})
// Add behaviors
.AddOpenBehavior(typeof(LoggingBehavior<,>))
.AddOpenBehavior(typeof(ValidationBehavior<,>))
.AddOpenBehavior(typeof(PerformanceBehavior<,>))
.AddOpenBehavior(typeof(TransactionBehavior<,>))
// Stream behaviors
.AddOpenStreamBehavior(typeof(StreamLoggingBehavior<,>));

var app = builder.Build();
```

## Manual Handler Registration

In some cases, you may want to register handlers manually:

```csharp
// Don't scan assemblies
services.AddSingleton<MediatorOptions>(new MediatorOptions());
services.AddScoped<IMediator, Mediator>();

// Manually register handlers
services.AddScoped<IQueryHandler<GetUserQuery, UserDto>, GetUserQueryHandler>();
services.AddScoped<ICommandHandler<CreateUserCommand, int>, CreateUserCommandHandler>();
services.AddScoped<INotificationHandler<UserCreatedNotification>, SendWelcomeEmailHandler>();
```

## Explicit Handler Types

Register specific handler types without assembly scanning:

```csharp
services.AddMediator(options =>
{
    options.HandlerTypes = new[]
    {
        typeof(GetUserQueryHandler),
        typeof(CreateUserCommandHandler),
        typeof(SendWelcomeEmailHandler)
    };
    
    // NB: StartupValidation requires assemblies to be specified for Message Type scanning!
    options.StartupValidation = StartupValidation.None;
});
```

## Testing Configuration

For integration tests, use simpler configuration:

```csharp
services.AddMediator(options =>
{
    options.Assemblies = new[] { typeof(TestAssemblyMarker).Assembly };
    options.HandlerLifetime = ServiceLifetime.Scoped;
    options.NotificationPublishStrategy = NotificationPublishStrategy.StopOnFirstException;
    options.StartupValidation = StartupValidation.FailFast; // Catch issues early
});
```

## Performance Considerations

### Handler Lifetime

- **Scoped:** Recommended for most scenarios. Aligns with Entity Framework and HTTP request lifetime.
- **Transient:** Higher memory overhead but ensures complete isolation.
- **Singleton:** Best performance but requires thread-safe handlers.

### Notification Strategy

- **Sequential (Stop/Continue):** More predictable but slower for I/O-bound handlers.
- **Parallel:** Better performance but requires thread-safe handlers.
- **NoWait:** Best performance but no error handling or completion guarantee.

## See Also

- [Getting Started](Getting-Started) - Basic setup
- [Pipeline Behaviors](Pipeline-Behaviors) - Register behaviors
- [Startup Validation](Startup-Validation) - Validate configuration
- [Best Practices](Best-Practices) - Configuration recommendations