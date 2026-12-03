# EntityDisputeDefenseSubmitter

Indicates who submitted the dispute defense.

## Example Usage

```csharp
using Mollie.Models.Components;

var value = EntityDisputeDefenseSubmitter.Customer;

// Open enum: use .Of() to create instances from custom string values
var custom = EntityDisputeDefenseSubmitter.Of("custom_value");
```


## Values

| Name            | Value           |
| --------------- | --------------- |
| `Customer`      | customer        |
| `PaymentMethod` | payment-method  |
| `Me`            | me              |