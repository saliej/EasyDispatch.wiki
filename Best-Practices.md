## Message Design

### Use Records for Immutability

```csharp
// Good - Immutable record
public record GetUserQuery(int UserId) : IQuery<UserDto>;

// Bad - Mutable class
public class GetUserQuery : IQuery<UserDto>
{
    public int UserId { get; set; }
}
```

### Use Descriptive Names

```csharp
// Good - Clear intent
public record GetActiveCustomersQuery() : IQuery<List<CustomerDto>>;
public record ArchiveOrderCommand(int OrderId) : ICommand;
public record UserPasswordChangedNotification(int UserId) : INotification;

// Bad - Vague names
public record GetDataQuery() : IQuery<List<object>>;
public record DoStuffCommand() : ICommand;
public record EventNotification() : INotification;
```

### Notification Naming Convention

Use past tense for notifications (they represent events that occurred):

```csharp
// Good
public record UserCreatedNotification(int UserId, string Name) : INotification;
public record OrderShippedNotification(int OrderId) : INotification;
public record PaymentProcessedNotification(decimal Amount) : INotification;

// Bad
public record CreateUserNotification(int UserId) : INotification;
public record ShipOrderNotification(int OrderId) : INotification;
```

## Handler Design

### Single Responsibility

Each handler should do one thing:

```csharp
// Good - Focused responsibility
public class GetUserQueryHandler : IQueryHandler<GetUserQuery, UserDto>
{
    private readonly IUserRepository _repository;

    public async Task<UserDto> Handle(GetUserQuery query, CancellationToken cancellationToken)
    {
        var user = await _repository.GetByIdAsync(query.UserId, cancellationToken);
        return MapToDto(user);
    }
}

// Bad - Too many responsibilities
public class GetUserQueryHandler : IQueryHandler<GetUserQuery, UserDto>
{
    public async Task<UserDto> Handle(GetUserQuery query, CancellationToken cancellationToken)
    {
        var user = await GetUserFromDatabase();
        await LogAccess();
        await UpdateAnalytics();
        await CheckPermissions();
        await SendNotification();
        return user;
    }
}
```

### Constructor Injection

Use constructor injection for dependencies:

```csharp
// Good
public class CreateUserCommandHandler : ICommandHandler<CreateUserCommand, int>
{
    private readonly IUserRepository _repository;
    private readonly IPasswordHasher _passwordHasher;
    private readonly IMediator _mediator;

    public CreateUserCommandHandler(
        IUserRepository repository,
        IPasswordHasher passwordHasher,
        IMediator mediator)
    {
        _repository = repository;
        _passwordHasher = passwordHasher;
        _mediator = mediator;
    }
}

// Bad - Service locator anti-pattern
public class CreateUserCommandHandler : ICommandHandler<CreateUserCommand, int>
{
    private readonly IServiceProvider _serviceProvider;

    public async Task<int> Handle(CreateUserCommand command, CancellationToken ct)
    {
        var repository = _serviceProvider.GetService<IUserRepository>();
    }
}
```

### Return DTOs, Not Entities

```csharp
// Good - Return DTO
public record UserDto(int Id, string Name, string Email);

public class GetUserQueryHandler : IQueryHandler<GetUserQuery, UserDto>
{
    public async Task<UserDto> Handle(GetUserQuery query, CancellationToken ct)
    {
        var user = await _repository.GetByIdAsync(query.UserId, ct);
        return new UserDto(user.Id, user.Name, user.Email);
    }
}

// Bad - Return entity with navigation properties
public class GetUserQueryHandler : IQueryHandler<GetUserQuery, User>
{
    public async Task<User> Handle(GetUserQuery query, CancellationToken ct)
    {
        return await _repository.GetByIdAsync(query.UserId, ct);
    }
}
```

### Always Use CancellationToken

