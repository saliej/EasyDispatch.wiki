Notifications implement the pub/sub pattern, allowing multiple handlers to respond to a single event. They implement the `INotification` interface.

## Basic Notification

### 1. Define the Notification

```csharp
public record UserCreatedNotification(int UserId, string Name, string Email) : INotification;
```

### 2. Implement Handlers

Multiple handlers can subscribe to the same notification:

```csharp
// Handler 1: Send welcome email
public class SendWelcomeEmailHandler : INotificationHandler<UserCreatedNotification>
{
    private readonly IEmailService _emailService;

    public SendWelcomeEmailHandler(IEmailService emailService)
    {
        _emailService = emailService;
    }

    public async Task Handle(UserCreatedNotification notification, CancellationToken cancellationToken)
    {
        await _emailService.SendWelcomeEmailAsync(
            notification.Email,
            notification.Name,
            cancellationToken);
    }
}

// Handler 2: Log to audit trail
public class AuditUserCreationHandler : INotificationHandler<UserCreatedNotification>
{
    private readonly IAuditService _auditService;

    public AuditUserCreationHandler(IAuditService auditService)
    {
        _auditService = auditService;
    }

    public async Task Handle(UserCreatedNotification notification, CancellationToken cancellationToken)
    {
        await _auditService.LogAsync(
            $"User created: {notification.Name} (ID: {notification.UserId})",
            cancellationToken);
    }
}

// Handler 3: Update analytics
public class UpdateUserAnalyticsHandler : INotificationHandler<UserCreatedNotification>
{
    private readonly IAnalyticsService _analyticsService;

    public UpdateUserAnalyticsHandler(IAnalyticsService analyticsService)
    {
        _analyticsService = analyticsService;
    }

    public async Task Handle(UserCreatedNotification notification, CancellationToken cancellationToken)
    {
        await _analyticsService.TrackUserCreatedAsync(notification.UserId, cancellationToken);
    }
}
```

### 3. Publish the Notification

```csharp
var notification = new UserCreatedNotification(userId, "John Doe", "john@example.com");
await mediator.PublishAsync(notification, cancellationToken);
```

## Publish Strategies

Control how notifications are dispatched to handlers:

```csharp
// Configure globally
services.AddMediator(options =>
{
    options.NotificationPublishStrategy = NotificationPublishStrategy.ParallelWhenAll;
});

// Or override per-call
await mediator.PublishAsync(
    notification,
    NotificationPublishStrategy.ContinueOnException,
    cancellationToken);
```

### Strategy Options

#### 1. StopOnFirstException (Default)

Handlers execute sequentially. Stops immediately if a handler throws.

```csharp
await mediator.PublishAsync(notification, NotificationPublishStrategy.StopOnFirstException);
```

**Use when:** Order matters and you want to fail fast.

#### 2. ContinueOnException

Handlers execute sequentially. All handlers run even if one throws. Collects all exceptions into `AggregateException`.

```csharp
await mediator.PublishAsync(notification, NotificationPublishStrategy.ContinueOnException);
```

**Use when:** All handlers must run regardless of failures.

#### 3. ParallelWhenAll

Handlers execute in parallel. Waits for all to complete. Throws `AggregateException` if any fail.

```csharp
await mediator.PublishAsync(notification, NotificationPublishStrategy.ParallelWhenAll);
```

**Use when:** Handlers are independent and performance matters.

#### 4. ParallelNoWait

Handlers execute in parallel. Returns immediately without waiting. Exceptions are logged but not thrown.

```csharp
await mediator.PublishAsync(notification, NotificationPublishStrategy.ParallelNoWait);
```

**Use when:** Fire-and-forget scenarios. **Warning:** No guarantee handlers complete.

## Polymorphic Dispatch

Handlers for base types and interfaces are also invoked:

```csharp
// Base notification
public record DomainEvent(DateTime OccurredAt) : INotification;

// Derived notification
public record OrderPlacedEvent(DateTime OccurredAt, int OrderId) : DomainEvent(OccurredAt);

// Interface
public interface ITrackableEvent : INotification
{
    Guid TrackingId { get; }
}

public record PaymentProcessedEvent(Guid TrackingId, decimal Amount) 
    : INotification, ITrackableEvent;

// Handlers
public class DomainEventLogger : INotificationHandler<DomainEvent>
{
    public Task Handle(DomainEvent notification, CancellationToken cancellationToken)
    {
        Console.WriteLine($"Event occurred at {notification.OccurredAt}");
        return Task.CompletedTask;
    }
}

public class OrderPlacedHandler : INotificationHandler<OrderPlacedEvent>
{
    public Task Handle(OrderPlacedEvent notification, CancellationToken cancellationToken)
    {
        Console.WriteLine($"Order {notification.OrderId} placed");
        return Task.CompletedTask;
    }
}

public class TrackableEventHandler : INotificationHandler<ITrackableEvent>
{
    public Task Handle(ITrackableEvent notification, CancellationToken cancellationToken)
    {
        Console.WriteLine($"Tracking: {notification.TrackingId}");
        return Task.CompletedTask;
    }
}

// Publish
await mediator.PublishAsync(new OrderPlacedEvent(DateTime.UtcNow, 123));
// Invokes BOTH DomainEventLogger AND OrderPlacedHandler

await mediator.PublishAsync(new PaymentProcessedEvent(Guid.NewGuid(), 99.99m));
// Invokes TrackableEventHandler
```

