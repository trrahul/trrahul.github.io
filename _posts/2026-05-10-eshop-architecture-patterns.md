---
layout: post
title: eShop Architecture Patterns
description: How the services in Microsoft's eShop reference application are organised and how they communicate, followed through the placing of an order.
date: 2026-05-10 13:08:07 +05:30
categories: [Study]
tags: [csharp, design]
mermaid: true
---

[eShop](https://github.com/dotnet/eShop) is Microsoft's reference implementation of an e-commerce application built using .NET. The application consists of several services, each responsible for a different part of the system, such as maintaining the product catalogue, managing shopping carts and processing orders.

I went through the source code to understand how these services are organised, how they communicate with one another, and how some of the commonly discussed architecture patterns are implemented in practice. Placing an order is a particularly useful example because it involves several services and brings together much of the architecture used throughout the application.

## 1. Orchestration with .NET Aspire

Source: [`src/eShop.AppHost/Program.cs`](https://github.com/dotnet/eShop/blob/9b4f9434f46fdc5c1a6e9e936af2868340cdbc48/src/eShop.AppHost/Program.cs)

The AppHost project is a good place to start when exploring the application because it describes the services that make up eShop and the infrastructure they depend on. Rather than requiring each service to be configured and started independently during development, eShop uses .NET Aspire to manage these dependencies.

The following portion of the AppHost declares the Redis, RabbitMQ and PostgreSQL instances used by the application.

```csharp
var redis = builder.AddRedis("redis");

var rabbitMq = builder.AddRabbitMQ("eventbus")
    .WithLifetime(ContainerLifetime.Persistent);

var postgres = builder.AddPostgres("postgres")
    .WithImage("ankane/pgvector")
    .WithImageTag("latest")
    .WithLifetime(ContainerLifetime.Persistent);

var catalogDb = postgres.AddDatabase("catalogdb");
var identityDb = postgres.AddDatabase("identitydb");
var orderDb = postgres.AddDatabase("orderingdb");
var webhooksDb = postgres.AddDatabase("webhooksdb");
```

Although several services use PostgreSQL, each has its own database. The catalogue service, for example, does not need to know how orders are stored, and the ordering service does not query the catalogue database directly. This is an example of the database-per-service pattern, even though the databases in this configuration are hosted on the same PostgreSQL instance.

Once the infrastructure has been declared, each application service can specify which of these resources it needs.

```csharp
var basketApi = builder.AddProject<Projects.Basket_API>("basket-api")
    .WithReference(redis)
    .WithReference(rabbitMq)
    .WaitFor(rabbitMq)
    .WithEnvironment("Identity__Url", identityEndpoint);
```

The Basket API depends on Redis for storing shopping carts and RabbitMQ for receiving integration events. By declaring these dependencies through `WithReference()`, the application allows Aspire to provide the appropriate connection information to the service. The call to `WaitFor(rabbitMq)` also instructs Aspire to wait for RabbitMQ to become ready before starting the Basket API.

Aspire takes care of starting the containers, supplying configuration through environment variables and making services discoverable by name. It also provides a dashboard from which we can examine the logs, traces, metrics and health of the individual services. This is particularly useful during development because investigating a request may involve looking at the behaviour of several services rather than a single application.

There is also a shared project called [`eShop.ServiceDefaults`](https://github.com/dotnet/eShop/blob/9b4f9434f46fdc5c1a6e9e936af2868340cdbc48/src/eShop.ServiceDefaults/Extensions.cs), which contains configuration that would otherwise have to be repeated across the services. Most services call `AddServiceDefaults()` to configure OpenTelemetry, health checks, service discovery and resilience for outgoing HTTP requests. The Basket API and OrderProcessor use `AddBasicServiceDefaults()` instead, which includes telemetry and health checks without the additional HTTP client configuration they do not require.

{% include diagram.html name="eshop-aspire-orchestration" alt="Aspire AppHost wiring: WebApp and services reference shared infrastructure (RabbitMQ, Redis) and per-service PostgreSQL databases" %}

## 2. Communication between services

There are three principal forms of communication used in eShop: HTTP APIs, gRPC and asynchronous messages sent through RabbitMQ. The appropriate mechanism depends largely on whether the caller needs an immediate result and how the services are expected to interact with one another.

### HTTP APIs

The catalogue and ordering services expose HTTP APIs. These are useful for operations where the caller needs a response before it can continue, such as retrieving a list of products or displaying the details of an existing order.

For example, when a customer opens the product catalogue, the Blazor web application retrieves the relevant information from the Catalogue API, which in turn queries its PostgreSQL database.

```mermaid
flowchart LR
    Browser --> WebApp[Blazor WebApp]
    WebApp -->|HTTP GET| Catalog[Catalog API]
    Catalog --> DB[(PostgreSQL)]
```

The Ordering API defines its endpoints using ASP.NET Core's minimal APIs. The following example is from [`src/Ordering.API/Apis/OrdersApi.cs`](https://github.com/dotnet/eShop/blob/9b4f9434f46fdc5c1a6e9e936af2868340cdbc48/src/Ordering.API/Apis/OrdersApi.cs).

```csharp
var api = app.MapGroup("api/orders").HasApiVersion(1.0);

api.MapGet("{orderId:int}", GetOrderAsync);
api.MapPost("/", CreateOrderAsync);
```

The caller does not need to know anything about how orders are represented internally or how they are stored. It communicates with the service through its HTTP endpoints, and the service remains responsible for retrieving and modifying its own data.

### gRPC

The Basket API uses gRPC rather than a conventional JSON-based HTTP API. Unlike an API where the client constructs HTTP requests and interprets JSON responses, gRPC allows us to define the operations and message types in a [`.proto` file](https://github.com/dotnet/eShop/blob/9b4f9434f46fdc5c1a6e9e936af2868340cdbc48/src/Basket.API/Proto/basket.proto). Code for both the client and the server can then be generated from that definition.

The [implementation of the Basket service](https://github.com/dotnet/eShop/blob/9b4f9434f46fdc5c1a6e9e936af2868340cdbc48/src/Basket.API/Grpc/BasketService.cs) inherits from one of these generated classes.

```csharp
public class BasketService(
    IBasketRepository repository,
    ILogger<BasketService> logger) : Basket.BasketBase
{
    public override async Task<CustomerBasketResponse> GetBasket(
        GetBasketRequest request,
        ServerCallContext context)
    {
        var userId = context.GetUserIdentity();
        var data = await repository.GetBasketAsync(userId);

        return MapToCustomerBasketResponse(data);
    }
}
```

When the web application calls `GetBasket`, the generated client serialises the request and sends it to the Basket API. The service obtains the identity of the customer from the request context, retrieves the customer's basket from Redis and returns a response using the generated message type.

One advantage of gRPC is its use of Protocol Buffers for serialisation. Consider a small JSON message representing an item in a shopping cart.

```json
{
    "productId": 42,
    "quantity": 1
}
```

The names of the fields are included in the JSON message every time it is transmitted. With Protocol Buffers, both the sender and the receiver already have a definition of the message, so the fields can be represented using numeric identifiers rather than their full names. The resulting binary representation is generally smaller than the equivalent JSON message, although the difference depends on the structure and contents of the message.

Another advantage comes from the use of HTTP/2, which allows several requests to be transmitted concurrently over a single TCP connection. HTTP/1.1 clients commonly maintain several connections to a server when they need to perform multiple requests concurrently. With HTTP/2, the requests and responses can instead be divided into frames and interleaved over the same connection.

I wrote about this mechanism separately in my post on [HTTP/2 multiplexing](/posts/http2-multiplexing/). It is worth noting that this advantage is not exclusive to gRPC, since a conventional HTTP API can also use HTTP/2.

```mermaid
sequenceDiagram
    participant W as WebApp
    participant B as Basket API
    participant R as Redis

    W->>B: GetBasket
    B->>R: Retrieve basket
    R-->>B: Basket data
    B-->>W: CustomerBasketResponse

    W->>B: UpdateBasket
    B->>R: Store basket
    R-->>B: OK
    B-->>W: CustomerBasketResponse
```

The generated client and server code also reduces the amount of code that developers need to maintain themselves. Both sides use message types generated from the same schema, rather than maintaining separate representations of the request and response and relying on them to remain compatible.

There are situations where an ordinary HTTP API is more convenient. JSON messages are easier to inspect manually, and HTTP APIs are generally easier to consume directly from browsers and external applications. The eShop architecture uses both forms of communication rather than requiring every service to expose the same kind of API.

### Asynchronous communication through RabbitMQ

Not every interaction between services requires an immediate response. When an order is created, for example, the ordering service needs to inform the basket service so that it can remove the items from the customer's shopping cart. The ordering service does not need to call the basket service directly to make this happen.

Instead, it publishes an integration event describing what has happened. The basket service subscribes to that event and decides what it needs to do when it receives one. Other services can subscribe to the same event without requiring the ordering service to be modified.

Integration events in eShop derive from a [common record](https://github.com/dotnet/eShop/blob/9b4f9434f46fdc5c1a6e9e936af2868340cdbc48/src/EventBus/Events/IntegrationEvent.cs).

```csharp
public record IntegrationEvent
{
    public Guid Id { get; set; }
    public DateTime CreationDate { get; set; }
}
```

The services publish these events through an [`IEventBus`](https://github.com/dotnet/eShop/blob/9b4f9434f46fdc5c1a6e9e936af2868340cdbc48/src/EventBus/Abstractions/IEventBus.cs) interface rather than interacting directly with RabbitMQ.

```csharp
public interface IEventBus
{
    Task PublishAsync(IntegrationEvent @event);
}
```

The RabbitMQ implementation can be found in [`src/EventBusRabbitMQ/RabbitMQEventBus.cs`](https://github.com/dotnet/eShop/blob/9b4f9434f46fdc5c1a6e9e936af2868340cdbc48/src/EventBusRabbitMQ/RabbitMQEventBus.cs). It publishes messages to a direct exchange called `eshop_event_bus`, using the name of the event type as the routing key.

A direct exchange routes a message to queues that have been bound to it using the corresponding routing key. This allows each service to subscribe to the types of events it is interested in without receiving every event published by the application.

{% raw %}
```mermaid
flowchart LR
    P[Publishing service] --> E{{eshop_event_bus}}

    E -->|OrderStartedIntegrationEvent| B[Basket API queue]
    E -->|Awaiting validation event| C[Catalog API queue]
    E -->|Stock confirmed status event| Pay[Payment Processor queue]
    E -->|ProductPriceChangedIntegrationEvent| W[Webhooks API queue]
```
{% endraw %}

The implementation also propagates tracing information through the messages. This allows the activities performed by different services in response to an event to be associated with one another when examining distributed traces.

## 3. What happens when a customer places an order?

The order-processing workflow is probably the most interesting part of the application from an architectural perspective. It involves several services that maintain their own data and perform different parts of the work required to process an order. The Ordering API coordinates much of this by changing the state of the order and publishing events that the other services respond to.

### Receiving the order

When a customer submits an order, the Blazor web application makes an HTTP POST request to the Ordering API. The endpoint constructs a `CreateOrderCommand` containing the information needed to create the order and passes it to MediatR.

```csharp
var requestCreateOrder =
    new IdentifiedCommand<CreateOrderCommand, bool>(
        command,
        requestId);

var commandResult =
    await services.Mediator.Send(requestCreateOrder);
```

The use of separate commands and queries is an example of Command Query Responsibility Segregation (CQRS). Operations that modify the application's state are represented as commands, while operations that retrieve information can follow a separate path. In eShop, creating an order involves the domain model and its associated business rules, whereas retrieving an order does not necessarily need to go through the same model.

MediatR is used to dispatch commands to their corresponding handlers. It also allows common behaviour, such as transaction management, to be implemented separately from the handlers themselves.

The `IdentifiedCommand` wrapper is used to prevent the same request from being processed more than once. Suppose the web application submits an order successfully, but the connection is interrupted before it receives a response. It may retry the request without knowing whether the first attempt succeeded. By associating the command with a request identifier, the ordering service can recognise a previously processed request rather than creating another order.

### Creating the order aggregate

The command is eventually handled by [`CreateOrderCommandHandler`](https://github.com/dotnet/eShop/blob/9b4f9434f46fdc5c1a6e9e936af2868340cdbc48/src/Ordering.API/Application/Commands/CreateOrderCommandHandler.cs), which constructs an `Order` and adds the requested items to it. A shortened version of the implementation is shown below.

```csharp
public async Task<bool> Handle(
    CreateOrderCommand message,
    CancellationToken cancellationToken)
{
    var orderStartedIntegrationEvent =
        new OrderStartedIntegrationEvent(message.UserId);

    await _orderingIntegrationEventService
        .AddAndSaveEventAsync(orderStartedIntegrationEvent);

    var address = new Address(message.Street, message.City, ...);

    var order = new Order(
        message.UserId,
        message.UserName,
        address,
        ...);

    foreach (var item in message.OrderItems)
    {
        order.AddOrderItem(
            item.ProductId,
            item.ProductName,
            ...);
    }

    _orderRepository.Add(order);

    return await _orderRepository.UnitOfWork
        .SaveEntitiesAsync(cancellationToken);
}
```

The [`Order`](https://github.com/dotnet/eShop/blob/9b4f9434f46fdc5c1a6e9e936af2868340cdbc48/src/Ordering.Domain/AggregatesModel/OrderAggregate/Order.cs) class is an aggregate root in the terminology used by Domain-Driven Design. An aggregate consists of objects that belong together and whose state needs to remain consistent. An order and its individual line items are an example of this.

Rather than allowing the command handler to modify the collection of order items directly, the `Order` class provides methods such as `AddOrderItem()`. The rules governing how items can be added to an order can therefore be implemented within the aggregate itself. Other parts of the application interact with the aggregate through these methods instead of having to implement the same rules independently.

The repository is responsible for persisting the aggregate, while the unit of work coordinates the changes that need to be saved to the database.

### Domain events

Constructing an `Order` also raises an `OrderStartedDomainEvent`. The event is collected by the domain model and later dispatched to its handlers as part of saving the changes.

One of the handlers, [`ValidateOrAddBuyerAggregateWhenOrderStartedDomainEventHandler`](https://github.com/dotnet/eShop/blob/9b4f9434f46fdc5c1a6e9e936af2868340cdbc48/src/Ordering.API/Application/DomainEventHandlers/ValidateOrAddBuyerAggregateWhenOrderStartedDomainEventHandler.cs), is responsible for validating or creating the buyer associated with the order. [Another handler](https://github.com/dotnet/eShop/blob/9b4f9434f46fdc5c1a6e9e936af2868340cdbc48/src/Ordering.API/Application/DomainEventHandlers/OrderStatusChangedToAwaitingValidationDomainEventHandler.cs) responds when the order moves to the awaiting-validation state and arranges for a corresponding integration event to be published.

The distinction between domain events and integration events is worth understanding because both are used extensively in the ordering service. A domain event describes something that has happened within the domain model and allows other components of the same service to respond to it. In this implementation, the relevant domain event handlers execute within the database transaction used to save the changes.

An integration event, on the other hand, is intended for consumption by other services. It is published through RabbitMQ and may be handled by a service running in a different process or on a different machine. The receiving service performs its own operations independently of the transaction in which the event originated.

### The transactional outbox

There is a problem that arises whenever an operation needs to modify a database and publish a message to an external system. Consider what would happen if the ordering service saved a new order to PostgreSQL and then attempted to publish an event to RabbitMQ.

If the database operation succeeds but the application crashes before publishing the event, the order will exist in the database, but the other services will not have been informed about it. Reversing the order of these operations introduces a different problem. The event might be received by another service even though the order could not be saved.

PostgreSQL and RabbitMQ are separate systems, so an ordinary PostgreSQL transaction cannot make these two operations atomic.

The ordering service addresses this using the transactional outbox pattern. Instead of immediately publishing an integration event to RabbitMQ, it stores the event in a database table. The event is stored as part of the same transaction in which the order is saved, so either both are persisted or neither is.

```mermaid
sequenceDiagram
    participant API as Ordering API
    participant M as MediatR
    participant H as Command Handler
    participant DB as PostgreSQL
    participant R as RabbitMQ

    API->>M: Send command
    M->>DB: Begin transaction
    M->>H: Handle command
    H->>DB: Save integration event
    H->>DB: Save order and related changes
    M->>DB: Commit transaction
    M->>R: Publish pending integration events
```

The transaction is managed by [`TransactionBehavior`](https://github.com/dotnet/eShop/blob/9b4f9434f46fdc5c1a6e9e936af2868340cdbc48/src/Ordering.API/Application/Behaviors/TransactionBehavior.cs), which is registered as part of MediatR's processing pipeline. After the database transaction has been committed, it calls `PublishEventsThroughEventBusAsync(transactionId)` to publish the events associated with that transaction.

The implementation of [`OrderingIntegrationEventService`](https://github.com/dotnet/eShop/blob/9b4f9434f46fdc5c1a6e9e936af2868340cdbc48/src/Ordering.API/Application/IntegrationEvents/OrderingIntegrationEventService.cs) maintains the publication status of these events. An event is marked as being published before the call to RabbitMQ, and its status is subsequently updated to indicate whether the operation succeeded or failed.

This ensures that the ordering service has a durable record of the events it intended to publish. It does not, by itself, guarantee that every event will eventually be delivered or that it will be delivered only once. If the application crashes after committing the database transaction but before publishing the event, some mechanism still needs to discover and publish the outstanding event. Consumers also need to account for the possibility of duplicate delivery.

### Clearing the shopping cart

Once the order has been created and `OrderStartedIntegrationEvent` has been published, the Basket API receives the event through RabbitMQ. [Its handler](https://github.com/dotnet/eShop/blob/9b4f9434f46fdc5c1a6e9e936af2868340cdbc48/src/Basket.API/IntegrationEvents/EventHandling/OrderStartedIntegrationEventHandler.cs) is quite small.

```csharp
public async Task Handle(OrderStartedIntegrationEvent @event)
{
    await repository.DeleteBasketAsync(@event.UserId);
}
```

The ordering service has no knowledge of how the basket is stored or how it is removed. It merely publishes information about the creation of an order. The basket service interprets that information and performs the appropriate operation against Redis.

This also means that the two services do not participate in a common database transaction. There may be a brief period after the order has been created during which the customer's basket still contains the items. The basket is updated when the corresponding event is processed, which is an example of eventual consistency between services.

### Validating stock

The order does not proceed to stock validation immediately after it has been submitted. There is a grace period during which the customer can cancel it. A background worker called [OrderProcessor](https://github.com/dotnet/eShop/blob/9b4f9434f46fdc5c1a6e9e936af2868340cdbc48/src/OrderProcessor/Services/GracePeriodManagerService.cs) is responsible for identifying orders whose grace periods have elapsed and publishing a `GracePeriodConfirmedIntegrationEvent`.

When the ordering service receives this event, it moves the order into the awaiting-validation state and publishes `OrderStatusChangedToAwaitingValidationIntegrationEvent`.

The Catalogue API [subscribes to this event](https://github.com/dotnet/eShop/blob/9b4f9434f46fdc5c1a6e9e936af2868340cdbc48/src/Catalog.API/IntegrationEvents/EventHandling/OrderStatusChangedToAwaitingValidationIntegrationEventHandler.cs). It examines the items in the order and determines whether sufficient stock is available for each of them.

```csharp
foreach (var orderStockItem in @event.OrderStockItems)
{
    var catalogItem = catalogContext.CatalogItems
        .Find(orderStockItem.ProductId);

    var hasStock =
        catalogItem.AvailableStock >= orderStockItem.Units;

    confirmedOrderStockItems.Add(
        new ConfirmedOrderStockItem(
            catalogItem.Id,
            hasStock));
}
```

Depending on the result, it publishes either `OrderStockRejectedIntegrationEvent` or `OrderStockConfirmedIntegrationEvent`.

The catalogue service is responsible for determining whether the requested products are available, but it does not modify the order itself. That remains the responsibility of the ordering service, which receives the result and updates the order accordingly.

### Payment and shipping

If the stock is confirmed, the ordering service moves the order into the stock-confirmed state and publishes `OrderStatusChangedToStockConfirmedIntegrationEvent`. The PaymentProcessor [subscribes to this event](https://github.com/dotnet/eShop/blob/9b4f9434f46fdc5c1a6e9e936af2868340cdbc48/src/PaymentProcessor/IntegrationEvents/EventHandling/OrderStatusChangedToStockConfirmedIntegrationEventHandler.cs) and performs the payment operation represented in the reference application.

The result is communicated back to the ordering service through either `OrderPaymentSucceededIntegrationEvent` or `OrderPaymentFailedIntegrationEvent`. When the payment succeeds, the ordering service updates the state of the order and publishes another event describing that change.

The sequence of events for a successful order can be represented as follows.

```mermaid
sequenceDiagram
    participant O as Ordering API
    participant R as RabbitMQ
    participant B as Basket API
    participant W as OrderProcessor
    participant C as Catalog API
    participant P as Payment Processor

    O->>R: OrderStartedIntegrationEvent
    R-->>B: OrderStartedIntegrationEvent
    B->>B: Clear basket

    O->>R: OrderStatusChangedToSubmittedIntegrationEvent

    W->>R: GracePeriodConfirmedIntegrationEvent
    R-->>O: GracePeriodConfirmedIntegrationEvent

    O->>R: OrderStatusChangedToAwaitingValidationIntegrationEvent
    R-->>C: Order awaiting validation
    C->>C: Check available stock
    C->>R: OrderStockConfirmedIntegrationEvent

    R-->>O: OrderStockConfirmedIntegrationEvent
    O->>R: OrderStatusChangedToStockConfirmedIntegrationEvent

    R-->>P: Stock confirmed
    P->>P: Process payment
    P->>R: OrderPaymentSucceededIntegrationEvent

    R-->>O: OrderPaymentSucceededIntegrationEvent
    O->>R: OrderStatusChangedToPaidIntegrationEvent
```

Shipping is performed separately through an administrative operation. Once an order is marked as shipped, the ordering service publishes `OrderStatusChangedToShippedIntegrationEvent`, which can be consumed by the Webhooks API and the web application. The web application can then update the customer's order page to reflect its new state.

Looking at the entire workflow, we can see that there is no single transaction that encompasses the creation of the order, stock validation, payment and shipping. Each of these operations takes place within the service responsible for it. The ordering service maintains the state of the order, and the integration events allow the other services to participate in the workflow without directly accessing that state.

## 4. Architecture patterns at a glance

The following table provides a reference to the patterns discussed above, along with where they can be found in the source code.

| Pattern              | Location                                                                                                                                                                                                                                                                                              | Purpose                                                               |
| :------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------- |
| .NET Aspire          | [`eShop.AppHost`](https://github.com/dotnet/eShop/blob/9b4f9434f46fdc5c1a6e9e936af2868340cdbc48/src/eShop.AppHost/Program.cs)                                                                                                                                                                         | Declares services, infrastructure and their dependencies.             |
| CQRS                 | [`Ordering.API`](https://github.com/dotnet/eShop/tree/9b4f9434f46fdc5c1a6e9e936af2868340cdbc48/src/Ordering.API/Application/Commands)                                                                                                                                                                 | Provides separate paths for reading and modifying application state.  |
| Mediator             | MediatR in [`Ordering.API`](https://github.com/dotnet/eShop/blob/9b4f9434f46fdc5c1a6e9e936af2868340cdbc48/src/Ordering.API/Application/Behaviors/TransactionBehavior.cs)                                                                                                                              | Dispatches commands and applies common processing behaviour.          |
| DDD aggregates       | [`Ordering.Domain`](https://github.com/dotnet/eShop/tree/9b4f9434f46fdc5c1a6e9e936af2868340cdbc48/src/Ordering.Domain/AggregatesModel/OrderAggregate)                                                                                                                                                 | Maintains business rules and consistency within the domain model.     |
| Repository           | `Ordering.Infrastructure`                                                                                                                                                                                                                                                                             | Provides access to persisted domain aggregates.                       |
| Unit of work         | `Ordering.Infrastructure`                                                                                                                                                                                                                                                                             | Coordinates related database changes.                                 |
| Domain events        | `Ordering.Domain` and [`Ordering.API`](https://github.com/dotnet/eShop/tree/9b4f9434f46fdc5c1a6e9e936af2868340cdbc48/src/Ordering.API/Application/DomainEventHandlers)                                                                                                                                | Coordinates operations within the ordering service.                   |
| Integration events   | [`EventBusRabbitMQ`](https://github.com/dotnet/eShop/tree/9b4f9434f46fdc5c1a6e9e936af2868340cdbc48/src/EventBusRabbitMQ) and application services                                                                                                                                                     | Communicates changes between independently running services.          |
| Transactional outbox | [`IntegrationEventLogEF`](https://github.com/dotnet/eShop/tree/9b4f9434f46fdc5c1a6e9e936af2868340cdbc48/src/IntegrationEventLogEF)                                                                                                                                                                    | Stores integration events in the same transaction as business data.   |
| gRPC                 | [`Basket.API`](https://github.com/dotnet/eShop/blob/9b4f9434f46fdc5c1a6e9e936af2868340cdbc48/src/Basket.API/Grpc/BasketService.cs)                                                                                                                                                                    | Provides communication through generated clients and binary messages. |
| Backend for Frontend | [Mobile BFF using YARP](https://github.com/dotnet/eShop/blob/9b4f9434f46fdc5c1a6e9e936af2868340cdbc48/src/eShop.AppHost/Extensions.cs)                                                                                                                                                                | Provides an API surface suited to mobile clients.                     |
| Database per service | Individual application services                                                                                                                                                                                                                                                                       | Keeps persistence and data ownership within service boundaries.       |
| Idempotent commands  | [`IdentifiedCommand`](https://github.com/dotnet/eShop/blob/9b4f9434f46fdc5c1a6e9e936af2868340cdbc48/src/Ordering.API/Apis/OrdersApi.cs)                                                                                                                                                               | Prevents previously processed requests from being executed again.     |

The source code referenced in this post is available in the [eShop repository](https://github.com/dotnet/eShop/tree/9b4f9434f46fdc5c1a6e9e936af2868340cdbc48).