```csharp
// Good
public async Task<UserDto> Handle(GetUserQuery query, CancellationToken cancellationToken)
{
    var user = await _repository.GetByIdAsync(query.UserId, cancellationToken);
    var orders = await _orderRepository.GetByUserIdAsync(query.UserId, cancellationToken);
    return MapToDto(user, orders);
}

// Bad
public async Task<UserDto> Handle(GetUserQuery query, CancellationToken cancellationToken)
{
    var user = await _repository.GetByIdAsync(query.UserId); // Missing cancellationToken
    return MapToDto(user);
}
```

## Command Patterns

### Limit return types from Commands to Ids

```csharp
// Good - returns the User Id
public class CreateUserCommandHandler : ICommandHandler<CreateUserCommand, Guid>
{
    private readonly IMediator _mediator;

    public async Task<Guid> Handle(CreateUserCommand command, CancellationToken ct)
    {
        var user = new User { Id = Guid.New(), Name = command.Name, Email = command.Email };
        await _repository.AddAsync(user, ct);
        
        return user.Id;
    }
}

// Bad - returns a DTO
public class CreateUserCommandHandler : ICommandHandler<CreateUserCommand, User>
{
    private readonly IMediator _mediator;

    public async Task<User> Handle(CreateUserCommand command, CancellationToken ct)
    {
        var user = new User { Id = Guid.New(), Name = command.Name, Email = command.Email };
        await _repository.AddAsync(user, ct);
        
        return user;
    }
}

// Alternative - provide the Id in the Creation Command
public class CreateUserCommandHandler : ICommandHandler<CreateUserCommand>
{
    private readonly IMediator _mediator;

    public async Task  Handle(CreateUserCommand command, CancellationToken ct)
    {
        // The expected User Id is part of the command
        var user = new User { Id = command.UserId, Name = command.Name, Email = command.Email };
        await _repository.AddAsync(user, ct);

        // Nothing returned
    }
}
```

## Query Patterns

### Keep Queries Side-Effect Free

```csharp
// Good - No side effects
public class GetUserQueryHandler : IQueryHandler<GetUserQuery, UserDto>
{
    public async Task<UserDto> Handle(GetUserQuery query, CancellationToken ct)
    {
        var user = await _repository.GetByIdAsync(query.UserId, ct);
        return new UserDto(user.Id, user.Name, user.Email);
    }
}

// Bad - Side effects in query
public class GetUserQueryHandler : IQueryHandler<GetUserQuery, UserDto>
{
    public async Task<UserDto> Handle(GetUserQuery query, CancellationToken ct)
    {
        var user = await _repository.GetByIdAsync(query.UserId, ct);
        
        // Side effects - should be in a command or notification handler
        await _analyticsService.TrackUserView(query.UserId);
        user.LastAccessedAt = DateTime.UtcNow;
        await _repository.UpdateAsync(user, ct);
        
        return new UserDto(user.Id, user.Name, user.Email);
    }
}
```

### Use Streaming for Large Datasets

```csharp
// Good - Stream large datasets
public record GetAllOrdersStreamQuery() : IStreamQuery<OrderDto>;

public class GetAllOrdersStreamQueryHandler 
    : IStreamQueryHandler<GetAllOrdersStreamQuery, OrderDto>
{
    public async IAsyncEnumerable<OrderDto> Handle(
        GetAllOrdersStreamQuery query,
        [EnumeratorCancellation] CancellationToken ct)
    {
        await foreach (var order in _repository.StreamAllAsync(ct))
        {
            yield return MapToDto(order);
        }
    }
}

// Bad - Load everything into memory
public record GetAllOrdersQuery() : IQuery<List<OrderDto>>;

public class GetAllOrdersQueryHandler : IQueryHandler<GetAllOrdersQuery, List<OrderDto>>
{
    public async Task<List<OrderDto>> Handle(GetAllOrdersQuery query, CancellationToken ct)
    {
        // Loads all orders into memory - could be thousands
        var orders = await _repository.GetAllAsync(ct);
        return orders.Select(MapToDto).ToList();
    }
}
```

