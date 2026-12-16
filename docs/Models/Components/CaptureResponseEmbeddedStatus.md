# CaptureResponseEmbeddedStatus

The capture's status.

## Example Usage

```csharp
using Mollie.Models.Components;

var value = CaptureResponseEmbeddedStatus.Pending;

// Open enum: use .Of() to create instances from custom string values
var custom = CaptureResponseEmbeddedStatus.Of("custom_value");
```


## Values

| Name        | Value       |
| ----------- | ----------- |
| `Pending`   | pending     |
| `Succeeded` | succeeded   |
| `Failed`    | failed      |