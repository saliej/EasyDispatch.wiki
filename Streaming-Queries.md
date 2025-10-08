Streaming queries return results incrementally using `IAsyncEnumerable<T>`, ideal for large datasets that shouldn't be loaded into memory at once.

## Basic Streaming Query

### 1. Define the Query

```csharp
public record GetOrdersStreamQuery(int PageSize) : IStreamQuery<OrderDto>;
```

### 2. Implement the Handler

```csharp
public class GetOrdersStreamQueryHandler : IStreamQueryHandler<GetOrdersStreamQuery, OrderDto>
{
    private readonly IOrderRepository _repository;

    public GetOrdersStreamQueryHandler(IOrderRepository repository)
    {
        _repository = repository;
    }

    public async IAsyncEnumerable<OrderDto> Handle(
        GetOrdersStreamQuery query,
        [System.Runtime.CompilerServices.EnumeratorCancellation] CancellationToken cancellationToken)
    {
        var offset = 0;
        
        while (true)
        {
            cancellationToken.ThrowIfCancellationRequested();
            
            var orders = await _repository.GetPageAsync(
                offset,
                query.PageSize,
                cancellationToken);
            
            if (!orders.Any())
                break;
            
            foreach (var order in orders)
            {
                yield return new OrderDto(
                    order.Id,
                    order.CustomerId,
                    order.OrderDate,
                    order.Total);
            }
            
            offset += query.PageSize;
        }
    }
}
```

### 3. Consume the Stream

```csharp
var query = new GetOrdersStreamQuery(PageSize: 100);

await foreach (var order in mediator.StreamAsync(query, cancellationToken))
{
    Console.WriteLine($"Order {order.Id}: ${order.Total}");
    
    // Process each order as it arrives
    await ProcessOrderAsync(order);
}
```

## Database Streaming

Stream directly from database queries:

```csharp
public class GetCustomersStreamQueryHandler 
    : IStreamQueryHandler<GetCustomersStreamQuery, CustomerDto>
{
    private readonly IDbContext _dbContext;

    public async IAsyncEnumerable<CustomerDto> Handle(
        GetCustomersStreamQuery query,
        [System.Runtime.CompilerServices.EnumeratorCancellation] CancellationToken cancellationToken)
    {
        var queryable = _dbContext.Customers
            .Where(c => c.IsActive)
            .OrderBy(c => c.Id)
            .AsAsyncEnumerable();
        
        await foreach (var customer in queryable.WithCancellation(cancellationToken))
        {
            yield return new CustomerDto(
                customer.Id,
                customer.Name,
                customer.Email);
        }
    }
}
```

## File Processing

Stream large file processing:

```csharp
public record ProcessCsvFileQuery(string FilePath) : IStreamQuery<CsvRecord>;

public class ProcessCsvFileQueryHandler 
    : IStreamQueryHandler<ProcessCsvFileQuery, CsvRecord>
{
    public async IAsyncEnumerable<CsvRecord> Handle(
        ProcessCsvFileQuery query,
        [System.Runtime.CompilerServices.EnumeratorCancellation] CancellationToken cancellationToken)
    {
        using var reader = new StreamReader(query.FilePath);
        
        // Skip header
        await reader.ReadLineAsync();
        
        while (!reader.EndOfStream)
        {
            cancellationToken.ThrowIfCancellationRequested();
            
            var line = await reader.ReadLineAsync();
            if (string.IsNullOrWhiteSpace(line))
                continue;
            
            var parts = line.Split(',');
            
            yield return new CsvRecord(
                Id: int.Parse(parts[0]),
                Name: parts[1],
                Value: decimal.Parse(parts[2]));
        }
    }
}
```

## LINQ Operations

Apply LINQ operations to streams:

```csharp
var query = new GetOrdersStreamQuery(100);

// Filter
var largeOrders = mediator.StreamAsync(query)
    .Where(order => order.Total > 1000);

// Transform
var orderIds = mediator.StreamAsync(query)
    .Select(order => order.Id);

// Take first N
var firstTen = mediator.StreamAsync(query)
    .Take(10);

// Aggregate
var totalRevenue = await mediator.StreamAsync(query)
    .SumAsync(order => order.Total);

// Process filtered results
await foreach (var order in largeOrders.WithCancellation(cancellationToken))
{
    await ProcessLargeOrderAsync(order);
}
```

