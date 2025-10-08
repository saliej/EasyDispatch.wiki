# Queries

Queries are read operations that fetch data without modifying state. They implement the `IQuery<TResponse>` interface.

## Basic Query

### 1. Define the Query

```csharp
public record GetUserQuery(int UserId) : IQuery<UserDto>;

public record UserDto(int Id, string Name, string Email);
```

### 2. Implement the Handler

```csharp
public class GetUserQueryHandler : IQueryHandler<GetUserQuery, UserDto>
{
    private readonly IUserRepository _repository;

    public GetUserQueryHandler(IUserRepository repository)
    {
        _repository = repository;
    }

    public async Task<UserDto> Handle(GetUserQuery query, CancellationToken cancellationToken)
    {
        var user = await _repository.GetByIdAsync(query.UserId, cancellationToken);
        
        if (user == null)
            throw new NotFoundException($"User {query.UserId} not found");
        
        return new UserDto(user.Id, user.Name, user.Email);
    }
}
```

### 3. Execute the Query

```csharp
var query = new GetUserQuery(42);
var user = await mediator.SendAsync(query, cancellationToken);
```

## Query with Multiple Parameters

```csharp
public record SearchUsersQuery(
    string SearchTerm,
    int Page,
    int PageSize,
    string SortBy
) : IQuery<PagedResult<UserDto>>;

public class SearchUsersQueryHandler : IQueryHandler<SearchUsersQuery, PagedResult<UserDto>>
{
    private readonly IUserRepository _repository;

    public SearchUsersQueryHandler(IUserRepository repository)
    {
        _repository = repository;
    }

    public async Task<PagedResult<UserDto>> Handle(
        SearchUsersQuery query, 
        CancellationToken cancellationToken)
    {
        var users = await _repository.SearchAsync(
            query.SearchTerm,
            query.Page,
            query.PageSize,
            query.SortBy,
            cancellationToken);
        
        return new PagedResult<UserDto>(
            users.Items.Select(u => new UserDto(u.Id, u.Name, u.Email)),
            users.TotalCount,
            query.Page,
            query.PageSize
        );
    }
}
```

## Complex Query with Joins

```csharp
public record GetOrderDetailsQuery(int OrderId) : IQuery<OrderDetailsDto>;

public record OrderDetailsDto(
    int OrderId,
    DateTime OrderDate,
    CustomerDto Customer,
    List<OrderItemDto> Items,
    decimal Total
);

public class GetOrderDetailsQueryHandler 
    : IQueryHandler<GetOrderDetailsQuery, OrderDetailsDto>
{
    private readonly IOrderRepository _orderRepository;
    private readonly ICustomerRepository _customerRepository;

    public GetOrderDetailsQueryHandler(
        IOrderRepository orderRepository,
        ICustomerRepository customerRepository)
    {
        _orderRepository = orderRepository;
        _customerRepository = customerRepository;
    }

    public async Task<OrderDetailsDto> Handle(
        GetOrderDetailsQuery query,
        CancellationToken cancellationToken)
    {
        var order = await _orderRepository.GetByIdAsync(query.OrderId, cancellationToken);
        var customer = await _customerRepository.GetByIdAsync(order.CustomerId, cancellationToken);
        
        return new OrderDetailsDto(
            order.Id,
            order.OrderDate,
            new CustomerDto(customer.Id, customer.Name),
            order.Items.Select(i => new OrderItemDto(i.ProductId, i.Quantity, i.Price)).ToList(),
            order.Items.Sum(i => i.Quantity * i.Price)
        );
    }
}
```

## See Also

- [Streaming Queries](Streaming-Queries) - For large datasets
- [Pipeline Behaviors](Pipeline-Behaviors) - Add caching, logging, etc.
- [Configuration](Configuration) - Handler lifetime and more