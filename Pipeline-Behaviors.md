Pipeline behaviors act as middleware around handler execution, enabling cross-cutting concerns like logging, validation, caching, and performance monitoring.

## Basic Behavior

Behaviors implement `IPipelineBehavior<TMessage, TResponse>`:

```csharp
public class LoggingBehavior<TMessage, TResponse> : IPipelineBehavior<TMessage, TResponse>
{
    private readonly ILogger<LoggingBehavior<TMessage, TResponse>> _logger;

    public LoggingBehavior(ILogger<LoggingBehavior<TMessage, TResponse>> logger)
    {
        _logger = logger;
    }

    public async Task<TResponse> Handle(
        TMessage message,
        Func<Task<TResponse>> next,
        CancellationToken cancellationToken)
    {
        var messageName = typeof(TMessage).Name;
        
        _logger.LogInformation("Handling {MessageName}", messageName);
        
        try
        {
            var response = await next();
            
            _logger.LogInformation("Handled {MessageName}", messageName);
            
            return response;
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error handling {MessageName}", messageName);
            throw;
        }
    }
}
```

### Register the Behavior

```csharp
// Open generic behavior (applies to all messages)
services.AddMediator(typeof(Program).Assembly)
    .AddOpenBehavior(typeof(LoggingBehavior<,>));

// Specific behavior (applies to specific message/response)
services.AddMediator(typeof(Program).Assembly)
    .AddBehavior<CreateUserCommand, int, ValidationBehavior>();

// Behavior instance
services.AddMediator(typeof(Program).Assembly)
    .AddBehavior(new CachingBehavior<GetUserQuery, UserDto>());
```

## Validation Behavior

Integrate with FluentValidation or custom validation:

```csharp
public class ValidationBehavior<TMessage, TResponse> : IPipelineBehavior<TMessage, TResponse>
{
    private readonly IEnumerable<IValidator<TMessage>> _validators;

    public ValidationBehavior(IEnumerable<IValidator<TMessage>> validators)
    {
        _validators = validators;
    }

    public async Task<TResponse> Handle(
        TMessage message,
        Func<Task<TResponse>> next,
        CancellationToken cancellationToken)
    {
        if (!_validators.Any())
            return await next();
        
        var context = new ValidationContext<TMessage>(message);
        
        var validationResults = await Task.WhenAll(
            _validators.Select(v => v.ValidateAsync(context, cancellationToken)));
        
        var failures = validationResults
            .SelectMany(r => r.Errors)
            .Where(f => f != null)
            .ToList();
        
        if (failures.Any())
            throw new ValidationException(failures);
        
        return await next();
    }
}

// Register
services.AddMediator(typeof(Program).Assembly)
    .AddOpenBehavior(typeof(ValidationBehavior<,>));
```

## Performance Monitoring

Track execution time:

```csharp
public class PerformanceBehavior<TMessage, TResponse> : IPipelineBehavior<TMessage, TResponse>
{
    private readonly ILogger<PerformanceBehavior<TMessage, TResponse>> _logger;
    private readonly Stopwatch _timer;

    public PerformanceBehavior(ILogger<PerformanceBehavior<TMessage, TResponse>> logger)
    {
        _logger = logger;
        _timer = new Stopwatch();
    }

    public async Task<TResponse> Handle(
        TMessage message,
        Func<Task<TResponse>> next,
        CancellationToken cancellationToken)
    {
        _timer.Start();
        
        var response = await next();
        
        _timer.Stop();
        
        var elapsedMilliseconds = _timer.ElapsedMilliseconds;
        
        if (elapsedMilliseconds > 500)
        {
            var messageName = typeof(TMessage).Name;
            _logger.LogWarning(
                "Long Running Request: {MessageName} ({ElapsedMilliseconds}ms)",
                messageName,
                elapsedMilliseconds);
        }
        
        return response;
    }
}
```

## Caching Behavior

Cache query results:

