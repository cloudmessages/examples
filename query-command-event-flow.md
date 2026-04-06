# Query, Command, Event Flow

```mermaid
sequenceDiagram
    participant Client
    participant QueryService
    participant CommandService
    participant EventBus
    participant Subscribers

    Client->>QueryService: CloudQuery(GetCustomerById)
    QueryService-->>Client: CloudQueryResult(CustomerView)

    Client->>CommandService: CloudCommand(UpdateCustomerAddress)
    CommandService-->>Client: CloudCommandResponse(accepted/completed)

    CommandService->>EventBus: CloudEvent(CustomerAddressUpdated)
    EventBus-->>Subscribers: CloudEvent(CustomerAddressUpdated)
```

This flow illustrates how a read can lead to a targeted state change request and then to one or more emitted facts, all linked through correlation and tracing metadata.
