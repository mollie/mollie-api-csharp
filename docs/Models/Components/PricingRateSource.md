# PricingRateSource

Indicates where this pricing rate comes from.

## Example Usage

```csharp
using Mollie.Models.Components;

var value = PricingRateSource.Base;

// Open enum: use .Of() to create instances from custom string values
var custom = PricingRateSource.Of("custom_value");
```


## Values

| Name      | Value     |
| --------- | --------- |
| `Base`    | base      |
| `Segment` | segment   |
| `Default` | default   |