```csharp
public class CachingBehavior<TQuery, TResponse> : IPipelineBehavior<TQuery, TResponse>
    where TQuery : IQuery<TResponse>
{
    private readonly IMemoryCache _cache;
    private readonly ILogger<CachingBehavior<TQuery, TResponse>> _logger;

    public CachingBehavior(
        IMemoryCache cache,
        ILogger<CachingBehavior<TQuery, TResponse>> logger)
    {
        _cache = cache;
        _logger = logger;
    }

    public async Task<TResponse> Handle(
        TQuery query,
        Func<Task<TResponse>> next,
        CancellationToken cancellationToken)
    {
        var cacheKey = GenerateCacheKey(query);
        
        if (_cache.TryGetValue(cacheKey, out TResponse? cachedResponse))
        {
            _logger.LogDebug("Cache hit for {QueryType}", typeof(TQuery).Name);
            return cachedResponse!;
        }
        
        _logger.LogDebug("Cache miss for {QueryType}", typeof(TQuery).Name);
        
        var response = await next();
        
        var cacheOptions = new MemoryCacheEntryOptions
        {
            AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(5)
        };
        
        _cache.Set(cacheKey, response, cacheOptions);
        
        return response;
    }

    private static string GenerateCacheKey(TQuery query)
    {
        var json = JsonSerializer.Serialize(query);
        return $"{typeof(TQuery).FullName}:{json}";
    }
}
```

## Transaction Behavior

Wrap commands in database transactions:

```csharp
public class TransactionBehavior<TCommand, TResponse> : IPipelineBehavior<TCommand, TResponse>
    where TCommand : ICommand<TResponse>
{
    private readonly IDbContext _dbContext;
    private readonly ILogger<TransactionBehavior<TCommand, TResponse>> _logger;

    public TransactionBehavior(
        IDbContext dbContext,
        ILogger<TransactionBehavior<TCommand, TResponse>> logger)
    {
        _dbContext = dbContext;
        _logger = logger;
    }

    public async Task<TResponse> Handle(
        TCommand command,
        Func<Task<TResponse>> next,
        CancellationToken cancellationToken)
    {
        var commandName = typeof(TCommand).Name;
        
        _logger.LogInformation("Beginning transaction for {CommandName}", commandName);
        
        await using var transaction = await _dbContext.BeginTransactionAsync(cancellationToken);
        
        try
        {
            var response = await next();
            
            await transaction.CommitAsync(cancellationToken);
            
            _logger.LogInformation("Committed transaction for {CommandName}", commandName);
            
            return response;
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Rolling back transaction for {CommandName}", commandName);
            
            await transaction.RollbackAsync(cancellationToken);
            
            throw;
        }
    }
}
```

## Authorization Behavior

Check permissions before handler execution:

```csharp
public class AuthorizationBehavior<TMessage, TResponse> : IPipelineBehavior<TMessage, TResponse>
{
    private readonly ICurrentUserService _currentUser;
    private readonly IAuthorizationService _authorizationService;

    public AuthorizationBehavior(
        ICurrentUserService currentUser,
        IAuthorizationService authorizationService)
    {
        _currentUser = currentUser;
        _authorizationService = authorizationService;
    }

    public async Task<TResponse> Handle(
        TMessage message,
        Func<Task<TResponse>> next,
        CancellationToken cancellationToken)
    {
        var authorizeAttributes = message.GetType()
            .GetCustomAttributes<AuthorizeAttribute>()
            .ToList();
        
        if (!authorizeAttributes.Any())
            return await next();
        
        // Check authentication
        if (_currentUser.UserId == null)
            throw new UnauthorizedException();
        
        // Check authorization
        foreach (var attribute in authorizeAttributes)
        {
            var authorized = await _authorizationService.AuthorizeAsync(
                _currentUser,
                message,
                attribute.Policy);
            
            if (!authorized)
                throw new ForbiddenException();
        }
        
        return await next();
    }
}

// Usage
[Authorize(Policy = "AdminOnly")]
public record DeleteUserCommand(int UserId) : ICommand;
```

## Retry Behavior

Automatically retry failed operations:

```csharp
public class RetryBehavior<TMessage, TResponse> : IPipelineBehavior<TMessage, TResponse>
{
    private readonly ILogger<RetryBehavior<TMessage, TResponse>> _logger;

    public RetryBehavior(ILogger<RetryBehavior<TMessage, TResponse>> logger)
    {
        _logger = logger;
    }

    public async Task<TResponse> Handle(
        TMessage message,
        Func<Task<TResponse>> next,
        CancellationToken cancellationToken)
    {
        var maxRetries = 3;
        var delay = TimeSpan.FromMilliseconds(100);
        
        for (int attempt = 1; attempt <= maxRetries; attempt++)
        {
            try
            {
                return await next();
            }
            catch (Exception ex) when (attempt < maxRetries && IsTransient(ex))
            {
                _logger.LogWarning(
                    ex,
                    "Attempt {Attempt} failed for {MessageName}. Retrying...",
                    attempt,
                    typeof(TMessage).Name);
                
                await Task.Delay(delay * attempt, cancellationToken);
            }
        }
        
        return await next(); // Final attempt
    }

    private static bool IsTransient(Exception ex)
    {
        return ex is TimeoutException
            || ex is HttpRequestException
            || (ex is SqlException sqlEx && IsTransientSqlError(sqlEx));
    }

    private static bool IsTransientSqlError(SqlException ex)
    {
        // SQL Server transient error codes
        var transientErrors = new[] { -1, -2, 1205, 49918, 49919, 49920, 4060 };
        return transientErrors.Contains(ex.Number);
    }
}
```

