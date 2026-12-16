# ProductVariantType

Determines how this product variant's `dimensions` are structured.

## Example Usage

```csharp
using Mollie.Models.Components;

var value = ProductVariantType.PaymentMethod;

// Open enum: use .Of() to create instances from custom string values
var custom = ProductVariantType.Of("custom_value");
```


## Values

| Name            | Value           |
| --------------- | --------------- |
| `PaymentMethod` | payment-method  |