# EasyDispatch

A lightweight, high-performance Mediator library for .NET focused on ease-of-use and implementing the CQRS pattern.

## Features

- **Simple API** - Minimal boilerplate, maximum productivity
- **CQRS Support** - Clean separation of queries, commands, and notifications
- **Streaming Queries** - Handle large datasets efficiently with `IAsyncEnumerable`
- **Pipeline Behaviors** - Add cross-cutting concerns like logging, validation, and performance monitoring
- **Polymorphic Dispatch** - Notifications can be handled by base class and interface handlers
- **Startup Validation** - Catch missing or duplicate handlers at application startup
- **OpenTelemetry Support** - Built-in Activity tracing for observability
- **High Performance** - Reflection caching and optimized execution paths

## Quick Start

### Installation

```bash
dotnet add package EasyDispatch
```

### Basic Setup

```csharp
using Microsoft.Extensions.DependencyInjection;

var services = new ServiceCollection();

// Register mediator and scan assembly for handlers
services.AddMediator(typeof(Program).Assembly);

var provider = services.BuildServiceProvider();
var mediator = provider.GetRequiredService<IMediator>();
```

### Define a Query

```csharp
public record GetUserQuery(int UserId) : IQuery<UserDto>;

public class GetUserQueryHandler : IQueryHandler<GetUserQuery, UserDto>
{
    public async Task<UserDto> Handle(GetUserQuery query, CancellationToken cancellationToken)
    {
        // Fetch and return user
        return new UserDto(query.UserId, "John Doe", "john@example.com");
    }
}
```

### Execute the Query

```csharp
var query = new GetUserQuery(42);
var user = await mediator.SendAsync(query);
```

## Documentation

- **[Getting Started](Getting-Started)** - Installation and basic setup
- **[Core Concepts](Core-Concepts)** - Queries, commands, and notifications
- **[Queries](Queries)** - Read operations that return data
- **[Commands](Commands)** - Write operations with optional responses
- **[Notifications](Notifications)** - Pub/sub event handling
- **[Streaming Queries](Streaming-Queries)** - Handle large datasets efficiently
- **[Pipeline Behaviors](Pipeline-Behaviors)** - Add middleware to the request pipeline
- **[Configuration](Configuration)** - Advanced configuration options
- **[Startup Validation](Startup-Validation)** - Validate handler registration at startup
- **[Observability](Observability)** - OpenTelemetry integration and tracing
- **[Best Practices](Best-Practices)** - Patterns and recommendations

## Requirements

- .NET 9.0 or later
- Microsoft.Extensions.DependencyInjection 9.0+

## License

MIT License - See LICENSE file for details