## Cancellation Support

Always support cancellation in streaming queries:

```csharp
public async IAsyncEnumerable<OrderDto> Handle(
    GetOrdersStreamQuery query,
    [System.Runtime.CompilerServices.EnumeratorCancellation] CancellationToken cancellationToken)
{
    var offset = 0;
    
    while (true)
    {
        // Check cancellation before expensive operations
        cancellationToken.ThrowIfCancellationRequested();
        
        var orders = await _repository.GetPageAsync(offset, query.PageSize, cancellationToken);
        
        if (!orders.Any())
            break;
        
        foreach (var order in orders)
        {
            // Check periodically during iteration
            cancellationToken.ThrowIfCancellationRequested();
            
            yield return MapToDto(order);
        }
        
        offset += query.PageSize;
    }
}

// Usage
var cts = new CancellationTokenSource(TimeSpan.FromSeconds(30));

try
{
    await foreach (var order in mediator.StreamAsync(query, cts.Token))
    {
        await ProcessOrderAsync(order);
    }
}
catch (OperationCanceledException)
{
    Console.WriteLine("Stream processing cancelled");
}
```

## Stream Pipeline Behaviors

Add behaviors specific to streaming queries:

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
        _logger.LogInformation("Starting stream: {QueryType}", typeof(TQuery).Name);
        
        var count = 0;
        await foreach (var item in next().WithCancellation(cancellationToken))
        {
            count++;
            if (count % 100 == 0)
            {
                _logger.LogDebug("Streamed {Count} items", count);
            }
            
            yield return item;
        }
        
        _logger.LogInformation("Completed stream: {QueryType}, Total: {Count}", 
            typeof(TQuery).Name, count);
    }
}

// Register
services.AddMediator(typeof(Program).Assembly)
    .AddOpenStreamBehavior(typeof(StreamLoggingBehavior<,>));
```

## Filtering Behavior

```csharp
public class StreamFilterBehavior<TQuery, TResult> 
    : IStreamPipelineBehavior<TQuery, TResult>
    where TResult : IFilterable
{
    public async IAsyncEnumerable<TResult> Handle(
        TQuery query,
        Func<IAsyncEnumerable<TResult>> next,
        [System.Runtime.CompilerServices.EnumeratorCancellation] CancellationToken cancellationToken)
    {
        await foreach (var item in next().WithCancellation(cancellationToken))
        {
            // Filter out items based on criteria
            if (item.ShouldInclude())
            {
                yield return item;
            }
        }
    }
}
```

## Batching Results

Process stream items in batches:

```csharp
public static async Task ProcessInBatchesAsync<T>(
    IAsyncEnumerable<T> stream,
    int batchSize,
    Func<List<T>, Task> processBatch,
    CancellationToken cancellationToken)
{
    var batch = new List<T>(batchSize);
    
    await foreach (var item in stream.WithCancellation(cancellationToken))
    {
        batch.Add(item);
        
        if (batch.Count >= batchSize)
        {
            await processBatch(batch);
            batch.Clear();
        }
    }
    
    // Process remaining items
    if (batch.Any())
    {
        await processBatch(batch);
    }
}

// Usage
await ProcessInBatchesAsync(
    mediator.StreamAsync(query),
    batchSize: 50,
    async batch => await BulkInsertAsync(batch),
    cancellationToken);
```

## Error Handling

Handle errors in streams:

```csharp
public async IAsyncEnumerable<OrderDto> Handle(
    GetOrdersStreamQuery query,
    [System.Runtime.CompilerServices.EnumeratorCancellation] CancellationToken cancellationToken)
{
    await foreach (var order in GetOrdersAsync(cancellationToken))
    {
        OrderDto? dto = null;
        
        try
        {
            dto = MapToDto(order);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Failed to map order {OrderId}", order.Id);
            continue; // Skip this item
        }
        
        if (dto != null)
        {
            yield return dto;
        }
    }
}
```

## See Also

- [Queries](Queries) - Regular queries for small datasets
- [Pipeline Behaviors](Pipeline-Behaviors) - Add stream behaviors
- [Best Practices](Best-Practices) - Performance optimization