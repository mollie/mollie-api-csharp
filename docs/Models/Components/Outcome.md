# Outcome

The canonical outcome of the resolution.

## Example Usage

```csharp
using Mollie.Models.Components;

var value = Outcome.Won;

// Open enum: use .Of() to create instances from custom string values
var custom = Outcome.Of("custom_value");
```


## Values

| Name   | Value  |
| ------ | ------ |
| `Won`  | WON    |
| `Lost` | LOST   |