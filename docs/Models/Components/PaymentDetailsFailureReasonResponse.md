# PaymentDetailsFailureReasonResponse

A failure code to help understand why the payment failed.

Note: `Unknown reason` is a PPRO-specific fallback value and is returned
as-is (title case, with a space), unlike every other value in this enum.
It's distinct from `unknown_reason`, which is the equivalent fallback for
card payments.

## Example Usage

```csharp
using Mollie.Models.Components;

var value = PaymentDetailsFailureReasonResponse.AuthenticationAbandoned;

// Open enum: use .Of() to create instances from custom string values
var custom = PaymentDetailsFailureReasonResponse.Of("custom_value");
```


## Values

| Name                           | Value                          |
| ------------------------------ | ------------------------------ |
| `AuthenticationAbandoned`      | authentication_abandoned       |
| `AuthenticationFailed`         | authentication_failed          |
| `AuthenticationRequired`       | authentication_required        |
| `AuthenticationUnavailableAcs` | authentication_unavailable_acs |
| `CardDeclined`                 | card_declined                  |
| `CardExpired`                  | card_expired                   |
| `InactiveCard`                 | inactive_card                  |
| `InsufficientFunds`            | insufficient_funds             |
| `InvalidAccount`               | invalid_account                |
| `InvalidCvv`                   | invalid_cvv                    |
| `InvalidCardHolderName`        | invalid_card_holder_name       |
| `InvalidCardNumber`            | invalid_card_number            |
| `InvalidCardType`              | invalid_card_type              |
| `PossibleFraud`                | possible_fraud                 |
| `RefusedByIssuer`              | refused_by_issuer              |
| `ShopperBlockedCard`           | shopper_blocked_card           |
| `UnknownReasonLower`           | unknown_reason                 |
| `UnknownReasonMixed`           | Unknown reason                 |