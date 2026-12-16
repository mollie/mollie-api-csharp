# ProductVariantTaxCategory

The tax category that identifies the correct fee type for this product variant.

## Example Usage

```csharp
using Mollie.Models.Components;

var value = ProductVariantTaxCategory.TransactionFees;

// Open enum: use .Of() to create instances from custom string values
var custom = ProductVariantTaxCategory.Of("custom_value");
```


## Values

| Name              | Value             |
| ----------------- | ----------------- |
| `TransactionFees` | transaction-fees  |