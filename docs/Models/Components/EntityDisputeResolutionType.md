# EntityDisputeResolutionType

The type of resolution applied to the dispute.

## Example Usage

```csharp
using Mollie.Models.Components;

var value = EntityDisputeResolutionType.LossAccepted;

// Open enum: use .Of() to create instances from custom string values
var custom = EntityDisputeResolutionType.Of("custom_value");
```


## Values

| Name           | Value          |
| -------------- | -------------- |
| `LossAccepted` | loss-accepted  |