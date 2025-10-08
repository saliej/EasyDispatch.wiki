# Observability

EasyDispatch includes built-in OpenTelemetry support through `System.Diagnostics.Activity` for distributed tracing and observability.

## Activity Source

All EasyDispatch operations create activities under the `EasyDispatch` activity source:

```csharp
ActivitySource.Name = "EasyDispatch"
ActivitySource.Version = "1.0.6" // Assembly version
```

## Enable Tracing

### Configure OpenTelemetry

```csharp
using OpenTelemetry.Trace;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddOpenTelemetry()
    .WithTracing(tracing => tracing
        .AddSource("EasyDispatch")  // Listen to EasyDispatch activities
        .AddAspNetCoreInstrumentation()
        .AddHttpClientInstrumentation()
        .AddConsoleExporter()        // For development
        .AddOtlpExporter());         // For production (Jaeger, Zipkin, etc.)
```

### With Jaeger

```csharp
builder.Services.AddOpenTelemetry()
    .WithTracing(tracing => tracing
        .AddSource("EasyDispatch")
        .AddAspNetCoreInstrumentation()
        .AddJaegerExporter(options =>
        {
            options.AgentHost = "localhost";
            options.AgentPort = 6831;
        }));
```

### With Application Insights

```csharp
builder.Services.AddOpenTelemetry()
    .WithTracing(tracing => tracing
        .AddSource("EasyDispatch")
        .AddAspNetCoreInstrumentation()
        .AddAzureMonitorTraceExporter(options =>
        {
            options.ConnectionString = builder.Configuration["ApplicationInsights:ConnectionString"];
        }));
```

## Activity Tags

Each operation includes detailed tags:

### Common Tags

All operations include:

```
easydispatch.message_type    = "MyApp.Queries.GetUserQuery"
easydispatch.operation        = "Query" | "Command" | "Notification" | "StreamQuery"
easydispatch.handler_type     = "MyApp.Handlers.GetUserQueryHandler"
easydispatch.behavior_count   = "3"
```

### Query-Specific Tags

```
easydispatch.response_type    = "MyApp.DTOs.UserDto"
```

### Command-Specific Tags

```
easydispatch.response_type    = "System.Int32" | "void"
```

### Notification-Specific Tags

```
easydispatch.handler_count          = "3"
easydispatch.publish_strategy       = "ParallelWhenAll"
```

### Streaming Query Tags

```
easydispatch.result_type            = "MyApp.DTOs.OrderDto"
easydispatch.stream_item_count      = "1523"
```

## Activity Hierarchy

Activities create a hierarchical trace:

```
HTTP Request (ASP.NET Core)
└── MyApp.Queries.GetUserQuery (EasyDispatch)
    ├── Database Query (EF Core)
    └── Cache Lookup (StackExchange.Redis)
```

## Example: Query Execution

```json
{
  "name": "MyApp.Queries.GetUserQuery",
  "kind": "Internal",
  "startTime": "2025-01-15T10:30:00.000Z",
  "duration": "0:00:00.0234",
  "status": "Ok",
  "tags": {
    "easydispatch.message_type": "MyApp.Queries.GetUserQuery",
    "easydispatch.operation": "Query",
    "easydispatch.response_type": "MyApp.DTOs.UserDto",
    "easydispatch.handler_type": "MyApp.Handlers.GetUserQueryHandler",
    "easydispatch.behavior_count": "2"
  }
}
```

## Example: Command Execution

```json
{
  "name": "MyApp.Commands.CreateUserCommand",
  "kind": "Internal",
  "startTime": "2025-01-15T10:30:00.000Z",
  "duration": "0:00:00.1823",
  "status": "Ok",
  "tags": {
    "easydispatch.message_type": "MyApp.Commands.CreateUserCommand",
    "easydispatch.operation": "Command",
    "easydispatch.response_type": "System.Int32",
    "easydispatch.handler_type": "MyApp.Handlers.CreateUserCommandHandler",
    "easydispatch.behavior_count": "4"
  }
}
```

## Example: Notification with Multiple Handlers

```json
{
  "name": "MyApp.Events.UserCreatedNotification",
  "kind": "Internal",
  "startTime": "2025-01-15T10:30:00.500Z",
  "duration": "0:00:00.3456",
  "status": "Ok",
  "tags": {
    "easydispatch.message_type": "MyApp.Events.UserCreatedNotification",
    "easydispatch.operation": "Notification",
    "easydispatch.handler_count": "3",
    "easydispatch.publish_strategy": "ParallelWhenAll",
    "easydispatch.behavior_count": "1"
  }
}
```

## Error Tracking

Failed operations include exception details:

```json
{
  "name": "MyApp.Queries.GetUserQuery",
  "status": "Error",
  "statusDescription": "User with ID 999 not found",
  "events": [
    {
      "name": "exception",
      "timestamp": "2025-01-15T10:30:00.123Z",
      "attributes": {
        "exception.type": "MyApp.Exceptions.NotFoundException",
        "exception.message": "User with ID 999 not found",
        "exception.stacktrace": "..."
      }
    }
  ]
}
```

## Custom Activity Enrichment

Add custom tags to activities in behaviors:

```csharp
public class EnrichmentBehavior<TMessage, TResponse> : IPipelineBehavior<TMessage, TResponse>
{
    private readonly ICurrentUserService _currentUser;

    public async Task<TResponse> Handle(
        TMessage message,
        Func<Task<TResponse>> next,
        CancellationToken cancellationToken)
    {
        var activity = Activity.Current;
        
        if (activity != null)
        {
            // Add custom tags
            activity.SetTag("user.id", _currentUser.UserId);
            activity.SetTag("user.tenant", _currentUser.TenantId);
            activity.SetTag("message.size", JsonSerializer.Serialize(message).Length);
        }
        
        return await next();
    }
}
```

## Monitoring Dashboard Queries

### Average Handler Execution Time

```kusto
// Application Insights KQL
traces
| where customDimensions.["easydispatch.message_type"] != ""
| summarize avg(duration) by tostring(customDimensions.["easydispatch.message_type"])
| order by avg_duration desc
```

### Slowest Handlers

```kusto
traces
| where customDimensions.["easydispatch.operation"] != ""
| where duration > 1000  // More than 1 second
| project 
    timestamp,
    message_type = customDimensions.["easydispatch.message_type"],
    handler_type = customDimensions.["easydispatch.handler_type"],
    duration_ms = duration
| order by duration_ms desc
```

### Error Rate by Handler

```kusto
traces
| where customDimensions.["easydispatch.handler_type"] != ""
| summarize 
    total = count(),
    errors = countif(severityLevel >= 3)
    by handler = tostring(customDimensions.["easydispatch.handler_type"])
| extend error_rate = errors * 100.0 / total
| order by error_rate desc
```

### Notification Handler Performance

```kusto
traces
| where customDimensions.["easydispatch.operation"] == "Notification"
| summarize 
    avg_duration = avg(duration),
    avg_handlers = avg(toint(customDimensions.["easydispatch.handler_count"]))
    by notification = tostring(customDimensions.["easydispatch.message_type"])
```

## Logging Integration

Combine with structured logging:

```csharp
public class LoggingBehavior<TMessage, TResponse> : IPipelineBehavior<TMessage, TResponse>
{
    private readonly ILogger<LoggingBehavior<TMessage, TResponse>> _logger;

    public async Task<TResponse> Handle(
        TMessage message,
        Func<Task<TResponse>> next,
        CancellationToken cancellationToken)
    {
        var activity = Activity.Current;
        var traceId = activity?.TraceId.ToString();
        var spanId = activity?.SpanId.ToString();
        
        using (_logger.BeginScope(new Dictionary<string, object>
        {
            ["TraceId"] = traceId,
            ["SpanId"] = spanId,
            ["MessageType"] = typeof(TMessage).Name
        }))
        {
            _logger.LogInformation("Executing {MessageType}", typeof(TMessage).Name);
            
            var response = await next();
            
            _logger.LogInformation("Executed {MessageType}", typeof(TMessage).Name);
            
            return response;
        }
    }
}
```

## Metrics Collection

Create custom metrics based on activities:

```csharp
public class MetricsBehavior<TMessage, TResponse> : IPipelineBehavior<TMessage, TResponse>
{
    private readonly IMeterFactory _meterFactory;

    public async Task<TResponse> Handle(
        TMessage message,
        Func<Task<TResponse>> next,
        CancellationToken cancellationToken)
    {
        var meter = _meterFactory.Create("EasyDispatch");
        var counter = meter.CreateCounter<long>("easydispatch.handler.executions");
        var histogram = meter.CreateHistogram<double>("easydispatch.handler.duration");
        
        var stopwatch = Stopwatch.StartNew();
        
        try
        {
            var response = await next();
            
            stopwatch.Stop();
            
            counter.Add(1, new KeyValuePair<string, object>("message_type", typeof(TMessage).Name));
            histogram.Record(stopwatch.ElapsedMilliseconds, 
                new KeyValuePair<string, object>("message_type", typeof(TMessage).Name));
            
            return response;
        }
        catch
        {
            counter.Add(1, 
                new KeyValuePair<string, object>("message_type", typeof(TMessage).Name),
                new KeyValuePair<string, object>("status", "error"));
            throw;
        }
    }
}
```

## See Also

- [Pipeline Behaviors](Pipeline-Behaviors) - Add custom tracing
- [Configuration](Configuration) - Setup recommendations
- [Best Practices](Best-Practices) - Performance monitoring