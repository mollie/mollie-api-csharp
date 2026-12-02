# EntityDisputeStatus

The current status of the dispute.

## Example Usage

```csharp
using Mollie.Models.Components;

var value = EntityDisputeStatus.Open;

// Open enum: use .Of() to create instances from custom string values
var custom = EntityDisputeStatus.Of("custom_value");
```


## Values

| Name               | Value              |
| ------------------ | ------------------ |
| `Open`             | open               |
| `ResponseRequired` | response-required  |
| `UnderReview`      | under-review       |
| `Lost`             | lost               |
| `Won`              | won                |