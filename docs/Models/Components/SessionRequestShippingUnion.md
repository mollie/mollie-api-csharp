# SessionRequestShippingUnion

> 🚧 Private beta
>
> This feature of Mollie Components is in private beta. If you are interested in early access you can
> [reach out to us](mailto:mollie-components-beta@mollie.com).

Shipping information for the Checkout Session. Provide either `options` or `callbackUrl`, not both.

The `lines` of the Checkout Session must not contain a line with type `shipping_fee`. When `shipping` is set,
`requiredCustomerDetails` must contain `shipping-address`.


## Supported Types

### SessionRequestShipping1

```csharp
SessionRequestShippingUnion.CreateSessionRequestShipping1(/* values here */);
```

### SessionRequestShipping2

```csharp
SessionRequestShippingUnion.CreateSessionRequestShipping2(/* values here */);
```
