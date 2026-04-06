# Create Customer Lifecycle

1. A client submits `CreateCustomer` as a CloudCommand.
2. The customer service returns a CloudCommandResponse with acceptance or completion details.
3. The service emits `CustomerCreated` as a CloudEvent once the state change has occurred.
4. Downstream read models and integrations react to the event independently.
