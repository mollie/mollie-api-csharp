# ListEntityDisputeDefenseStatus

The processing state of the defense submission.

## Example Usage

```csharp
using Mollie.Models.Components;

var value = ListEntityDisputeDefenseStatus.Pending;

// Open enum: use .Of() to create instances from custom string values
var custom = ListEntityDisputeDefenseStatus.Of("custom_value");
```


## Values

| Name        | Value       |
| ----------- | ----------- |
| `Pending`   | pending     |
| `Submitted` | submitted   |
| `Completed` | completed   |