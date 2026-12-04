# TaxSchemeVatTreatmentResponse

The VAT situation applied to this group of billable variants. Defaults to `standard` when omitted.

## Example Usage

```csharp
using Mollie.Models.Components;

var value = TaxSchemeVatTreatmentResponse.Standard;

// Open enum: use .Of() to create instances from custom string values
var custom = TaxSchemeVatTreatmentResponse.Of("custom_value");
```


## Values

| Name       | Value      |
| ---------- | ---------- |
| `Standard` | standard   |
| `Exempt`   | exempt     |