## Domain Events Pattern

Use notifications to decouple domain logic:

```csharp
public class Order
{
    private readonly List<INotification> _domainEvents = new();
    public IReadOnlyList<INotification> DomainEvents => _domainEvents;

    public void Place()
    {
        // Business logic
        Status = OrderStatus.Placed;
        
        // Raise domain event
        _domainEvents.Add(new OrderPlacedEvent(Id, CustomerId, Total));
    }

    public void ClearDomainEvents() => _domainEvents.Clear();
}

// In your repository or unit of work
public async Task SaveChangesAsync(CancellationToken cancellationToken)
{
    // Save changes
    await _dbContext.SaveChangesAsync(cancellationToken);
    
    // Publish domain events
    var entities = _dbContext.ChangeTracker
        .Entries<Entity>()
        .Select(e => e.Entity)
        .Where(e => e.DomainEvents.Any());
    
    foreach (var entity in entities)
    {
        foreach (var domainEvent in entity.DomainEvents)
        {
            await _mediator.PublishAsync(domainEvent, cancellationToken);
        }
        entity.ClearDomainEvents();
    }
}
```

## Complex Notification Example

```csharp
public record OrderPlacedNotification(
    int OrderId,
    int CustomerId,
    List<OrderItem> Items,
    decimal Total,
    ShippingAddress ShippingAddress
) : INotification;

// Handler 1: Update inventory
public class UpdateInventoryHandler : INotificationHandler<OrderPlacedNotification>
{
    private readonly IInventoryService _inventoryService;

    public async Task Handle(OrderPlacedNotification notification, CancellationToken cancellationToken)
    {
        foreach (var item in notification.Items)
        {
            await _inventoryService.DecrementStockAsync(
                item.ProductId,
                item.Quantity,
                cancellationToken);
        }
    }
}

// Handler 2: Send confirmation email
public class SendOrderConfirmationHandler : INotificationHandler<OrderPlacedNotification>
{
    private readonly IEmailService _emailService;
    private readonly ICustomerRepository _customerRepository;

    public async Task Handle(OrderPlacedNotification notification, CancellationToken cancellationToken)
    {
        var customer = await _customerRepository.GetByIdAsync(
            notification.CustomerId,
            cancellationToken);
        
        await _emailService.SendOrderConfirmationAsync(
            customer.Email,
            notification.OrderId,
            notification.Items,
            notification.Total,
            cancellationToken);
    }
}

// Handler 3: Notify fulfillment service
public class NotifyFulfillmentHandler : INotificationHandler<OrderPlacedNotification>
{
    private readonly IFulfillmentService _fulfillmentService;

    public async Task Handle(OrderPlacedNotification notification, CancellationToken cancellationToken)
    {
        await _fulfillmentService.CreateShipmentAsync(
            notification.OrderId,
            notification.Items,
            notification.ShippingAddress,
            cancellationToken);
    }
}
```

## Error Handling

Different strategies handle errors differently:

```csharp
// StopOnFirstException - throws first exception
try
{
    await mediator.PublishAsync(notification, NotificationPublishStrategy.StopOnFirstException);
}
catch (Exception ex)
{
    // Handle single exception
}

// ContinueOnException - throws AggregateException
try
{
    await mediator.PublishAsync(notification, NotificationPublishStrategy.ContinueOnException);
}
catch (AggregateException ex)
{
    foreach (var innerEx in ex.InnerExceptions)
    {
        // Handle each exception
    }
}

// ParallelNoWait - exceptions are logged, not thrown
await mediator.PublishAsync(notification, NotificationPublishStrategy.ParallelNoWait);
// No exception handling needed (but check logs!)
```

## See Also

- [Commands](Commands) - Publish notifications after commands
- [Pipeline Behaviors](Pipeline-Behaviors) - Add logging to notifications
- [Configuration](Configuration) - Configure publish strategies