## Notification Patterns

### Use Appropriate Publish Strategy

```csharp
// Sequential - Order matters
options.NotificationPublishStrategy = NotificationPublishStrategy.StopOnFirstException;

// Parallel - Independent handlers, performance matters
options.NotificationPublishStrategy = NotificationPublishStrategy.ParallelWhenAll;

// Fire and forget - Not critical
options.NotificationPublishStrategy = NotificationPublishStrategy.ParallelNoWait;
```

### Handle Notification Failures Gracefully

```csharp
// Use ContinueOnException to ensure all handlers run
public class SendWelcomeEmailHandler : INotificationHandler<UserCreatedNotification>
{
    public async Task Handle(UserCreatedNotification notification, CancellationToken ct)
    {
        try
        {
            await _emailService.SendAsync(notification.Email, ct);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Failed to send welcome email to {UserId}", notification.UserId);
            // Don't throw - allow other handlers to execute
        }
    }
}
```

## Behavior Patterns

### Order Behaviors Correctly

```csharp
services.AddMediator(typeof(Program).Assembly)
    .AddOpenBehavior(typeof(LoggingBehavior<,>))       // 1. Logging (outermost)
    .AddOpenBehavior(typeof(ValidationBehavior<,>))    // 2. Validate early
    .AddOpenBehavior(typeof(AuthorizationBehavior<,>)) // 3. Check permissions
    .AddOpenBehavior(typeof(TransactionBehavior<,>))   // 4. Start transaction
    .AddOpenBehavior(typeof(PerformanceBehavior<,>));  // 5. Measure (innermost)
```

### Keep Behaviors Focused

```csharp
// Good - Single concern
public class PerformanceBehavior<TMessage, TResponse> : IPipelineBehavior<TMessage, TResponse>
{
    public async Task<TResponse> Handle(
        TMessage message,
        Func<Task<TResponse>> next,
        CancellationToken ct)
    {
        var sw = Stopwatch.StartNew();
        var response = await next();
        sw.Stop();
        
        if (sw.ElapsedMilliseconds > 500)
            _logger.LogWarning("Slow handler: {Message} took {Ms}ms", 
                typeof(TMessage).Name, sw.ElapsedMilliseconds);
        
        return response;
    }
}

// Bad - Multiple concerns
public class EverythingBehavior<TMessage, TResponse> : IPipelineBehavior<TMessage, TResponse>
{
    public async Task<TResponse> Handle(
        TMessage message,
        Func<Task<TResponse>> next,
        CancellationToken ct)
    {
        // Logging
        _logger.LogInformation("Starting");
        
        // Validation
        Validate(message);
        
        // Performance tracking
        var sw = Stopwatch.StartNew();
        
        // Caching
        if (_cache.TryGet(message, out var cached))
            return cached;
        
        // Transaction
        using var tx = await _db.BeginTransactionAsync();
        var response = await next();
        await tx.CommitAsync();
        
        // Everything in one behavior - too complex!
        return response;
    }
}
```

## Configuration

### Use FailFast in Production

```csharp
services.AddMediator(options =>
{
    options.Assemblies = new[] { typeof(Program).Assembly };
    options.StartupValidation = builder.Environment.IsProduction()
        ? StartupValidation.FailFast   // Catch issues at startup
        : StartupValidation.Warn;       // Allow dev flexibility
});
```

### Use Scoped Lifetime for Handlers

```csharp
// Good - Scoped (default)
options.HandlerLifetime = ServiceLifetime.Scoped;

// Avoid Singleton unless handlers are stateless and thread-safe
// options.HandlerLifetime = ServiceLifetime.Singleton;
```

## See Also

- [Core Concepts](Core-Concepts) - Understand the patterns
- [Configuration](Configuration) - Setup recommendations
- [Startup Validation](Startup-Validation) - Catch issues early