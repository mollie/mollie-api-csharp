# ListSettlementRefundResponseEmbedded

An object with the embedded resources you requested via the `embed` query string parameter. Only present
in the response of Get refund when the `embed` parameter was used; never present on other refund
operations.


## Fields

| Field                                                                 | Type                                                                  | Required                                                              | Description                                                           |
| --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- |
| `Payment`                                                             | [PaymentResponseCore](../../Models/Components/PaymentResponseCore.md) | :heavy_minus_sign:                                                    | N/A                                                                   |