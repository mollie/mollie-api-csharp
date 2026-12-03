# EvidenceTypeResponse

The type of evidence attached to a dispute defense.

## Example Usage

```csharp
using Mollie.Models.Components;

var value = EvidenceTypeResponse.ShippingProof;

// Open enum: use .Of() to create instances from custom string values
var custom = EvidenceTypeResponse.Of("custom_value");
```


## Values

| Name                    | Value                   |
| ----------------------- | ----------------------- |
| `ShippingProof`         | shipping-proof          |
| `CustomerCommunication` | customer-communication  |
| `RefundProof`           | refund-proof            |
| `CancellationPolicy`    | cancellation-policy     |
| `TermsOfService`        | terms-of-service        |
| `Receipt`               | receipt                 |
| `Other`                 | other                   |