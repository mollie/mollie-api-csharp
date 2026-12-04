# InvoiceTemplateDeliveryMethodResponse

An atomic delivery method used to send invoices generated with this template.

## Example Usage

```csharp
using Mollie.Models.Components;

var value = InvoiceTemplateDeliveryMethodResponse.Email;

// Open enum: use .Of() to create instances from custom string values
var custom = InvoiceTemplateDeliveryMethodResponse.Of("custom_value");
```


## Values

| Name       | Value      |
| ---------- | ---------- |
| `Email`    | email      |
| `EInvoice` | e-invoice  |