# Source

Indicates the pricing rate source. This endpoint never returns `segment`, since it
isn't scoped to a pricing segment.

## Example Usage

```csharp
using Mollie.Models.Requests;

var value = Source.Base;
```


## Values

| Name      | Value     |
| --------- | --------- |
| `Base`    | base      |
| `Default` | default   |