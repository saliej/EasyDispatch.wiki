# Getting Started

## Installation

Install EasyDispatch via NuGet:

```bash
dotnet add package EasyDispatch
```

Or via Package Manager Console:

```powershell
Install-Package EasyDispatch
```

## Basic Setup

### 1. Register the Mediator

In your `Program.cs` or `Startup.cs`:

```csharp
using Microsoft.Extensions.DependencyInjection;

var builder = WebApplication.CreateBuilder(args);

// Register mediator and scan the current assembly for handlers
builder.Services.AddMediator(typeof(Program).Assembly);

var app = builder.Build();
```

### 2. Define Your First Query

Create a query record and handler:

```csharp
// Query - represents a request for data
public record GetUserQuery(int UserId) : IQuery<UserDto>;

// Response
public record UserDto(int Id, string Name, string Email);

// Handler - implements the query logic
public class GetUserQueryHandler : IQueryHandler<GetUserQuery, UserDto>
{
    private readonly IUserRepository _repository;

    public GetUserQueryHandler(IUserRepository repository)
    {
        _repository = repository;
    }

    public async Task<UserDto> Handle(GetUserQuery query, CancellationToken cancellationToken)
    {
        var user = await _repository.GetByIdAsync(query.UserId);
        return new UserDto(user.Id, user.Name, user.Email);
    }
}
```

### 3. Use the Mediator

Inject `IMediator` and execute queries:

```csharp
public class UserController : ControllerBase
{
    private readonly IMediator _mediator;

    public UserController(IMediator mediator)
    {
        _mediator = mediator;
    }

    [HttpGet("{id}")]
    public async Task<ActionResult<UserDto>> GetUser(int id)
    {
        var query = new GetUserQuery(id);
        var user = await _mediator.SendAsync(query);
        return Ok(user);
    }
}
```

## Multiple Assemblies

To scan multiple assemblies for handlers:

```csharp
services.AddMediator(
    typeof(Program).Assembly,
    typeof(Application.Handlers.SomeHandler).Assembly
);
```

## Configuration Options

For advanced configuration:

```csharp
services.AddMediator(options =>
{
    options.Assemblies = new[] { typeof(Program).Assembly };
    options.HandlerLifetime = ServiceLifetime.Scoped;
    options.NotificationPublishStrategy = NotificationPublishStrategy.ParallelWhenAll;
    options.StartupValidation = StartupValidation.FailFast;
});
```

## Next Steps

- Learn about [Queries](Queries) for read operations
- Learn about [Commands](Commands) for write operations
- Learn about [Notifications](Notifications) for pub/sub scenarios
- Add [Pipeline Behaviors](Pipeline-Behaviors) for cross-cutting concerns