## Stream Behaviors

Behaviors for streaming queries:

```csharp
public class StreamLoggingBehavior<TQuery, TResult> 
    : IStreamPipelineBehavior<TQuery, TResult>
{
    private readonly ILogger<StreamLoggingBehavior<TQuery, TResult>> _logger;

    public async IAsyncEnumerable<TResult> Handle(
        TQuery query,
        Func<IAsyncEnumerable<TResult>> next,
        [System.Runtime.CompilerServices.EnumeratorCancellation] CancellationToken cancellationToken)
    {
        var queryName = typeof(TQuery).Name;
        
        _logger.LogInformation("Starting stream: {QueryName}", queryName);
        
        var count = 0;
        await foreach (var item in next().WithCancellation(cancellationToken))
        {
            count++;
            yield return item;
        }
        
        _logger.LogInformation("Completed stream: {QueryName}, Items: {Count}", queryName, count);
    }
}

// Register
services.AddMediator(typeof(Program).Assembly)
    .AddOpenStreamBehavior(typeof(StreamLoggingBehavior<,>));
```

## Behavior Execution Order

Behaviors execute in registration order (FIFO):

```csharp
services.AddMediator(typeof(Program).Assembly)
    .AddOpenBehavior(typeof(LoggingBehavior<,>))       // 1. Executes first
    .AddOpenBehavior(typeof(ValidationBehavior<,>))    // 2. Then validation
    .AddOpenBehavior(typeof(AuthorizationBehavior<,>)) // 3. Then authorization
    .AddOpenBehavior(typeof(TransactionBehavior<,>))   // 4. Then transaction
    .AddOpenBehavior(typeof(PerformanceBehavior<,>));  // 5. Finally performance
```

Execution flow:
```
Request
  ↓
Logging (Before)
  ↓
Validation (Before)
  ↓
Authorization (Before)
  ↓
Transaction (Begin)
  ↓
Performance (Start Timer)
  ↓
Handler
  ↓
Performance (Stop Timer)
  ↓
Transaction (Commit)
  ↓
Authorization (After)
  ↓
Validation (After)
  ↓
Logging (After)
  ↓
Response
```

## Common Patterns

### Conditional Behavior

Only apply behavior to certain message types:

```csharp
public class CachingBehavior<TMessage, TResponse> : IPipelineBehavior<TMessage, TResponse>
{
    public async Task<TResponse> Handle(
        TMessage message,
        Func<Task<TResponse>> next,
        CancellationToken cancellationToken)
    {
        // Only cache queries
        if (message is not IQuery<TResponse>)
            return await next();
        
        // Caching logic...
    }
}
```

### Attribute-Based Behavior

Use attributes to control behavior:

```csharp
[AttributeUsage(AttributeTargets.Class)]
public class NoCacheAttribute : Attribute { }

public class CachingBehavior<TMessage, TResponse> : IPipelineBehavior<TMessage, TResponse>
{
    public async Task<TResponse> Handle(
        TMessage message,
        Func<Task<TResponse>> next,
        CancellationToken cancellationToken)
    {
        // Skip caching if attribute present
        if (typeof(TMessage).GetCustomAttribute<NoCacheAttribute>() != null)
            return await next();
        
        // Caching logic...
    }
}

// Usage
[NoCache]
public record GetRealTimeDataQuery() : IQuery<RealtimeData>;
```

## Testing Behaviors

```csharp
[Fact]
public async Task LoggingBehavior_LogsExecution()
{
    // Arrange
    var logger = Substitute.For<ILogger<LoggingBehavior<TestQuery, string>>>();
    var behavior = new LoggingBehavior<TestQuery, string>(logger);
    var query = new TestQuery();
    Func<Task<string>> next = () => Task.FromResult("result");
    
    // Act
    await behavior.Handle(query, next, CancellationToken.None);
    
    // Assert
    logger.Received(1).LogInformation(Arg.Is<string>(s => s.Contains("Handling")));
    logger.Received(1).LogInformation(Arg.Is<string>(s => s.Contains("Handled")));
}
```

## See Also

- [Configuration](Configuration) - Register behaviors
- [Best Practices](Best-Practices) - Behavior patterns
- [Observability](Observability) - Built-in tracing