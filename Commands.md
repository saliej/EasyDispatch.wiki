Commands are write operations that modify application state. They implement either `ICommand` (void) or `ICommand<TResponse>` (with response).

## Void Command

Commands that don't need to return a value.

### 1. Define the Command

```csharp
public record DeleteUserCommand(int UserId) : ICommand;
```

### 2. Implement the Handler

```csharp
public class DeleteUserCommandHandler : ICommandHandler<DeleteUserCommand>
{
    private readonly IUserRepository _repository;
    private readonly IMediator _mediator;

    public DeleteUserCommandHandler(IUserRepository repository, IMediator mediator)
    {
        _repository = repository;
        _mediator = mediator;
    }

    public async Task Handle(DeleteUserCommand command, CancellationToken cancellationToken)
    {
        var user = await _repository.GetByIdAsync(command.UserId, cancellationToken);
        
        if (user == null)
            throw new NotFoundException($"User {command.UserId} not found");
        
        await _repository.DeleteAsync(user, cancellationToken);
        
        // Optionally publish a notification
        await _mediator.PublishAsync(
            new UserDeletedNotification(command.UserId), 
            cancellationToken);
    }
}
```

### 3. Execute the Command

```csharp
var command = new DeleteUserCommand(42);
await mediator.SendAsync(command, cancellationToken);
```

## Command with Response

Commands that return a value (typically an ID or result status).

### 1. Define the Command

```csharp
public record CreateUserCommand(
    string Name,
    string Email,
    string Password
) : ICommand<int>;  // Returns the new user ID
```

### 2. Implement the Handler

```csharp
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

    public async Task<int> Handle(CreateUserCommand command, CancellationToken cancellationToken)
    {
        var hashedPassword = _passwordHasher.Hash(command.Password);
        
        var user = new User
        {
            Name = command.Name,
            Email = command.Email,
            PasswordHash = hashedPassword
        };
        
        await _repository.AddAsync(user, cancellationToken);
        
        // Publish notification
        await _mediator.PublishAsync(
            new UserCreatedNotification(user.Id, user.Name), 
            cancellationToken);
        
        return user.Id;
    }
}
```

### 3. Execute the Command

```csharp
var command = new CreateUserCommand("John Doe", "john@example.com", "password123");
int newUserId = await mediator.SendAsync(command, cancellationToken);
```

## Complex Command Example

```csharp
public record PlaceOrderCommand(
    int CustomerId,
    List<OrderItemData> Items,
    ShippingAddress ShippingAddress
) : ICommand<OrderResult>;

public record OrderResult(int OrderId, decimal Total, DateTime EstimatedDelivery);

public class PlaceOrderCommandHandler : ICommandHandler<PlaceOrderCommand, OrderResult>
{
    private readonly IOrderRepository _orderRepository;
    private readonly IInventoryService _inventoryService;
    private readonly IShippingService _shippingService;
    private readonly IMediator _mediator;

    public PlaceOrderCommandHandler(
        IOrderRepository orderRepository,
        IInventoryService inventoryService,
        IShippingService shippingService,
        IMediator mediator)
    {
        _orderRepository = orderRepository;
        _inventoryService = inventoryService;
        _shippingService = shippingService;
        _mediator = mediator;
    }

    public async Task<OrderResult> Handle(
        PlaceOrderCommand command,
        CancellationToken cancellationToken)
    {
        // Validate inventory
        await _inventoryService.CheckAvailabilityAsync(command.Items, cancellationToken);
        
        // Calculate total
        var total = command.Items.Sum(item => item.Quantity * item.UnitPrice);
        
        // Create order
        var order = new Order
        {
            CustomerId = command.CustomerId,
            OrderDate = DateTime.UtcNow,
            Items = command.Items.Select(i => new OrderItem
            {
                ProductId = i.ProductId,
                Quantity = i.Quantity,
                UnitPrice = i.UnitPrice
            }).ToList(),
            ShippingAddress = command.ShippingAddress,
            Total = total
        };
        
        await _orderRepository.AddAsync(order, cancellationToken);
        
        // Reserve inventory
        await _inventoryService.ReserveItemsAsync(command.Items, cancellationToken);
        
        // Calculate delivery
        var estimatedDelivery = await _shippingService
            .CalculateDeliveryDateAsync(command.ShippingAddress, cancellationToken);
        
        // Publish notification
        await _mediator.PublishAsync(
            new OrderPlacedNotification(order.Id, command.CustomerId, total),
            cancellationToken);
        
        return new OrderResult(order.Id, total, estimatedDelivery);
    }
}
```

## See Also

- [Notifications](Notifications) - Publish events after commands
- [Pipeline Behaviors](Pipeline-Behaviors) - Add validation, transactions, etc.
- [Best Practices](Best-Practices) - Command design patterns