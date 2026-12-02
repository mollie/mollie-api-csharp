# EntityFileStatus

The current status of the file.

## Example Usage

```csharp
using Mollie.Models.Components;

var value = EntityFileStatus.Pending;

// Open enum: use .Of() to create instances from custom string values
var custom = EntityFileStatus.Of("custom_value");
```


## Values

| Name       | Value      |
| ---------- | ---------- |
| `Pending`  | pending    |
| `Accepted` | accepted   |
| `Rejected` | rejected   |
| `Failed`   | failed     |