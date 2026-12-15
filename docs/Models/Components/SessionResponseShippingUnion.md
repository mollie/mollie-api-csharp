# SessionResponseShippingUnion

> 🚧 Private beta
>
> This feature of Mollie Components is in private beta. If you are interested in early access you can
> [reach out to us](mailto:mollie-components-beta@mollie.com).

Shipping information for the Checkout Session. Provide either `options` or `callbackUrl`, not both.

The `lines` of the Checkout Session must not contain a line with type `shipping_fee`. When `shipping` is set,
`requiredCustomerDetails` must contain `shipping-address`.


## Supported Types

### SessionResponseShipping1

```csharp
SessionResponseShippingUnion.CreateSessionResponseShipping1(/* values here */);
```

### SessionResponseShipping2

```csharp
SessionResponseShippingUnion.CreateSessionResponseShipping2(/* values here */);
```
